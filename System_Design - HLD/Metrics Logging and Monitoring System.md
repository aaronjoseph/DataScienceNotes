---
tags:
  - system-design
  - hld
  - data-engineering
  - databases
  - devops
---

## Problem Statement

Design a scalable **metrics logging, storage, querying, and alerting platform** for a large distributed infrastructure. The platform must collect numeric time-series telemetry (counters, gauges, histograms) from hundreds of thousands of hosts and services, serve low-latency operational dashboards over recent data, support historical analytical queries across months or years, and evaluate alerting rules reliably.

This design complements ML observability workflows in [[Monitoring - MLOPS]] and builds on the temporal data properties in [[Time Series]].

## Requirements

### Functional

- **Ingest metrics:** accept structured time-series samples `(metric_name, label_set, timestamp, value)` from long-lived services, host exporters, and short-lived batch jobs.
- **Query recent data:** serve sub-second dashboard queries (aggregations, rates, percentiles) over the last minutes, hours, or days.
- **Query historical data:** support multi-month and multi-year trend queries seamlessly through the same query API without requiring callers to know where data lives.
- **Alerting:** evaluate threshold and anomaly rules on a schedule, deduplicate and group firing alerts, support maintenance silences, and route notifications to on-call channels.
- **Multi-tenancy & governance:** isolate teams or namespaces and prevent runaway label cardinality from degrading the cluster.

### Non-Functional

- **Write-heavy throughput:** absorb millions of samples per second, including bursty traffic during deployments or incidents.
- **Low read latency on recent windows:** p99 dashboard query latency under $1\text{ s}$ for hot data (see [[Tail Latency]]).
- **High availability for ingestion and alerting:** brief storage compaction pauses or node restarts must not drop metrics or blind alerts.
- **Cost-efficient long-term retention:** raw per-second resolution is too expensive to keep forever; cold storage must use downsampling and cheap object storage.
- **Eventual consistency for dashboards:** a few seconds of ingestion lag is acceptable, whereas losing alert visibility during an outage is not.

## Capacity Estimation

Assume a mid-to-large production fleet with the following inputs:

- Active hosts or containers: $H = 100{,}000$
- Active time series per host: $S_h = 500$
- Collection interval: $\Delta t = 15\text{ s}$
- Uncompressed sample size: $16\text{ bytes}$ (8-byte timestamp + 8-byte `float64` value)
- Compressed sample size in a [[Time-Series Database]] (delta-of-delta timestamps + XOR float compression): $b_{\text{comp}} \approx 2\text{ bytes}$
- Hot retention window: $14\text{ days}$ ($1{,}209{,}600\text{ s}$)
- Cold retention window: $365\text{ days}$, downsampled to $5\text{-minute}$ ($300\text{ s}$) rollups storing 4 aggregates (`min`, `max`, `sum`, `count`)

**Step 1: Total active time series.**

$$
S_{\text{total}} = H \times S_h = 100{,}000 \times 500 = 5 \times 10^7 \text{ active series}
$$

**Step 2: Sustained sample ingestion rate.**

$$
R_{\text{ingest}} = \frac{S_{\text{total}}}{\Delta t} = \frac{5 \times 10^7}{15\text{ s}} \approx 3.33 \times 10^6 \text{ samples/s}
$$

**Step 3: Hot-tier storage for 14 days (compressed, before replication).**

$$
\text{Samples}_{14\text{d}} = 3.33 \times 10^6 \text{ samples/s} \times 1{,}209{,}600\text{ s} \approx 4.03 \times 10^{12} \text{ samples}
$$

$$
\text{Storage}_{\text{hot}} = 4.03 \times 10^{12} \times 2\text{ bytes} \approx 8.06\text{ TB}
$$

With a replication factor of $3$ plus inverted label indexes and write-ahead log (WAL) overhead, plan for roughly $28\text{--}32\text{ TB}$ of fast NVMe storage across the hot tier.

**Step 4: Cold-tier downsampled storage for 1 year.**

At a $5\text{-minute}$ rollup interval, each series emits $12$ rollup buckets per hour, or $105{,}120$ buckets per year. Storing 4 compressed aggregates ($\approx 8\text{ bytes}$ total per bucket):

$$
\text{Storage}_{\text{cold}} = 5 \times 10^7 \times 105{,}120 \times 8\text{ bytes} \approx 42.0\text{ TB}
$$

