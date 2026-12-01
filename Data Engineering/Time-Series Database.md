---
tags:
  - system-design
  - data-engineering
  - databases
---

## Overview

A **Time-Series Database (TSDB)** is a specialized storage engine optimized for sequences of timestamped measurements — CPU utilization, HTTP p99 latency, IoT sensor readings, stock ticks, or ML model drift counters — indexed by time and a set of descriptive key-value labels (tags).

Time-series workloads look almost nothing like classic OLTP workloads:
- **Massive, sustained append-only writes:** Millions of samples per second arrive in roughly chronological order and are rarely updated in place.
- **Range-scan and aggregation reads:** Queries almost never fetch a single row by primary key; instead they scan a contiguous time window (e.g., the last 1 hour or 7 days) across dozens of series and compute `rate()`, `avg()`, `sum()`, or percentiles.
- **Bulk time-based expiry:** Data loses granular value as it ages and is downsampled or dropped by entire time windows (e.g., "delete everything older than 30 days"), not via scattered single-row `DELETE` statements.

## Why General-Purpose RDBMS Struggles with High-Ingest Metrics

Storing high-frequency infrastructure metrics in a standard B+ Tree relational database (see [[Database Indexing]]) hits four structural bottlenecks:

1. **Random I/O and write amplification on indexes:** Even if timestamps arrive in order, secondary indexes on `(metric_name, host, timestamp)` receive writes scattered across thousands of active leaf pages, triggering page splits, dirty-page flushes, and buffer-pool thrashing.
2. **Per-row storage overhead:** Relational rows carry tuple headers, null bitmaps, transaction IDs (MVCC), and alignment padding — often consuming **40–100+ bytes** for a single `(timestamp, float64)` pair that contains only 16 raw bytes of signal (and compresses down to ~1.4 bytes in a TSDB).[^gorilla]
3. **Expensive TTL deletions:** Deleting expired rows via `DELETE FROM metrics WHERE ts < NOW() - INTERVAL '30 days'` generates huge write-ahead log traffic, leaves fragmented pages, and triggers heavy background `VACUUM`/compaction storms.
4. **Row-oriented layout hurts analytical scans:** Reading just timestamps and values across 1 million samples in a row store pulls unrelated columns and metadata off disk.

## TSDB Storage Architecture: Chunks, WAL, and TSM

Modern TSDBs — including **Prometheus TSDB**[^prom-storage] and **InfluxDB's Time-Structured Merge Tree (TSM)**[^influx-tsm] — borrow the write-optimized philosophy of **Log-Structured Merge Trees (LSM-Trees)** (also seen in [[BigTable]] and [[HBase]]) and tailor it specifically for time-partitioned, columnar data.

### Append-Only Time-Partitioned Blocks and Chunks

Instead of one giant mutable table, data is sliced into **immutable, time-bounded blocks** (for example, 2-hour windows in Prometheus).[^prom-storage] Within each block, samples are grouped **by time series** into compressed **chunks** (columnar streams of timestamps and values).

This design unlocks an $O(1)$ retention policy: when a 2-hour or 24-hour block ages past its retention window, the TSDB simply **unlinks the block directory** from disk — zero row-by-row deletes, zero fragmentation, and zero vacuum overhead.

### The LSM / TSM Write Path

1. **Write-Ahead Log (WAL):** Every incoming batch of samples is appended sequentially to an on-disk WAL for crash durability.[^prom-storage][^influx-tsm]
2. **In-Memory Head / Cache (MemTable):** Simultaneously, samples are appended into an in-memory map keyed by series ID (in Prometheus, the mutable **Head Block**; in InfluxDB TSM, the in-memory **Cache**). Reads merge hot in-memory samples with on-disk blocks transparently.
3. **Flush to Immutable Compressed Files:** Once a time window closes (e.g., every 2 hours) or the memory cache hits a threshold, the engine sorts each series by timestamp, encodes timestamps and values using specialized compression (such as Gorilla), and writes an immutable on-disk **block / TSM file** with its own local index.[^prom-storage][^influx-tsm]
4. **Background Compaction:** A background compactor merges smaller adjacent time blocks (e.g., merging multiple 2-hour blocks into larger multi-hour or multi-day blocks), removes tombstones, and optimizes read fan-in.

