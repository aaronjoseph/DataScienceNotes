---
tags:
  - system-design
  - hld
  - data-engineering
  - distributed-systems
  - databases
---

## Interview Question

A production microservice consumes events from [[Kafka]] and performs **database reads and writes for every event**. At **$100{,}000\text{ events/sec}$**, the pipeline runs smoothly with near-zero consumer lag. When upstream traffic grows to **$500{,}000\text{ events/sec}$**, **consumer lag grows continuously** and the service never catches up.

Walk through how you would:

1. Systematically triage the incident — which metrics, dashboards, and query plans do you inspect first?
2. Isolate whether the bottleneck is in Kafka partitioning, the consumer runtime, database reads, or database writes.
3. Diagnose indexing failure modes (missing read indexes versus write-amplifying over-indexing).
4. Re-architect the pipeline to sustain $500{,}000\text{ events/sec}$ reliably, with headroom to drain accumulated backlog.

## Mental Model: Why Consumer Lag Grows

For any Kafka partition $i$, **consumer lag** is the difference between the latest offset written by producers (Log End Offset, $\text{LEO}_i$) and the consumer group's committed offset ($O_i$):

$$
\text{Lag}_i = \text{LEO}_i - O_i
$$

Let $\lambda$ be the aggregate event arrival rate (events/sec) and $\mu$ be the consumer group's maximum sustainable processing throughput (events/sec). Whenever $\lambda > \mu$, total lag grows linearly with time $t$:

$$
\frac{d\,\text{Lag}}{dt} = \lambda - \mu
$$

If a system comfortably serves $100\text{K events/sec}$ ($\mu \ge 100\text{K}$) and suddenly collapses at $500\text{K events/sec}$, one of two things happened: either the pipeline hit a **hard concurrency ceiling** (for example, too few partitions or DB connections), or it crossed a **non-linear knee** (buffer-pool thrashing, disk IOPS saturation, row-lock queueing, or GC-induced rebalance storms) where $\mu$ actually *drops* as load increases (see [[Latency vs Throughput]] and [[Tail Latency]]).

### Architecture Bottleneck Map

```mermaid
flowchart LR
    Prod["Producers (500K events/sec)"] --> Topic["Kafka Topic (P Partitions)"]
    Topic --> CG["Consumer Group (C Instances, poll loop)"]
    CG --> Pool["DB Connection Pool"]
    Pool --> DB["Database Primary (CPU, Buffer Pool, IOPS, Locks, WAL)"]
    DB -. "Slow queries or lock waits" .-> Pool
    Pool -. "Connection exhaustion" .-> CG
    CG -. "max.poll.interval.ms breach triggers rebalance" .-> Topic
```

Every layer along this chain can become the sole bottleneck, and downstream slowness propagates backward: slow DB writes stall connection checkout, which stalls the consumer `poll()` loop, which can breach `max.poll.interval.ms` and trigger cascading consumer group rebalances[^kafka-configs]—driving effective throughput even lower.

## Phase 1: Systematic Triage — Metrics to Request First

In a production debugging interview, **never jump straight to solutions** ("just add Kafka partitions" or "add Redis"). Request telemetry in four structured layers so you narrow the root cause with evidence:

| Diagnostic Layer | Exact Metrics & Signals to Inspect | What a Problem Here Looks Like |
|---|---|---|
| **1. Kafka & Consumer Group** | Per-partition lag (min/median/max), partition count $P$ vs consumer count $C$, rebalance rate, commit latency, `records-lag-max` | One partition lags while others are at 0 (**hot key skew**); frequent rebalances (**poll timeout / GC storm**); $C > P$ (**idle consumers**) |
| **2. Consumer App / Runtime** | CPU utilization, heap & GC pause duration/frequency, thread-pool queue depth, DB connection-pool wait time, serialization CPU | High CPU + low DB wait (**app/deserialization bottleneck**); low CPU + high pool wait (**downstream DB bottleneck**); long STW GC pauses (**rebalance trigger**) |
| **3. Database Infrastructure** | CPU, RAM & buffer-pool cache hit ratio, read/write IOPS, disk queue depth, WAL/redo flush latency, active connections, lock wait time | Buffer-pool hit ratio drops from $99\%$ to $70\%$ (**working-set spill to disk**); high disk write latency (**IOPS/WAL ceiling**); high lock waits (**hot-row contention**) |
| **4. Query & Workload Profile** | Read-to-write ratio per event, top queries by total time (`pg_stat_statements`), `EXPLAIN (ANALYZE, BUFFERS)` plans, index count & bloat | `Seq Scan` or huge `Index Scan` on read (**missing/bad index**); fast reads + slow `INSERT`/`UPDATE` across many secondary indexes (**write amplification**) |