Keeping raw $15\text{-second}$ samples for a full year would require roughly $210\text{ TB}$ (over $5\times$ more storage and far slower scan times across $10^{14}$ raw points). Downsampling turns a multi-minute cold scan into a sub-second range read over columnar blocks.

## High-Level Architecture

The platform separates **collection**, **shock-absorbing buffering**, **hot/cold tiered storage**, **federated querying**, and **alert evaluation** so each layer scales independently.

```mermaid
flowchart LR
    subgraph Sources["Metric Sources"]
        Svc["Long-Lived Services (/metrics)"]
        Batch["Short-Lived Batch Jobs"]
        Agent["Host Agents (OTel Collector)"]
    end

    subgraph Collect["Collection & Buffering"]
        Scrape["Pull Scrapers (Service Discovery)"]
        PushGW["Push Gateway / OTel Ingest"]
        Buf["Kafka Cluster (Partitioned Log)"]
    end

    subgraph Storage["Tiered Storage"]
        Ingest["TSDB Ingesters"]
        Hot[("Hot TSDB (NVMe 2h Blocks)")]
        Comp["Compactor & Downsampler"]
        Cold[("Object Storage (Parquet / Blocks)")]
        StoreGW["Cold Store Gateway"]
    end

    subgraph QueryAlert["Query & Alerting"]
        QFE["Query Frontend (Cache & Splitter)"]
        Fed["Federated Query Engine"]
        Rule["Alert Rule Evaluator"]
        AM["Alertmanager (Dedup & Routing)"]
        UI["Dashboards & API"]
    end

    Svc --> Scrape
    Batch --> PushGW
    Agent --> PushGW
    Scrape --> Buf
    PushGW --> Buf
    Buf --> Ingest
    Ingest --> Hot
    Hot --> Comp
    Comp --> Cold
    Cold --> StoreGW
    UI --> QFE
    QFE --> Fed
    Fed --> Hot
    Fed --> StoreGW
    Rule --> Fed
    Rule --> AM
```

- **Pull Scrapers** discover cluster services dynamically and scrape `/metrics` HTTP endpoints on a fixed interval, forwarding batches to the ingestion buffer.[^prom-overview]
- **Push Gateway / OpenTelemetry Collector** receives pushed metrics from edge nodes, serverless functions, and ephemeral batch jobs, normalizing and batching them before publishing.[^otel-collector]
- **[[Kafka]]** acts as a durable, partitioned shock absorber between collection and storage.
- **TSDB Ingesters** consume from Kafka, validate tenant quotas and cardinality limits, append to a local WAL, build compressed chunks in memory, and flush immutable 2-hour blocks to the **Hot [[Time-Series Database]]**.[^prom-storage]
- **Compactor & Downsampler** merges older 2-hour blocks into larger cold blocks, computes multi-resolution rollups (5m, 1h), and writes compacted TSDB or Parquet files to **Object Storage**.[^thanos-design]
- **Federated Query Engine** stitches recent hot data and historical cold data behind a single query API, while **Query Frontend** splits large range queries and caches aligned sub-ranges.[^thanos-design]
- **Alert Rule Evaluator & Alertmanager** evaluate alert rules continuously and group, deduplicate, inhibit, and route notifications.[^prom-overview]

## Ingestion: Pull vs. Push

Choosing between pull (Prometheus-style scraping) and push (agent/OpenTelemetry streaming) is a core architectural trade-off rather than a strict binary choice.

| Dimension | Pull Model (Scraping) | Push Model (Agents / OTel) |
|---|---|---|
| **Health detection** | Explicit: a failed scrape immediately marks the endpoint `up = 0` | Implicit: missing metrics require heartbeat timeouts to detect silent crashes |
| **Backpressure & rate control** | Collector controls scrape frequency and concurrency | Producers can flood ingestion during traffic spikes unless throttled |
| **Short-lived batch jobs** | Poor fit: job may exit before the next scrape tick | Natural fit: job pushes final counters on completion |
| **Firewalls & NAT** | Requires collector network reachability into private subnets | Works easily over outbound TLS from edge or NAT environments |
| **Service discovery** | Required so scrapers find dynamic pods and VMs | Not required on collectors; producers point to a load-balanced ingest URL |
| **Metric freshness** | Bounded by fixed scrape interval (e.g., 15 s) | Can flush immediately on critical events or batch on short timers |

**Recommended hybrid strategy:**

