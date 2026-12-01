---
tags:
  - system-design
  - hld
  - backend
  - distributed-systems
---

## Interview Question

Design a **Distributed Job Scheduler** that triggers millions of **one-off delayed jobs** (such as expiring an unpaid reservation in 15 minutes or sending a reminder at a specific timestamp) and **recurring cron jobs** (such as generating nightly invoices or refreshing materialized summaries) with high availability, fault tolerance, and minimal trigger drift.

Typical follow-up questions:

1. How do you ensure a job is not dispatched twice when multiple scheduler nodes poll the database simultaneously?
2. What happens if a worker crashes—or freezes in a long GC pause—halfway through executing a job?
3. How do you scale the schedule database when millions of jobs are scheduled at the top of the hour?
4. How do you handle recurring cron jobs when a previous run is still in progress or after a system outage?

## Requirements

**Functional**

- Create, update, pause, resume, and cancel **one-off delayed jobs** (`run_at`) and **recurring cron jobs** (`cron_expr` with explicit IANA timezone).
- Support configurable **retry policies** (max retries, exponential backoff), **execution timeouts**, and **concurrency policies** for recurring jobs (`ALLOW`, `FORBID`, `REPLACE`).
- Dispatch job executions reliably to downstream HTTP webhooks, RPC handlers, or internal message queues.
- Record **execution history** (attempt timestamps, status, latency, failure reason) and route permanently failed runs to a **Dead-Letter Queue (DLQ)**.

**Non-Functional**

- **Low trigger drift:** p99 scheduling delay (time between `scheduled_for` and dispatch) under $1\text{ s}$ for normal workloads.
- **High availability:** No single point of failure; losing a scheduler node or worker node must not drop scheduled jobs.
- **At-least-once execution:** Never silently drop a due job; pair with deterministic execution IDs so job handlers can achieve effectively-once behavior (see [[Delivery Semantics and Idempotency]]).
- **Horizontal scalability:** Scale smoothly to tens of millions of active schedules and bursty top-of-the-hour execution spikes.

## Capacity & Back-of-the-Envelope Estimation

**Inputs (illustrative workload):**

- Active scheduled jobs: $10\text{M}$
- Total job executions per day: $50\text{M}$
- Top-of-the-hour burst multiplier (many cron expressions align on `:00` minutes): $15\times$ average rate
- Average job definition record size: $1\text{ KB}$
- Average execution history record size: $500\text{ B}$, retained for $30\text{ days}$

**Step 1: Average job execution rate.**

$$
\lambda_{\text{avg}} = \frac{50 \times 10^6}{86{,}400\text{ s}} \approx 579\text{ executions/sec}
$$

**Step 2: Peak burst execution rate (top-of-the-hour spikes).**

$$
\lambda_{\text{peak}} = 15 \times 579 \approx 8{,}685\text{ executions/sec}
$$

**Step 3: Job definition storage and 30-day execution history storage.**

$$
S_{\text{defs}} = 10 \times 10^6 \times 1\text{ KB} = 10\text{ GB}
$$

$$
S_{\text{hist},30\text{d}} = 50 \times 10^6 \times 500\text{ B} \times 30 = 750\text{ GB}
$$

Notice the key design lesson: $10\text{ GB}$ of job definitions and $579\text{ executions/sec}$ on average look tiny, so naive designs under-provision. The real scaling stress comes from **aligned cron bursts** (nearly $9{,}000\text{ executions/sec}$ at midnight UTC or top-of-the-hour) and **$750\text{ GB}$/month of append-heavy execution logs** that will bloat indexes unless separated and time-partitioned.

## High-Level Architecture

Split the system into three decoupled planes: a **Control Plane** (API + durable schedule store), a **Scheduling Plane** (sharded horizon pollers + in-memory timing wheels), and an **Execution Plane** ([[Kafka]] + stateless workers + stuck-job reaper).

```mermaid
flowchart LR
    Client["Clients and Internal Services"] --> API["Job Management API"]
    API --> MetaDB[("Sharded and Partitioned Schedule DB")]
    Sched["Sharded Scheduler Fleet (Poller + Timing Wheel)"] <--> MetaDB
    Reaper["Stuck-Job Lease Reaper"] <--> MetaDB
    Sched --> Queue["Kafka Execution Topics (Partitioned by Priority)"]
    Queue --> Workers["Stateless Worker Pool"]
    Workers --> Handlers["Downstream Services or Webhooks"]
    Workers --> MetaDB
    Workers --> HistDB[("Execution History Store")]
    Workers --> DLQ["Dead-Letter Queue"]
```