```mermaid
flowchart LR
    Ingest["Metrics Ingest (Scrapers / Agents)"]
    WAL[("Sequential WAL (Crash Durability)")]
    Head["In-Memory Head / Cache (Active Series Chunks)"]
    Flush["Periodic Flush (e.g., 2h Window / Size Limit)"]
    B1[("Immutable Block / TSM File 1 (Compressed Chunks + Local Index)")]
    B2[("Immutable Block / TSM File 2 (Compressed Chunks + Local Index)")]
    Compact["Background Compactor"]
    Merged[("Compacted Multi-Hour Block")]
    Drop["TTL Expiry: O(1) Directory Delete"]

    Ingest --> WAL
    Ingest --> Head
    Head --> Flush
    Flush --> B1
    Flush --> B2
    B1 --> Compact
    B2 --> Compact
    Compact --> Merged
    Merged -->|"Past retention window"| Drop
```

## Gorilla Compression: Delta-of-Delta and XOR Floats

In their landmark VLDB 2015 paper, Pelkonen et al. introduced **Gorilla**'s streaming bit-packing algorithms, compressing 16-byte `(64-bit timestamp, 64-bit IEEE 754 float)` samples down to an average of **1.37 bytes per data point** — a ~12x reduction in memory and storage footprint.[^gorilla] Both Prometheus and InfluxDB adopt variants of these exact two algorithms.[^prom-storage][^influx-tsm]

### 1. Delta-of-Delta Timestamp Compression

Monitoring metrics are collected at mostly regular intervals (e.g., every 15 or 60 seconds), so the difference between consecutive timestamps ($\Delta_n$) is nearly constant, making the **delta-of-delta ($D_n$)** almost always `0`.[^gorilla]

After storing a block-aligned header timestamp $t_{-1}$ and the first delta $t_0 - t_{-1}$ (14 bits), each subsequent timestamp $t_n$ computes:

$$
\Delta_n = t_n - t_{n-1}
$$

$$
D_n = \Delta_n - \Delta_{n-1} = (t_n - t_{n-1}) - (t_{n-1} - t_{n-2})
$$

Gorilla then encodes $D_n$ using variable-length control bit prefixes:[^gorilla]

| Delta-of-Delta ($D_n$) Range | Prefix Control Bits | Value Bits | Total Bits Written |
|---|---|---|---|
| $D_n = 0$ | `0` | None | **1 bit** |
| $-63 \le D_n \le 64$ | `10` | 7 bits | **9 bits** |
| $-255 \le D_n \le 256$ | `110` | 9 bits | **12 bits** |
| $-2047 \le D_n \le 2048$ | `1110` | 12 bits | **16 bits** |
| Otherwise | `1111` | 32 bits (64 bits in some variants) | **36 bits** |

Because roughly 96% of production telemetry timestamps arrive at exact intervals ($D_n = 0$), nearly every timestamp shrinks from 64 bits to **1 single bit**.[^gorilla]

### 2. XOR Floating-Point Value Compression

Consecutive metric values (temperature, CPU %, memory usage) change smoothly, so their 64-bit IEEE 754 binary representations share the same sign, exponent, and most significant mantissa bits. Computing the bitwise **XOR** between consecutive values cancels matching bits into long runs of leading and trailing zeros.[^gorilla]

After storing the first value $v_0$ uncompressed (64 bits), each subsequent value $v_n$ computes $X_n = v_n \oplus v_{n-1}$:

1. **Identical value ($X_n = 0$):** Write a single control bit **`0`** (1 bit total).
2. **Meaningful bits fit inside the previous XOR window** (leading zeros $\ge$ previous leading zeros, and trailing zeros $\ge$ previous trailing zeros): Write control bits **`10`**, followed directly by the meaningful bits spanning the previous window (no length metadata needed).
3. **New window required:** Write control bits **`11`**, followed by **5 bits** for the leading-zero count, **6 bits** for the meaningful-bit length, and then the meaningful bits themselves.[^gorilla]

### Worked Numerical Example: Compressing 4 Samples with Gorilla

Suppose a sensor reports 4 samples at roughly 60-second intervals with IEEE 754 binary64 values:

**Inputs:**
- Sample 0: $t_0 = 1000\text{ s}$, $v_0 = 12.0$ (`0x4028000000000000`)
- Sample 1: $t_1 = 1060\text{ s}$, $v_1 = 12.0$ (`0x4028000000000000`)
- Sample 2: $t_2 = 1120\text{ s}$, $v_2 = 13.5$ (`0x402b000000000000`)
- Sample 3: $t_3 = 1182\text{ s}$, $v_3 = 13.0$ (`0x402a000000000000`)

**Step 1: Delta-of-Delta timestamp encoding.**
Assume $t_0$ is stored as a 14-bit offset from the block header, and $\Delta_1 = 1060 - 1000 = 60$ is recorded for Sample 1.

- **Sample 2 ($t_2 = 1120\text{ s}$):** $\Delta_2 = 1120 - 1060 = 60$, so the delta-of-delta is:

$$
D_2 = \Delta_2 - \Delta_1 = 60 - 60 = 0
$$

Gorilla writes bit `0` (**1 bit**).

- **Sample 3 ($t_3 = 1182\text{ s}$):** $\Delta_3 = 1182 - 1120 = 62$, so the delta-of-delta is:

$$
D_3 = \Delta_3 - \Delta_2 = 62 - 60 = +2
$$

Because $-63 \le 2 \le 64$, Gorilla writes prefix `10` plus a 7-bit signed integer for `+2` (**9 bits**).

**Step 2: XOR floating-point encoding.**

- **Sample 0 ($v_0 = 12.0$):** Stored raw (**64 bits**).
- **Sample 1 ($v_1 = 12.0$):**

$$
X_1 = \texttt{0x4028000000000000} \oplus \texttt{0x4028000000000000} = 0
$$

Because the XOR is zero, Gorilla writes bit `0` (**1 bit**).

- **Sample 2 ($v_2 = 13.5$):**

$$
X_2 = \texttt{0x402b000000000000} \oplus \texttt{0x4028000000000000} = \texttt{0x0003000000000000}
$$

In binary, `0x0003` has 14 leading zeros, followed by 2 meaningful bits (`11`), followed by 48 trailing zeros. No prior XOR window exists, so we emit control bits `11` (2 bits) + leading zeros `14` (5 bits: `01110`) + length `2` (6 bits: `000010`) + meaningful bits `11` (2 bits) = **15 bits**.

- **Sample 3 ($v_3 = 13.0$):**

$$
X_3 = \texttt{0x402a000000000000} \oplus \texttt{0x402b000000000000} = \texttt{0x0001000000000000}
$$

Here `0x0001` has 15 leading zeros ($\ge 14$) and 48 trailing zeros ($\ge 48$), so its meaningful bits fit strictly inside Sample 2's window (positions 14–15, bits `01`). We emit control bits `10` (2 bits) + window bits `01` (2 bits) = **4 bits**.

**Step 3: Compare compressed vs raw value size.**

$$
\text{Raw value bits} = 4 \times 64 = 256\text{ bits}
$$

$$
\text{Gorilla value bits} = 64 + 1 + 15 + 4 = 84\text{ bits}
$$

Even across just 4 samples (where the first uncompressed 64-bit float dominates), Gorilla already cuts value size by more than **3x**; over a 2-hour block of 120+ samples, the initial 64-bit cost amortizes away to roughly 1–2 bytes per `(timestamp, value)` pair.

## Inverted Index on Metric Tags and High-Cardinality Explosion

A metric is uniquely identified by its **metric name plus its complete set of `label=value` pairs**, for example:

```text
http_requests_total{service="checkout", region="us-east", status="500"}
```

Each unique combination of metric name and label values creates **one distinct time series** with an internal integer **series ID** (e.g., `series_id = 42`). To answer queries like `sum(http_requests_total{service="checkout", status="500"})`, the TSDB maintains an **[[Inverted Index]]** mapping every `label=value` pair to a sorted **postings list** of matching series IDs — then intersects those postings lists to locate the exact compressed chunks to read.[^prom-storage]

```mermaid
flowchart TD
    Query["Query: service='checkout' AND status='500'"]
    Idx1["Inverted Index: service='checkout' -> Postings [12, 42, 87, 104]"]
    Idx2["Inverted Index: status='500' -> Postings [42, 99, 104]"]
    Intersect["Sorted Postings Intersection -> Series IDs [42, 104]"]
    C42["Compressed Chunk: Series 42 (Delta-of-Delta + XOR)"]
    C104["Compressed Chunk: Series 104 (Delta-of-Delta + XOR)"]

    Query --> Idx1
    Query --> Idx2
    Idx1 --> Intersect
    Idx2 --> Intersect
    Intersect --> C42
    Intersect --> C104
```