- Use **pull scraping** inside managed compute clusters where service discovery already exists (Kubernetes, Consul, VM registries), because scrape failures provide free liveness telemetry and prevent misbehaving services from self-DDoSing the collector.[^prom-overview]
- Use **push via OpenTelemetry Collector agents** (or a Pushgateway) for ephemeral batch jobs, serverless functions, mobile/edge clients, and workloads behind strict egress-only firewalls.[^otel-collector]
- Normalize both paths into the same protobuf batch format before writing to [[Kafka]] so downstream storage stays ingestion-agnostic.

## Kafka as a Shock-Absorbing Buffer

Writing scraped or pushed samples synchronously into TSDB storage couples application telemetry directly to storage latency. During a rolling deployment, regional failover, or heavy TSDB block compaction, storage write latency spikes; without a buffer, collectors either drop metrics or exhaust memory retrying.

Inserting [[Kafka]] between collectors and TSDB ingesters solves three operational problems:

1. **Absorbing write bursts:** Kafka absorbs $5\times\text{--}10\times$ traffic spikes onto sequential disk append logs at predictable [[Latency vs Throughput|throughput]], letting TSDB ingesters drain backlog at their steady-state write ceiling.
2. **Per-series ordering and locality:** Partition the metrics topic by a hash of `(tenant_id, metric_name, sorted_label_set)` (or `(tenant_id, metric_name)`). Because [[Kafka]] preserves strict ordering within a partition, samples for the same time series arrive at the same ingester in timestamp order, maximizing Gorilla delta-of-delta compression and avoiding out-of-order chunk rewrites.
3. **Fan-out to independent consumers:** The same raw metric stream can feed the hot TSDB ingesters, a real-time streaming anomaly detector, and a raw cold-archive sink without duplicating network scrapes.

Apply producer batching, LZ4/Zstd compression, and idempotent retries (see [[Delivery Semantics and Idempotency]]) so temporary broker leader elections do not drop or duplicate batches; TSDB deduplication by `(series_id, timestamp)` makes at-least-once delivery safe.

## Hot vs. Cold Storage Tiering & Downsampling

A single storage tier cannot simultaneously deliver sub-second ingestion/querying and cheap multi-year retention. The system splits storage along a time boundary, following the block-shipping model used in systems like Thanos and Cortex/Mimir.[^prom-storage][^thanos-design]

```mermaid
flowchart TD
    Stream["Kafka Partitioned Metric Stream"] --> Head["In-Memory Head Block + Local WAL"]
    Head -->|"Flush every 2 hours"| HotBlock["Immutable 2h TSDB Block (Hot NVMe)"]
    HotBlock -->|"Served directly for 14 days"| HotRead["Hot Query Path (Raw 15s Resolution)"]
    HotBlock -->|"Async upload on block cut"| RawObj["Object Storage: Raw 2h Blocks"]
    RawObj --> Compactor["Singleton Compactor & Downsampler"]
    Compactor -->|"Merge 2h into 24h blocks"| CompactObj["Object Storage: Compacted Raw (30d)"]
    Compactor -->|"Rollup to 5m & 1h (min, max, sum, count)"| RollupObj["Object Storage: Parquet / Downsampled Blocks (1y+)"]
    HotBlock -->|"TTL expires after 14d"| Evict["Delete Local Copy"]
```

### Hot Tier (Recent High-Resolution Data)

- **Write path:** Ingesters append incoming samples to an on-disk **Write-Ahead Log (WAL)** for crash durability, then insert them into an in-memory **head block** indexed by an inverted label index (mapping `label=value` pairs to posting lists of series IDs).
- **Compression:** Every 2 hours, the head block is sealed into an immutable on-disk block using timestamp delta-of-delta encoding and floating-point XOR encoding, shrinking 16-byte samples to roughly $1.5\text{--}2.5\text{ bytes}$.[^prom-storage]
- **Retention:** Local NVMe disks hold the latest 7–14 days so operational dashboards and alert evaluators hit local SSD/RAM with minimal network hops.

### Cold Tier & Downsampling (Historical Data)

- **Block shipping:** As soon as a 2-hour block seals, a sidecar or uploader copies it asynchronously to durable **Object Storage** (S3/GCS/Blob) in either compacted TSDB block format or columnar **Apache Parquet** (partitioned by `tenant_id`, `date`, and `metric_name`).
- **Compaction and rollups:** An asynchronous compactor merges small 2-hour blocks into larger 24-hour blocks to minimize object-store metadata overhead, then generates downsampled tiers (for example, 5-minute rollups kept for 90 days and 1-hour rollups kept for 2+ years).[^thanos-design]
- **Preserve composable aggregates:** Never downsample by storing only the bucket average, because the average of averages is mathematically wrong when bucket sample counts differ. Instead, store `(min, max, sum, count)` per rollup bucket (and mergeable histogram sketches such as DDSketch or t-digest for latency percentiles). Reconstructing a mean over $k$ merged buckets is exact:

$$
\bar{x}_{\text{merged}} = \frac{\sum_{i=1}^{k} \text{sum}_i}{\sum_{i=1}^{k} \text{count}_i}
$$

## Federated Historical Query Engine

Users should issue one query — for example, a 90-day p95 latency chart or a year-over-year traffic comparison — without manually querying two databases. A **Query Frontend** and **Federated Query Engine** stitch hot and cold tiers transparently.[^thanos-design]

```mermaid
sequenceDiagram
    participant Dash as Dashboard
    participant QFE as Query Frontend
    participant Cache as Result Cache
    participant Fed as Federated Querier
    participant Hot as Hot TSDB Ingesters
    participant Store as Cold Store Gateway
    participant Obj as Object Storage

    Dash->>QFE: Query range [T-90d, now] step=1h
    QFE->>Cache: Check aligned sub-range cache
    Cache-->>QFE: Cache hit [T-90d, T-1d], miss [T-1d, now]
    QFE->>Fed: Execute missing sub-ranges (parallel split)
    par Recent hot slice
        Fed->>Hot: Fetch series [T-14d, now] (raw)
        Hot-->>Fed: Hot chunks
    and Historical cold slice
        Fed->>Store: Fetch series [T-90d, T-14d] (1h rollup)
        Store->>Obj: Range-read index header & matching chunks
        Obj-->>Store: Columnar / block byte ranges
        Store-->>Fed: Cold chunks
    end
    Fed->>Fed: Deduplicate overlap & merge sorted streams
    Fed-->>QFE: Merged time series
    QFE->>Cache: Populate cache for completed intervals
    QFE-->>Dash: Unified query response
```

Key design mechanisms that keep federated queries fast:

- **Automatic resolution selection:** The querier inspects the requested query step (e.g., `step=1h` over 90 days) and queries the 1-hour downsampled tier in the Store Gateway instead of scanning raw 15-second blocks.
- **Store Gateway index caching:** The Cold Store Gateway caches only compact block metadata and inverted index headers in memory/local SSD, then issues parallel HTTP byte-range reads to Object Storage exclusively for the chunks matching the label selector.[^thanos-design]
- **Boundary deduplication:** When HA scraper replicas collect the same target or when a block exists briefly in both Hot TSDB and Object Storage near the 14-day cutoff, the querier deduplicates overlapping samples by replica label and timestamp before aggregation.
- **Query splitting and step alignment:** The Query Frontend aligns timestamps to step boundaries and splits a 30-day query into 30 one-day sub-queries, maximizing cache reuse in [[Search Caching|result caches]] across dashboards refreshing every minute.

## Alerting Pipeline & Deduplication

Alerting must be resilient against transient network blips (avoiding alert storms) and redundant across evaluator replicas (avoiding duplicate pages).

```mermaid
stateDiagram-v2
    [*] --> INACTIVE
    INACTIVE --> PENDING: Condition true
    PENDING --> INACTIVE: Condition clears before hold window
    PENDING --> FIRING: Condition holds for duration (e.g. 5m)
    FIRING --> RESOLVED: Condition clears
    RESOLVED --> INACTIVE: Notification sent
```

- **Pending (`for`) duration:** A rule enters `PENDING` when its expression breaches threshold (for example, `error_rate > 1%`) and transitions to `FIRING` only if the breach persists across consecutive evaluations for the configured window, filtering single-scrape spikes.
- **HA evaluation and deduplication:** Run at least two independent rule-evaluator replicas. Both push firing alerts to a clustered **Alertmanager**, which deduplicates identical `(alertname, label_set)` fingerprints via a gossip-replicated notification log.[^prom-overview]
- **Grouping and inhibition:** Alertmanager groups related alerts (for example, 150 crashing pods in `cluster-east`) into a single grouped notification, and applies **inhibition rules** (suppress downstream `HighCheckoutLatency` pages when a root-cause `PrimaryDBDown` alert is already firing).
- **Silencing and escalation:** Operators attach label-matched time-bounded silences during planned maintenance without modifying alert definitions.

## Cardinality Limits & Failure Modes

### High-Cardinality Explosion