### Two-Tier Scheduling: Horizon Poller + Timing Wheel

Polling the database every $10\text{ ms}$ creates massive unnecessary query load, while polling every $60\text{ s}$ causes unacceptable scheduling drift. Combine both:

1. **Coarse DB Horizon Poller:** Every $5\text{ s}$, each scheduler instance claims jobs assigned to its shards whose `next_run_at` falls within the next lookahead window (for example, `NOW() + 30 seconds`) and marks them `LEASED` with an expiration timestamp.
2. **Fine-Grained In-Memory Timing Wheel (or Min-Heap):** Claimed jobs sit in the scheduler's local hierarchical timing wheel with $100\text{ ms}$ tick resolution. When a job's exact timestamp arrives, the scheduler publishes an execution message to [[Kafka]]. If the scheduler crashes before firing, the job's lease expires and the Reaper returns it to `SCHEDULED` so another scheduler picks it up.

## Coordination Deep Dive: Leader Election vs. DB Leasing & Fencing Tokens

### Comparing Coordination Mechanisms

| Approach | How Work Is Claimed | Strengths | Weaknesses |
|---|---|---|---|
| **Single Leader Election (ZooKeeper / etcd)** | One active leader scans due jobs and dispatches to workers | Simple conceptual model; no DB contention | Leader becomes a vertical bottleneck; failover pause during re-election |
| **Sharded Leader / Ownership ([[System_Design - HLD/Consistent Hashing\|Consistent Hashing]])** | Each scheduler owns a subset of logical shards via coordinator leases | Scales horizontally; zero cross-scheduler DB lock contention | Needs careful rebalance handling and fencing on split-brain |
| **Stateless DB Leasing (`SKIP LOCKED`)** | Any scheduler polls DB with `SELECT ... FOR UPDATE SKIP LOCKED` | Zero external consensus dependency; easy elastic autoscaling | Higher DB lock/index traffic at extreme concurrency unless combined with shard partitioning |

Production schedulers commonly combine **shard ownership** (each scheduler primarily polls its assigned `shard_id` range) with **`SELECT ... FOR UPDATE SKIP LOCKED`** as a safety net so overlapping polls during rebalances never block or double-claim a row.[^pg-select]

### Atomic Job Claim with `FOR UPDATE SKIP LOCKED`

PostgreSQL's `FOR UPDATE SKIP LOCKED` locks matching due rows for the current transaction while immediately skipping rows already locked by concurrent pollers, avoiding both duplicate claims and head-of-line blocking.[^pg-select] Sketch (not executed here):

```sql
WITH claimed AS (
    SELECT execution_id
    FROM scheduled_executions
    WHERE shard_id = ANY($1)
      AND status = 'SCHEDULED'
      AND scheduled_for <= NOW() + INTERVAL '30 seconds'
    ORDER BY scheduled_for ASC
    LIMIT 200
    FOR UPDATE SKIP LOCKED
)
UPDATE scheduled_executions e
SET status = 'LEASED',
    leased_by = $2,
    lease_expires_at = NOW() + INTERVAL '60 seconds',
    fencing_token = e.fencing_token + 1
FROM claimed
WHERE e.execution_id = claimed.execution_id
RETURNING e.execution_id, e.job_id, e.scheduled_for, e.fencing_token, e.payload;
```

### Lease Heartbeats & Fencing Tokens

Leases with timeouts prevent crashed workers from holding jobs forever, **but timeouts alone do not guarantee safety**. As Martin Kleppmann demonstrates in his analysis of distributed locks, a worker can freeze in a long Garbage Collection (GC) pause or network stall, let its lease expire while another worker takes over, and then wake up unaware that it lost ownership and overwrite the newer worker's state.[^kleppmann-locks]

To make lease expiration safe:

1. **Monotonic Fencing Token:** Every time a job execution is claimed or re-leased, the database atomically increments `fencing_token` ($1 \rightarrow 2 \rightarrow 3$).
2. **Heartbeats:** While running, a worker renews `lease_expires_at` periodically (for example, every $20\text{ s}$ for a $60\text{ s}$ lease) **only if its token still matches** (`WHERE execution_id = $1 AND fencing_token = $2`).
3. **Fenced State Commits & Storage Checks:** When the worker reports completion (or writes to a downstream resource that supports optimistic concurrency), it includes `fencing_token`. The database rejects any heartbeat or completion whose token is lower than the current stored `fencing_token`.[^kleppmann-locks]