The single fastest way to separate **compute-bound consumers** from **database-bound consumers** is comparing **consumer CPU utilization** against **DB call latency (p50/p99)**:

- High consumer CPU ($> 85\%$) and fast DB calls ($< 1\text{ ms}$) $\implies$ bottleneck is in the consumer tier (deserialization, validation, encryption, or insufficient partitions/pods).
- Low consumer CPU ($< 30\%$) with consumers blocked waiting on DB calls or connection pool checkout $\implies$ bottleneck is in the database tier (or network/pool sizing).

## Phase 2: Diagnostic Decision Tree

```mermaid
flowchart TD
    Start["Consumer lag growing at 500K events/sec"] --> Skew{"Is lag concentrated on a few partitions?"}
    Skew -- "Yes (skewed)" --> HotKey["Root Cause: Hot Partition Key or Uneven Assignment"]
    Skew -- "No (uniform across partitions)" --> Rebal{"Are consumer group rebalances occurring frequently?"}
    Rebal -- "Yes" --> PollTO["Root Cause: GC Pauses, Poison Pill, or max.poll.interval.ms Breach"]
    Rebal -- "No" --> AppCPU{"Is consumer CPU or network saturated?"}
    AppCPU -- "Yes" --> ScaleApp["Scale consumers up to P, increase P if needed, optimize app"]
    AppCPU -- "No (consumers waiting on DB)" --> DBProfile{"Inspect DB metrics and EXPLAIN ANALYZE"}
    DBProfile -- "High lock waits" --> HotRow["Root Cause: Hot-Row Contention or Long Transactions"]
    DBProfile -- "High read IOPS or Seq Scan" --> MissingIdx["Root Cause: Missing Index or Buffer Pool Thrashing"]
    DBProfile -- "High write IOPS or WAL wait" --> WriteAmp["Root Cause: Over-Indexing, Single-Row Commits, or Primary Ceiling"]
```

## Phase 3: Deep Dive — The Database Indexing Paradox

When a consumer performs **both reads and writes per event**, [[Database Indexing]] cuts in both directions. Moving from $100\text{K}$ to $500\text{K events/sec}$ frequently exposes one of two opposite indexing pathologies:

### 1. Under-Indexing (Read Bottleneck)

Suppose every event executes a lookup (for example, fetching user state or checking an entity record) before writing:

- **Missing or mismatched composite index:** A query filtering on `(tenant_id, external_ref)` without a matching index—or with the columns in the wrong leading order—falls back to sequential scans or wide index scans.
- **Why it worked at 100K/sec and broke at 500K/sec:** At lower volume, hot pages stayed warm in the database buffer pool (RAM). At $5\times$ load, concurrent scans evict warm pages, buffer-pool hit ratio collapses, and disk read latency spikes from microseconds to milliseconds.
- **Fix:** Add targeted composite indexes matching the exact `WHERE` predicate and, where practical, use **covering indexes** (`INCLUDE (col1, col2)` in PostgreSQL) to enable **index-only scans** that avoid heap table fetches entirely.[^pg-index-only]

### 2. Over-Indexing (Write Amplification Bottleneck)

Now suppose the table has grown organically over time to carry 8–10 secondary B-tree indexes supporting dashboards, ad-hoc queries, and legacy services:

- **Cost of every write:** Each `INSERT` or indexed-column `UPDATE` must modify the heap page, append to the Write-Ahead Log (WAL), **and** traverse, lock, and dirty a leaf page in *every* affected secondary B-tree index (triggering page splits and random disk I/O during checkpoints).
- **Why it worked at 100K/sec and broke at 500K/sec:** If each event touches 1 heap page + 8 secondary index pages, $500\text{K writes/sec}$ generates up to $4.5\text{M}$ page modifications/sec. Even with SSDs, dirty-page flushing, WAL fsyncs, and B-tree page latch contention saturate the primary.
- **Fix:** Audit unused or redundant indexes (`pg_stat_user_indexes`), drop analytics indexes from the OLTP write path (serve reporting from a read replica or analytical store via CDC), and avoid random UUID primary keys (`UUIDv4`) that destroy B-tree locality in favor of time-ordered keys (`UUIDv7` or monotonic IDs).

### 3. Hot-Row Contention

Even with ideal indexes, if thousands of events per second update the **same row** (such as a global counter or a popular merchant's ledger balance), PostgreSQL/MySQL row locks serialize those transactions. Mitigate by **coalescing updates in memory** across a micro-batch before writing, or by sharding hot counters into $N$ sub-rows summed asynchronously.

## Phase 4: Remediation Playbook (Scaling to 500K Events/sec)

Fixing a 5x traffic cliff rarely comes from a single tweak; combine five orthogonal levers in order of leverage:

### 1. Align Kafka Partitions with Consumer Parallelism

In [[Kafka]], a partition is assigned to **at most one consumer** inside a consumer group.[^kafka-design]

- If the topic has $P = 32$ partitions, scaling the deployment from 32 pods to 64 pods leaves **32 pods completely idle**.
- Increase partition count $P$ to match target parallelism plus headroom for backlog catch-up and rolling restarts (note: increasing $P$ changes hash-based key-to-partition routing, so coordinate if strict key ordering matters across the transition).
- If lag is skewed to 1–2 partitions, fix the producer partition key (use a finer-grained entity key or salt hot keys).

### 2. Micro-Batch Reads and Writes (Highest-Leverage Fix)

Processing $500{,}000$ events/sec one database round-trip at a time requires $500{,}000$ individual network RTTs, SQL parses, and transaction commits per second. Instead, process each `poll()` batch as a unit:

1. **Pull a batch** (for example, `max.poll.records = 250` to $500$, bounded by a short flush timer such as $20\text{ ms}$).
2. **Coalesce in memory:** If 12 events in the batch update the same `entity_id`, merge them in memory into 1 net state transition.
3. **Bulk read:** Fetch missing keys in one query (`SELECT ... WHERE id = ANY($1)`).
4. **Bulk write:** Execute one multi-row `INSERT ... ON CONFLICT DO UPDATE` (or `UNNEST` / `COPY` staging upsert) inside a single transaction.
5. **Commit offsets manually** only after the batch transaction commits durably (preserving at-least-once semantics; see [[Delivery Semantics and Idempotency]]).

```mermaid
sequenceDiagram
    participant Kafka as Kafka Partition
    participant Consumer as Consumer Worker
    participant Cache as Read Cache (Redis/Local)
    participant DB as Sharded DB

    Note over Kafka,DB: Before - 1 event = 1 read + 1 write RTT (fails at 500K/sec)
    Kafka->>Consumer: Event 1
    Consumer->>DB: SELECT by id (RTT 1)
    Consumer->>DB: INSERT/UPDATE row (RTT 2 + commit)

    Note over Kafka,DB: After - Micro-batching + Caching + Bulk Upsert
    Kafka->>Consumer: poll() returns batch of 250 events
    Consumer->>Consumer: Deduplicate and coalesce same-key updates
    Consumer->>Cache: MGET 250 keys (90 percent hit rate)
    Cache-->>Consumer: 225 hits, 25 misses
    Consumer->>DB: Single bulk SELECT for 25 missing keys
    DB-->>Consumer: 25 rows (populate cache)
    Consumer->>DB: Single bulk UPSERT for batch in 1 transaction
    DB-->>Consumer: Commit OK
    Consumer->>Kafka: commitSync(batch offsets)
```

### 3. Cache Hot Reads

If the per-event DB read fetches slowly changing reference data (account metadata, feature flags, pricing rules), put a cache in front of the database (see [[Search Caching]]):

- **L1 in-process LRU cache** (sub-microsecond reads, short TTL or Kafka compacted-topic invalidation) for small, hot lookup sets.
- **L2 distributed cache (Redis)** with pipelined `MGET` per batch for larger working sets.
- Achieving a $90\%$ cache hit rate cuts $500\text{K reads/sec}$ down to $50\text{K DB reads/sec}$, freeing DB CPU and buffer-pool memory for writes.

### 4. Apply Backpressure Safely (`pause()` and `resume()`)

When the database slows down temporarily (checkpoint spike, failover, burst), naive consumers either crash-loop or block inside processing until `max.poll.interval.ms` expires, triggering a stop-the-world rebalance storm.[^kafka-configs]

The safe backpressure pattern:

- Call `consumer.pause(assignedPartitions)` when downstream latency or error rate crosses a circuit-breaker threshold.
- **Keep calling `poll()` in the main loop** even while paused: `poll()` returns zero records for paused partitions, but satisfies `max.poll.interval.ms` and keeps group membership alive without triggering rebalances.[^kafka-configs]
- Periodically probe DB health; once latency recovers, call `consumer.resume(assignedPartitions)`.

```mermaid
stateDiagram-v2
    [*] --> POLLING: partitions assigned
    POLLING --> BATCH_PROCESSING: records fetched
    BATCH_PROCESSING --> COMMITTING: DB bulk write succeeded
    COMMITTING --> POLLING: offsets committed
    BATCH_PROCESSING --> BACKPRESSURE_PAUSED: DB latency or errors exceed threshold
    BACKPRESSURE_PAUSED --> BACKPRESSURE_PAUSED: keep calling poll() with zero records
    BACKPRESSURE_PAUSED --> POLLING: health probe passes and resume() called
    POLLING --> REBALANCING: group membership changed
    REBALANCING --> POLLING: new partitions assigned
```

### 5. Scale the Database Horizontally (`Sharding` & Partitioning)

Even with batching and caching, a single relational primary has a physical ceiling on WAL flush throughput and write IOPS.

- **Application-level sharding ([[Database Sharding]]):** Shard the database by the **exact same entity key** (or consistent hash ring; see [[System_Design - HLD/Consistent Hashing|Consistent Hashing]]) used to partition the Kafka topic. That way, each Kafka partition maps cleanly to a small subset of shards without cross-shard distributed transactions.
- **Time-based table partitioning:** For append-heavy event or ledger tables, use range partitioning by day or hour so active indexes stay small enough to remain resident in RAM and expired partitions can be dropped without vacuum overhead.[^pg-partitioning]
- **Consider write-optimized stores:** If the workload is pure key-value ingestion or append-only telemetry without relational joins, an LSM-tree store (Cassandra, ScyllaDB, DynamoDB) absorbs $500\text{K writes/sec}$ far more easily than B-tree random writes.

## Worked Example: Throughput & Partition Sizing Calculation

**Inputs:**

- Upstream arrival rate: $\lambda = 500{,}000\text{ events/sec}$
- Initial setup: $P = 32$ partitions, $C = 32$ single-threaded consumer workers
- Under DB contention at 5x load, per-event synchronous read + write latency degrades to $t_{\text{single}} = 2.0\text{ ms}$
- Proposed redesign: micro-batch size $B = 250$ events, $90\%$ read cache hit rate, bulk read + bulk upsert time $t_{\text{batch}} = 10.0\text{ ms}$ per batch
- Desired catch-up headroom factor (to drain lag after incidents): $h = 1.5$
- Database sharded into $S = 4$ primary shards

**Step 1: Maximum throughput of the original single-event pipeline.**

$$
\mu_{\text{single}} = C \times \frac{1}{t_{\text{single}}} = 32 \times \frac{1}{0.002\text{ s}} = 16{,}000\text{ events/sec}
$$

**Step 2: Lag accumulation rate before remediation.**

$$
\frac{d\,\text{Lag}}{dt} = \lambda - \mu_{\text{single}} = 500{,}000 - 16{,}000 = 484{,}000\text{ events/sec}
$$

**Step 3: Per-partition throughput after micro-batching and caching.**

$$
\mu_{\text{part,batch}} = \frac{B}{t_{\text{batch}}} = \frac{250\text{ events}}{0.010\text{ s}} = 25{,}000\text{ events/sec per partition}
$$

**Step 4: Minimum partitions required with $1.5\times$ catch-up headroom.**

$$
P_{\min} = \left\lceil \frac{h \cdot \lambda}{\mu_{\text{part,batch}}} \right\rceil = \left\lceil \frac{1.5 \times 500{,}000}{25{,}000} \right\rceil = 30\text{ partitions}
$$

**Step 5: Aggregate batch commit rate per database shard (at $500{,}000\text{ events/sec}$).**

$$
R_{\text{batch,total}} = \frac{500{,}000}{250} = 2{,}000\text{ batch commits/sec}
$$

$$
R_{\text{batch,shard}} = \frac{2{,}000}{4} = 500\text{ batch commits/sec per shard}
$$

In the original architecture, $2\text{ ms}$ of DB contention collapses total cluster throughput to just $16{,}000\text{ events/sec}$, causing lag to explode by nearly half a million messages every second. By switching to $250$-event micro-batches with read caching, each partition sustains $25{,}000\text{ events/sec}$—so even $30$ partitions meet the $1.5\times$ catch-up target (in practice, provision **$P = 64$ partitions** to absorb burst spikes, uneven key distribution, and rolling restarts). Crucially, total database commits drop from $500{,}000\text{ tx/sec}$ on one primary to just **$500$ bulk transactions/sec per shard** across 4 shards, moving the database safely back into its linear operating region.

## Limitations & Common Pitfalls

- **Adding consumer pods without checking partition count:** Scaling beyond $C = P$ wastes compute and adds zero throughput.
- **Auto-commit (`enable.auto.commit=true`) with async worker threads:** Committing offsets on a timer before the database batch finishes risks silent data loss if a consumer crashes mid-batch. Always disable auto-commit and commit offsets explicitly after the DB transaction commits.
- **Using `pause()` without continuing `poll()`:** Stopping `poll()` triggers a `max.poll.interval.ms` rebalance even when partitions are paused.[^kafka-configs]
- **Unbounded batch sizes:** Making batches too large (for example, $10{,}000$ rows) increases end-to-end event latency, inflates transaction lock duration, and risks out-of-memory errors during spikes. Tune batch size (typically $100$–$500$) alongside a max-wait flush interval.
- **Forgetting idempotency on batch retries:** If a batch crashes after committing to the DB but before committing the Kafka offset, the entire batch will be redelivered. Ensure bulk upserts are idempotent (`ON CONFLICT DO UPDATE` with version/timestamp guards; see [[Delivery Semantics and Idempotency]]).

## Related Notes

- [[Kafka]] — partitions, consumer groups, rebalancing, and offset management fundamentals.
- [[Database Indexing]] — B-tree read optimization vs. write amplification trade-offs.
- [[Database Sharding]] — horizontal write scaling and shard-key alignment.
- [[Search Caching]] — cache-aside, invalidation, and reducing hot read load on databases.
- [[Delivery Semantics and Idempotency]] — manual offset commits and idempotent batch upserts.
- [[Latency vs Throughput]] — queueing knees and why batching trades slight latency for massive throughput.
- [[Tail Latency]] — how p99 DB stalls cascade into consumer lag and rebalance storms.
- [[System_Design - HLD/Consistent Hashing|Consistent Hashing]] — mapping entity keys evenly across database shards.

## References & Useful Links

[^kafka-design]: [Apache Kafka Documentation: Design](https://kafka.apache.org/documentation/#design) — Explains partition-based parallelism, exclusive partition assignment within consumer groups, and sequential log efficiency.
[^kafka-configs]: [Apache Kafka Documentation: Consumer Configs](https://kafka.apache.org/documentation/#consumerconfigs) — Documents `max.poll.interval.ms`, `max.poll.records`, `session.timeout.ms`, and consumer liveness semantics.
[^pg-index-only]: [PostgreSQL Documentation: Index-Only Scans and Covering Indexes](https://www.postgresql.org/docs/current/indexes-index-only-scans.html) — Details how covering indexes eliminate heap fetches for high-frequency lookups.
[^pg-partitioning]: [PostgreSQL Documentation: Table Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html) — Explains declarative range and hash partitioning to keep hot indexes in memory and drop old data cleanly.