### The High-Cardinality Explosion Pitfall

**Cardinality** is the total number of unique active time series — the Cartesian product of the distinct values of all labels attached to a metric. Because the TSDB must hold metadata, postings lists, and active head-block chunk buffers in RAM for *every* active series, unbounded labels destroy TSDB stability.

**Worked Cardinality Calculation:**
Suppose a service emits `http_request_duration_seconds` across 5 regions, 20 endpoints, and 5 HTTP status classes:

$$
\text{Safe cardinality} = 5 \times 20 \times 5 = 500\text{ active series}
$$

Now suppose an engineer accidentally adds `user_id` (1,000,000 active users) as a metric label:

$$
\text{Exploded cardinality} = 5 \times 20 \times 5 \times 1{,}000{,}000 = 500{,}000{,}000\text{ active series}
$$

Even at a modest 2 KB of RAM per active series in the head block and inverted index, 500 million series demands **~1 TB of RAM** — instantly OOM-killing the TSDB and bloating inverted index postings lists until queries time out.

**Rule of thumb:** Keep metric labels strictly **bounded** (`service`, `region`, `env`, `status_class`, `method`). Never put unbounded identifiers (`user_id`, `order_id`, `request_id`, IP address, full URL with query params) into TSDB labels — those belong in structured logs or distributed traces (see [[System_Design - HLD/Metrics Logging and Monitoring System|Metrics Logging and Monitoring System]]).

## Downsampling, Rollups, and Hot / Warm / Cold Tiering

Keeping 10-second-resolution raw metrics for 3 years on fast NVMe disks is both prohibitively expensive and slow to query (scanning 9.4 million raw points per series just to draw a 3-year dashboard chart). Production TSDB architectures combine **downsampling (rollups)** with **tiered storage**:

- **Hot tier (NVMe SSD / RAM, e.g., 2 hours – 7 days):** Stores full raw resolution (e.g., 10s or 15s intervals) to power real-time alerting and incident debugging with sub-second query latency.
- **Warm tier (SSD / Standard disk or cached object store, e.g., 7 – 90 days):** Background rollup jobs downsample raw chunks into coarser intervals (e.g., 1-minute or 5-minute buckets), storing pre-computed aggregates (`min`, `max`, `sum`, `count`) so averages remain mathematically exact (`sum / count`) while reducing data volume by 6x–30x.
- **Cold tier (Object Storage like S3/GCS, e.g., 90 days – years):** Immutable compacted blocks (and hourly rollups) are uploaded directly to cheap object storage (the model used by Thanos, Mimir, and VictoriaMetrics), with stateless query nodes pulling only the needed byte ranges on demand.

```mermaid
flowchart LR
    Ingest["Raw 10s Samples"]
    Hot["Hot Tier: NVMe + RAM (Raw 10s, 0-7 days, Alerts & Live Dashboards)"]
    Rollup1["Downsampler: 5m Rollups (min, max, sum, count)"]
    Warm["Warm Tier: Disk / Object Cache (5m buckets, 7-90 days)"]
    Rollup2["Downsampler: 1h Rollups"]
    Cold["Cold Tier: Object Storage S3/GCS (1h buckets, 90d-3y, Capacity Planning)"]

    Ingest --> Hot
    Hot --> Rollup1
    Rollup1 --> Warm
    Warm --> Rollup2
    Rollup2 --> Cold
```

## Limitations & Common Pitfalls

- **Averaging averages during rollups:** Downsampling a 1-minute `avg` into a 1-hour `avg` by taking the mean of the 60 averages is wrong whenever sample counts differ across minutes. Always store **`sum` and `count`** separately and compute `sum / count` at query time.
- **Out-of-order writes:** Gorilla compression and immutable blocks assume samples arrive mostly in chronological order. Late-arriving mobile or edge telemetry that falls outside the active head window forces costly out-of-order compaction or gets dropped unless the TSDB explicitly enables an out-of-order ingestion window.
- **Treating a TSDB as a relational or event store:** TSDBs do not support multi-table joins, ACID transactions, or arbitrary in-place row updates. Use an OLTP RDBMS for transactional state and a TSDB strictly for append-only measurements.
- **Unbounded label churn (ephemeral containers):** Even if *concurrent* cardinality is modest (e.g., 500 pods), rotating Kubernetes pod names every 5 minutes injects thousands of new `pod_id` label values per hour into the inverted index, causing **label churn** that balloons index memory across a 2-hour block.