### Worker Crash / GC Pause Recovery Flow

```mermaid
sequenceDiagram
    participant Sched as Scheduler / Reaper
    participant DB as Schedule DB
    participant WA as Worker A
    participant WB as Worker B
    participant Store as Downstream Store

    Sched->>DB: Claim due job (FOR UPDATE SKIP LOCKED)
    DB-->>Sched: Lease granted (fencing_token = 1, ttl = 60s)
    Sched->>WA: Dispatch execution (token = 1)
    WA->>WA: Starts processing then freezes in 70s GC pause
    Note over DB: At t = 60s lease_expires_at passes (no heartbeat)
    Sched->>DB: Reaper scans expired leases and reclaims job
    DB-->>Sched: New lease granted (fencing_token = 2, ttl = 60s)
    Sched->>WB: Dispatch execution (token = 2)
    WB->>Store: Execute idempotent write (token = 2, exec_key)
    Store-->>WB: 200 OK (max token = 2)
    WB->>DB: Mark SUCCEEDED WHERE fencing_token = 2
    DB-->>WB: 1 row updated
    Note over WA: At t = 75s Worker A wakes up from GC pause
    WA->>Store: Stale write (token = 1)
    Store-->>WA: Rejected (1 < 2)
    WA->>DB: Mark SUCCEEDED WHERE fencing_token = 1
    DB-->>WA: 0 rows updated (stale lease rejected)
```

## Execution Semantics, Retries, DLQ & Stuck-Job Reaper

### At-Least-Once Execution + Idempotency

Because a worker can complete an external side effect and crash before updating the scheduler DB, a distributed scheduler provides **at-least-once execution**. Every scheduled execution carries a deterministic **idempotency key** derived from `(job_id, scheduled_for)` (for example, `job_901:2026-10-01T00:00:00Z`). Downstream handlers persist and check that key so redeliveries never double-charge or emit duplicate work (see [[Delivery Semantics and Idempotency]]).

### Recurring Cron Scheduling & Misfire Policies

- **Advancing `next_run_at`:** Compute and insert the next recurring execution **atomically when the current run is dispatched (or completed, depending on policy)** so a single missed beat does not stall the entire schedule.
- **Concurrency policies:**
  - `ALLOW`: Run the next scheduled instance even if the previous one is still running.
  - `FORBID`: Skip or queue the new occurrence until the active execution finishes.
  - `REPLACE`: Cancel the previous stale execution and start the new one.
- **Misfire handling (after extended downtime):** Configure per job whether missed runs should `SKIP_MISSED` (jump straight to the next future tick), `RUN_ONCE` (coalesce all missed ticks into one catch-up run), or `CATCH_UP_ALL` (replay every missed window sequentially, used for financial/ETL pipelines).

### Retries, DLQ & Lease Reaper

- **Transient failure:** Worker records the error and transitions the execution to `RETRY_WAIT`, computing the next delay with exponential backoff and **Full Jitter**[^aws-backoff] for attempt $k \ge 0$, base delay $b$, and cap $c$:

  $$
  t_{\text{backoff}}(k) \sim \text{Uniform}\!\left(0,\; \min\left(c,\; b \cdot 2^{k}\right)\right)
  $$
- **Permanent failure or max retries exhausted:** Mark execution `DEAD_LETTER`, publish details to the DLQ topic, and alert the owning team with a one-click replay API.
- **Stuck-job reaper:** Runs on a short loop (every $10\text{ s}$) scanning rows with `status IN ('LEASED', 'RUNNING') AND lease_expires_at < NOW()`, incrementing `attempt_no`, and either transitioning back to `SCHEDULED` (with backoff) or `DEAD_LETTER` if retries are exhausted.

### Execution Lifecycle State Machine

```mermaid
stateDiagram-v2
    [*] --> SCHEDULED: job created or next cron computed
    SCHEDULED --> LEASED: scheduler claims row (token++)
    LEASED --> QUEUED: timing wheel publishes to Kafka
    QUEUED --> RUNNING: worker starts execution and heartbeats
    RUNNING --> SUCCEEDED: worker commits with valid token
    RUNNING --> RETRY_WAIT: transient failure (attempts left)
    LEASED --> RETRY_WAIT: reaper detects expired scheduler lease
    RUNNING --> RETRY_WAIT: reaper detects expired worker lease
    RETRY_WAIT --> SCHEDULED: backoff timer elapsed
    RUNNING --> DEAD_LETTER: permanent error or max attempts exceeded
    SCHEDULED --> CANCELLED: user cancels job
    SUCCEEDED --> [*]
    DEAD_LETTER --> [*]
    CANCELLED --> [*]
```