In a [[Time-Series Database]], every unique combination of `(metric_name, label_key=label_value, ...)` creates a distinct time series with its own inverted-index entry and in-memory head chunk. Adding an unbounded dimension such as `user_id`, `request_id`, or raw unnormalized URL paths explodes series count from $10^5$ to $10^8$, causing OOM crashes in ingesters and multi-minute index scans.

**Mitigations:**

- **Ingestion guardrails:** Enforce strict per-tenant caps on active series, labels per metric, and label value length at the collector and ingester; drop or relabel offending series while incrementing a meta-metric (`ingester_discarded_samples_total`).
- **Route high-cardinality data correctly:** Keep metrics low-cardinality (service, route template, status class, region) and route per-user or per-request debugging to structured logs or distributed traces.

### Common Failure Modes

- **Monitoring blindness (monitoring the monitor):** If the alerting pipeline itself fails, no alert fires. Mitigate with a **dead-man's switch** — a continuous `AlwaysFiring` watchdog alert sent to an external paging service that pages on-call if the heartbeat stops arriving.
- **Dashboard thundering herd:** During an incident, hundreds of engineers open the same overview dashboard simultaneously. Mitigate with Query Frontend result caching, request coalescing (singleflight deduplication of identical in-flight queries), and per-tenant query concurrency limits.
- **Out-of-order and late-arriving samples:** Mobile/edge clients or partitioned Kafka replays may deliver samples older than the head block's current high-water mark. Maintain a bounded out-of-order ingestion window (e.g., 10–30 minutes) and reject or route severely delayed samples to a separate backfill pipeline.
- **Clock skew across producers:** Rely on NTP-synchronized hosts and stamp ingestion-side receive time as a fallback or audit check when producer timestamps drift beyond a configured tolerance.

> [!example]- Revision Exercise: Calculating Cardinality Impact
> A service exposes `http_requests_total` with labels `method` (4 values), `status` (10 values), `region` (3 values), and `instance` (50 pods). An engineer accidentally adds `user_id` ($200{,}000$ active users per hour) as a label.
>
> **Question:** How many active time series exist before and after the change, and what happens to a 15-second ingestion pipeline?
>
> **Solution:**
>
> **Step 1: Series count before adding `user_id`.**
>
> $$
> S_{\text{before}} = 4 \times 10 \times 3 \times 50 = 6{,}000 \text{ series}
> $$
>
> **Step 2: Worst-case series count after adding `user_id`.**
>
> $$
> S_{\text{after}} = 6{,}000 \times 200{,}000 = 1.2 \times 10^9 \text{ potential series}
> $$
>
> Even if each user only hits 2 `(method, status)` pairs on 1 pod in an hour, that still spawns $400{,}000+$ brand-new series per hour ($66\times$ the service's baseline) with constant churn, rapidly exhausting the ingester's inverted-index RAM and triggering per-tenant cardinality circuit breakers. Fix by stripping `user_id` via collector relabeling rules and emitting user-scoped events to structured logs instead.

## Related Notes

- [[Time-Series Database]] — internals of LSM/TSDB blocks, Gorilla compression, and inverted label indexes.
- [[Kafka]] — partitioned append-only commit logs, consumer groups, and lag management.
- [[Monitoring - MLOPS]] — model drift, data quality, and ML-specific monitoring metrics built atop telemetry platforms.
- [[Time Series]] — statistical properties of temporal signals, resampling, and anomaly patterns.
- [[Delivery Semantics and Idempotency]] — at-least-once delivery and timestamp-based deduplication.
- [[Search Caching]] — query result caching and step-aligned cache keys.
- [[Tail Latency]] — why p99 latency matters for dashboards and alert evaluation.

## References & Useful Links

[^prom-overview]: [Prometheus Documentation: Overview](https://prometheus.io/) — Pull-based scraping architecture, client libraries, Pushgateway for ephemeral jobs, and Alertmanager routing/deduplication.
[^prom-storage]: [Prometheus Documentation: Storage](https://prometheus.io/docs/prometheus/latest/storage) — Local TSDB write-ahead log (WAL), 2-hour immutable blocks, compaction, and remote-write integration.
[^thanos-design]: [Thanos Documentation: Design & Architecture](https://thanos.io/tip/thanos/design.md) — Sidecar block uploads to object storage, Store Gateway byte-range reads, Compactor downsampling (5m/1h), and global Querier deduplication.
[^otel-collector]: [OpenTelemetry Documentation: Collector Architecture](https://opentelemetry.io/docs/collector/architecture/) — Vendor-agnostic receiver, processor, and exporter pipeline for agent-based push telemetry collection.