## Revision Exercise

> [!example] Exercise: Diagnosing TSDB OOMs and Estimating Compression
> Your platform scrapes metrics every **15 seconds** from 2,000 microservices pods.
> 1. A developer adds a `customer_email` label to the `checkout_latency_ms` metric so they can filter latency by customer on a dashboard. Within 20 minutes, the TSDB cluster runs out of memory. Explain *mechanically* what filled RAM and where `customer_email` should be recorded instead.
> 2. Using Gorilla's delta-of-delta encoding, suppose four consecutive timestamps arrive at $t_0 = 100$, $t_1 = 115$, $t_2 = 130$, and $t_3 = 148$ seconds. Compute $D_2$ and $D_3$, and state how many bits Gorilla writes for $t_2$ and $t_3$.

> [!tip]- Solution
> 1. **Cause of OOM:** Every unique `customer_email` multiplied the number of active time series in the TSDB. Each new series allocated an entry in the **in-memory inverted index** (label strings + postings lists) plus an active **head-block chunk buffer** in RAM. Because customer emails are unbounded (high cardinality), memory grew linearly with unique customers until the process hit its memory limit. *Fix:* Remove `customer_email` from TSDB labels (keep only bounded labels like `tier="enterprise"` or `region`), and record `customer_email` in **structured logs** or **distributed trace spans** for per-customer debugging.
> 2. **Delta-of-delta calculation:**
>    - First-order deltas are $\Delta_1 = 15$, $\Delta_2 = 15$, and $\Delta_3 = 18$.
>    - **For $t_2$:**
>
>      $$
>      D_2 = \Delta_2 - \Delta_1 = 15 - 15 = 0
>      $$
>
>      Gorilla writes **`0`** (**1 bit**).
>    - **For $t_3$:**
>
>      $$
>      D_3 = \Delta_3 - \Delta_2 = 18 - 15 = +3
>      $$
>
>      Because $-63 \le 3 \le 64$, Gorilla writes prefix **`10`** (2 bits) + 7-bit signed value for `+3` = **9 bits** total.

## Related Notes

- [[System_Design - HLD/Metrics Logging and Monitoring System|Metrics Logging and Monitoring System]] — Full observability architecture combining TSDB metrics, log pipelines, alerting, and cardinality guardrails.
- [[Database Indexing]] — Why general-purpose B+ Trees excel at OLTP lookups yet suffer write amplification and random I/O under high-ingest metrics.
- [[Inverted Index]] — Postings-list structure used by TSDBs to match arbitrary tag/label filters quickly.
- [[Monitoring - MLOPS]] — Tracking model drift, feature distributions, and serving latency over time.
- [[Time Series]] — Statistical and forecasting foundations for time-ordered data.
- [[7 Database Paradigms]] — Where TSDBs sit alongside relational, key-value, columnar, and graph engines.
- [[BigTable]] — Classic LSM-Tree storage architecture that inspired TSM and modern TSDB write paths.

## References & Useful Links

[^gorilla]: [Pelkonen et al. (VLDB 2015): Gorilla — A Fast, Scalable, In-Memory Time Series Database](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf) — Original paper defining delta-of-delta timestamp bit-bucketing, XOR floating-point compression, and the ~1.37 bytes/point production benchmark.
[^prom-storage]: [Prometheus Documentation: Local Storage (TSDB)](https://prometheus.io/docs/prometheus/latest/storage/) — Official reference for Prometheus's WAL, 2-hour immutable blocks, chunks, inverted index, and compaction lifecycle.
[^influx-tsm]: [InfluxDB v2 Internals: Storage Engine (TSM & TSI)](https://docs.influxdata.com/influxdb/v2/reference/internals/storage-engine/) — Architecture of the Time-Structured Merge Tree (WAL, Cache, TSM files) and Time Series Index.