## Scaling the Schedule Table: Time Buckets & Shard Keys

Putting all pending, running, and historical executions in a single unpartitioned table creates three severe problems: B-tree indexes grow far larger than RAM, `VACUUM` cannot keep up with constant status updates, and pollers contend on the same hot index leaf pages.

### Partitioning and Indexing Strategy

1. **Separate definition from execution:** Keep static `job_definitions` ($10\text{ GB}$) separate from high-churn `scheduled_executions` and append-only `execution_attempts`.
2. **Range-partition by time bucket:** Partition `scheduled_executions` by **time bucket** (for example, hourly or daily ranges on `scheduled_for`) using declarative partitioning.[^pg-partitioning] Pollers touch only the current and next time bucket, keeping hot indexes entirely inside RAM, and expired history partitions are dropped in $O(1)$ without row-by-row deletes.
3. **Add a logical shard key + partial index:** Assign every job a `shard_id = hash(job_id) % K` (for example, $K = 256$ logical shards distributed across physical database shards via [[Database Sharding]]). Create a **partial composite index** (see [[Database Indexing]]):

```sql
CREATE INDEX idx_due_executions
ON scheduled_executions (shard_id, scheduled_for)
WHERE status = 'SCHEDULED';
```

Because `WHERE status = 'SCHEDULED'` excludes completed, failed, and running rows, the index stays tiny and fast. Each scheduler node polls only its owned `shard_id` list, eliminating lock contention across the fleet.

### Data Model

```mermaid
erDiagram
    JOB_DEFINITIONS {
        uuid job_id PK
        varchar tenant_id
        varchar schedule_type
        varchar cron_expr
        varchar timezone
        varchar concurrency_policy
        varchar misfire_policy
        int max_retries
        int timeout_sec
        boolean is_paused
        jsonb payload
    }
    SCHEDULED_EXECUTIONS {
        uuid execution_id PK
        uuid job_id FK
        int shard_id
        timestamp scheduled_for
        varchar status
        int attempt_no
        bigint fencing_token
        varchar leased_by
        timestamp lease_expires_at
        varchar idempotency_key
    }
    EXECUTION_ATTEMPTS {
        uuid attempt_id PK
        uuid execution_id FK
        int attempt_no
        varchar worker_id
        varchar outcome
        int duration_ms
        text error_message
        timestamp started_at
        timestamp finished_at
    }
    DEAD_LETTER_JOBS {
        uuid dlq_id PK
        uuid execution_id FK
        uuid job_id FK
        text failure_reason
        jsonb payload
        timestamp failed_at
    }

    JOB_DEFINITIONS ||--o{ SCHEDULED_EXECUTIONS : generates
    SCHEDULED_EXECUTIONS ||--o{ EXECUTION_ATTEMPTS : records
    SCHEDULED_EXECUTIONS ||--o| DEAD_LETTER_JOBS : routes_to
```

## Worked Example: Scheduling & Worker-Crash Recovery Trace

**Inputs:**

- Recurring job `job_901`: nightly invoice generation (`0 0 * * *` UTC), `concurrency_policy = FORBID`, `lease_ttl` $T_{\text{lease}} = 60\text{ s}$, heartbeat interval $T_{\text{hb}} = 20\text{ s}$, reaper poll interval $T_{\text{reaper}} = 10\text{ s}$, retry backoff base $b = 4\text{ s}$ with Full Jitter.
- Logical shards $K = 256$; `job_901` hashes to `shard_id = 42`, owned by Scheduler Node 3.

**Step 1: Horizon claim and dispatch ($t = -15\text{ s}$ to $t = 0\text{ s}$).**

At `23:59:45 UTC`, Scheduler Node 3 polls shard `42` for the `00:00` time bucket, claims `exec_901_oct01` with `FOR UPDATE SKIP LOCKED`, sets `fencing_token = 1`, `lease_expires_at = 00:00:45`, and places it in its in-memory timing wheel. At `00:00:00.05 UTC` ($50\text{ ms}$ drift), the timing wheel fires and publishes to Kafka with idempotency key `job_901:2026-10-01T00:00Z`.

**Step 2: Worker A crashes mid-run ($t = 25\text{ s}$).**

Worker A starts execution at `00:00:00.2 UTC`, renews its heartbeat once at `00:00:20 UTC` (extending `lease_expires_at` to `00:01:20 UTC`), and then dies abruptly at `00:00:25 UTC` before finishing.

**Step 3: Worst-case recovery latency bound.**

The lease expires $T_{\text{lease}} = 60\text{ s}$ after the last heartbeat (`00:01:20 UTC`), the Reaper detects it within one poll cycle $T_{\text{reaper}} = 10\text{ s}$, and Full Jitter on the first retry ($k = 0$) adds at most $T_{\text{backoff,max}}$:

$$
T_{\text{backoff,max}} = b \cdot 2^{0} = 4\text{ s}
$$

$$
T_{\text{recover,max}} = T_{\text{lease}} + T_{\text{reaper}} + T_{\text{backoff,max}} = 60 + 10 + 4 = 74\text{ s}
$$

**Step 4: Fenced recovery and next-run scheduling.**

At `00:01:26 UTC`, the Reaper reclaims `exec_901_oct01`, increments `fencing_token = 2`, and reschedules it. Worker B picks up the retry, runs the invoice handler using idempotency key `job_901:2026-10-01T00:00Z` (preventing duplicate invoices if Worker A had partially succeeded), marks the execution `SUCCEEDED WHERE fencing_token = 2`, and schedules the next recurring row for `2026-10-02T00:00:00Z`.

Tuning $T_{\text{lease}}$ exposes a fundamental trade-off: shorter leases shrink crash recovery time $T_{\text{recover,max}}$, while longer leases reduce heartbeat database load and false positives during transient network blips (see [[Latency vs Throughput]] and [[Tail Latency]]).

## Limitations & Common Pitfalls

- **Top-of-the-hour thundering herd:** Thousands of tenants schedule cron jobs at `0 0 * * *` or `0 * * * *`. Offer a jittered cron syntax (for example, `H * * * *` hashing the `job_id` into a deterministic minute/second offset) for jobs that do not require exact wall-clock alignment.
- **Daylight Saving Time (DST) and timezone bugs:** Never store recurring schedules as a fixed UTC offset. Store the IANA timezone (e.g., `America/New_York`) alongside the cron expression and compute each next UTC `scheduled_for` timestamp via a timezone-aware calendar library, defining explicit behavior for skipped (spring-forward) and ambiguous (fall-back) local times.
- **Long-running jobs outliving worker leases:** Do not force a 2-hour ETL job into a synchronous Kafka consumer poll loop. Either renew leases from a dedicated heartbeat thread with fencing tokens, or have the worker kick off an asynchronous job and transition state via completion callback.
- **Poison-pill jobs starving workers:** Enforce strict per-execution timeouts and isolate noisy tenants across separate worker queues so one hanging webhook cannot consume all worker slots.

## Related Notes

- [[Delivery Semantics and Idempotency]] — at-least-once execution guarantees, deterministic idempotency keys, and DLQ handling.
- [[Kafka]] — decoupling scheduling dispatch from worker execution and smoothing top-of-the-hour bursts.
- [[Database Indexing]] — partial composite indexes for fast due-job polling.
- [[Database Sharding]] — distributing schedule partitions and polling load across database shards.
- [[System_Design - HLD/Consistent Hashing|Consistent Hashing]] — assigning logical schedule shards evenly across scheduler nodes.
- [[System_Design - HLD/Notification Service|Notification Service]] — a primary consumer of delayed and scheduled triggers (reminders, quiet-hour deferrals, retries).
- [[System_Design - HLD/Kafka Consumer Lag Debugging|Kafka Consumer Lag Debugging]] — diagnosing worker pool backlogs during bursty cron windows.
- [[Tail Latency]] — managing p99 trigger drift under aligned schedule spikes.

## References & Useful Links

[^pg-select]: [PostgreSQL Documentation: SELECT (The Locking Clause)](https://www.postgresql.org/docs/current/sql-select.html) — Official semantics of `FOR UPDATE` and `SKIP LOCKED` for non-blocking concurrent queue/job claims.
[^kleppmann-locks]: [Martin Kleppmann: How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html) — Explains why timeout-based leases fail under GC pauses and how monotonically increasing fencing tokens guarantee safety.
[^aws-backoff]: [Marc Brooker, AWS Architecture Blog: Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) — Details Full Jitter retry backoff to prevent synchronized retry storms.
[^pg-partitioning]: [PostgreSQL Documentation: Table Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html) — Explains declarative time-bucket partitioning to keep active schedule indexes resident in RAM and drop old partitions cleanly.
