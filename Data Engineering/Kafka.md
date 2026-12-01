---
tags:
  - system-design
  - data-engineering
  - distributed-systems
---

## Overview

Traditional message queues (like RabbitMQ or SQS in standard queue mode) delete a message once a consumer acknowledges it and track per-message delivery state on the broker. That works well for point-to-point task queues, but struggles when multiple independent systems need to read the same high-volume event stream at different speeds—or replay yesterday's events after deploying a bug fix.

**Apache Kafka** takes a fundamentally different approach: it is a **distributed, replicated, append-only commit log**[^kafka-design]. Producers append immutable records to the end of a log; brokers persist them to disk for a configured retention window rather than deleting them on read; and consumers track their own reading position using a single monotonically increasing integer called an **offset**. Because brokers do not track per-message read state per client ("smart consumer, dumb broker"), one Kafka cluster can sustain millions of messages per second while serving dozens of independent consumer groups simultaneously.

## Core Architecture: Topics, Partitions, and Segments

- **Broker:** A Kafka server that stores partition data on disk and serves producer writes and consumer fetches. A cluster consists of multiple brokers (modern Kafka uses **KRaft**, an internal Raft-based quorum, for cluster metadata instead of ZooKeeper).
- **Topic:** A named logical stream of events (for example, `orders.events` or `driver.gps.pings`).
- **Partition:** A topic is split into $P$ ordered, immutable **partitions** ($0, 1, \dots, P-1$) distributed across brokers. Partitions are the fundamental unit of **parallelism, ordering, and replication** in Kafka.
- **Offset:** Every record appended to a partition receives a sequential, partition-local integer ID (`0, 1, 2, ...`). Offsets are never reused.

```mermaid
flowchart LR
    P["Producers"] -->|"hash(key) mod 3"| T["Topic: orders.events"]
    subgraph Cluster["Kafka Cluster (Replication Factor = 3)"]
        B1["Broker 1: P0 (Leader) / P2 (Follower)"]
        B2["Broker 2: P1 (Leader) / P0 (Follower)"]
        B3["Broker 3: P2 (Leader) / P1 (Follower)"]
    end
    T --> B1
    T --> B2
    T --> B3
```

### Append-Only Segmented Commit Log

On disk, each partition is not one giant file—it is broken into fixed-size **segment files** (for example, `1 GB` each, named by their base offset):

- `00000000000000000000.log` — raw compressed record batches appended sequentially.
- `00000000000000000000.index` — sparse offset-to-byte-position index for fast binary search within the segment.
- `00000000000000000000.timeindex` — sparse timestamp-to-offset index for time-based seeks and retention cleanup.

Why is this so fast?

1. **Sequential disk I/O:** Appending to the end of a file avoids random disk seeks; modern OS kernels and SSDs/HDDs deliver sequential throughput close to memory bandwidth.[^kafka-design]
2. **$O(1)$ writes and reads:** Writing always appends at the tail; reading looks up the segment and offset position without scanning or mutating a B-Tree.
3. **OS PageCache instead of JVM heap:** Kafka deliberately avoids caching records in Java heap memory (preventing huge Garbage Collection pauses and double-buffering). Writes land in the Linux page cache and are served directly from RAM to active consumers; even if a broker JVM restarts, the OS page cache stays warm.[^kafka-design]

## Ordering Guarantees and Partitioning

Kafka guarantees **strict total ordering within a single partition only—never across partitions of a topic**.

- **Keyed messages:** When a producer attaches a key (such as `order_id` or `driver_id`), the default partitioner routes all records with the same key to the same partition via deterministic hashing (for example, `murmur2(key) mod P`). All state transitions for `order_9042` therefore land in order inside one partition.
- **Keyless messages:** Records without a key are batched and spread across partitions (using a sticky partitioner) to maximise batch compression and load balance, with no ordering guarantee.

> [!warning] Two common partitioning traps
> 1. **Changing partition count breaks key affinity:** Increasing a topic from 6 to 12 partitions changes `hash(key) mod P`, so new events for `order_9042` can land on a different partition than older unprocessed events—temporarily breaking per-key ordering.
> 2. **Hot partitions (key skew):** If one merchant or celebrity account generates 40% of all events and you partition by `merchant_id`, one partition (and its single assigned consumer) saturates while other partitions sit idle.

## Replication, Producer `acks`, and Durability

Each partition has a **Replication Factor ($RF$, typically 3)**: one **Leader** broker handles all producer writes and (by default) consumer reads, while $RF - 1$ **Follower** brokers continuously fetch records from the leader to replicate the log.

- **In-Sync Replicas (ISR):** The set of replicas (including the leader) that are actively caught up with the leader within `replica.lag.time.max.ms`. A slow or crashed follower is temporarily dropped from the ISR.
- **High Watermark (HW):** The highest offset replicated to *every* member of the current ISR. Consumers are only allowed to read committed records up to the High Watermark so they never observe uncommitted data that could disappear after a leader failover.[^kafka-design]

```mermaid
sequenceDiagram
    participant Prod as Producer (acks=all)
    participant Lead as Partition Leader (ISR)
    participant F1 as Follower 1 (ISR)
    participant F2 as Follower 2 (ISR)

    Prod->>Lead: ProduceBatch (seq=42)
    Lead->>Lead: Append to local log (offset 100)
    Lead->>F1: Replicate offset 100
    Lead->>F2: Replicate offset 100
    F1->>F1: Append offset 100
    F2->>F2: Append offset 100
    F1-->>Lead: Fetch Ack (offset 100)
    F2-->>Lead: Fetch Ack (offset 100)
    Note over Lead: All ISR caught up -> advance High Watermark to 101
    Lead-->>Prod: ProduceResponse OK (offset 100)
```

### Producer `acks` and `min.insync.replicas`

| Setting | When Producer Receives Success | Data Loss Risk | Latency / Throughput |
|---|---|---|---|
| `acks=0` | Immediately after writing to socket buffer | High (broker crash or packet drop loses data silently) | Lowest latency, highest throughput |
| `acks=1` | After Partition Leader writes to its local log | Medium (data lost if leader crashes before followers replicate) | Balanced |
| `acks=all` (`-1`) | After Leader **and all current ISR members** write the record | None as long as $\ge 1$ ISR replica survives (assuming unclean leader election is disabled) | Highest write latency |

**Why `acks=all` alone is not enough:** If both followers crash, the ISR shrinks to just the leader (`|ISR| = 1`), so `acks=all` silently degrades to `acks=1`. To enforce a hard durability floor, configure **`min.insync.replicas`** on the topic/broker:

- **Standard production durability recipe:** `replication.factor = 3`, `min.insync.replicas = 2`, `acks = all`, and `unclean.leader.election.enable = false`.
- **Behaviour under failure:** One broker can die and writes still succeed (2 replicas remain in ISR). If *two* brokers die simultaneously (`|ISR| = 1 < 2`), Kafka rejects new writes with `NotEnoughReplicasException`—explicitly choosing consistency/durability over write availability under [[CAP Theorem]].

### Idempotent Producer and Transactions

Even with `acks=all`, if the leader commits a batch and the network drops the `ProduceResponse`, the producer retries—creating a duplicate record in the log. Setting **`enable.idempotence=true`** (default in modern Kafka clients) fixes producer-side duplicates:

- Each producer receives a unique **Producer ID (PID)** and attaches a monotonically increasing **sequence number** per partition.
- If the broker receives a sequence number it has already persisted for `(PID, partition)`, it acknowledges the retry without writing a duplicate entry.
- For **Kafka-to-Kafka** stream processing (consume $\rightarrow$ transform $\rightarrow$ produce), **Kafka Transactions** extend this with atomic commits across output partitions and `__consumer_offsets`, delivering exactly-once semantics inside Kafka (consumers set `isolation.level=read_committed`). For external databases or APIs, you still need [[Delivery Semantics and Idempotency]].

## Consumer Groups, Partition Assignment, and Rebalancing

Consumers scale horizontally by forming a **Consumer Group** identified by a `group.id`:

- **Within one consumer group (competing consumers / queue semantics):** Kafka assigns each partition to **at most one consumer** in the group at a time. That preserves per-partition ordering while splitting throughput across up to $P$ consumers.
- **Across different consumer groups (pub/sub semantics):** Each group maintains its own independent offsets, so Billing, Search Indexing, and Analytics can all read the exact same `orders.events` topic independently.

```mermaid
flowchart LR
    subgraph Topic["Topic: orders.events (4 Partitions)"]
        P0["Partition 0"]
        P1["Partition 1"]
        P2["Partition 2"]
        P3["Partition 3"]
    end

    subgraph CG1["Consumer Group A: Fulfilment (2 instances)"]
        A1["Consumer A1"]
        A2["Consumer A2"]
    end

    subgraph CG2["Consumer Group B: Analytics (1 instance)"]
        B1["Consumer B1"]
    end

    P0 --> A1
    P1 --> A1
    P2 --> A2
    P3 --> A2

    P0 --> B1
    P1 --> B1
    P2 --> B1
    P3 --> B1
```

**Parallelism ceiling:** If a topic has $P = 4$ partitions and Consumer Group A scales to 6 instances, 2 instances sit completely idle because a partition cannot be split across two consumers in the same group.

### Rebalancing

Whenever a consumer joins, crashes, fails to send heartbeats within `session.timeout.ms`, or takes longer than `max.poll.interval.ms` to process a batch, Kafka triggers a **group rebalance** to redistribute partitions:

- **Eager rebalancing (legacy):** All consumers revoke *all* partitions, pause consumption ("stop-the-world"), and wait for fresh assignments. Frequent rebalances cause severe lag spikes.
- **Cooperative incremental rebalancing (modern default / `CooperativeStickyAssignor` and KIP-848 server-side protocol):** Only the partitions that actually need to move are revoked, while unaffected consumers keep processing uninterrupted.

## Consumer Offsets, Commit Order, and Lag

Consumers periodically checkpoint their progress to an internal compacted topic called **`__consumer_offsets`**. When you commit determines your processing semantic:

- **Commit before processing (or aggressive `enable.auto.commit=true`):** Risks **at-most-once** loss if the consumer crashes after committing the offset but before writing the result to its database.
- **Commit after processing (manual commit):** Guarantees **at-least-once** delivery; if the consumer crashes after updating its DB but before committing the offset, the next consumer reprocesses the batch—requiring an idempotent consumer (see [[Delivery Semantics and Idempotency]]).

**Consumer lag** for a partition $i$ measures how many records behind the tip of the log a consumer group is:

$$
\text{Lag}_i = \text{LogEndOffset}_i - \text{CommittedOffset}_i
$$

Total group lag across $P$ partitions is the sum over all partitions, though you should always alert on **per-partition lag** (a single stalled or hot partition can hide behind a low average). For deep operational troubleshooting, see [[System_Design - HLD/Kafka Consumer Lag Debugging|Kafka Consumer Lag Debugging]].

## Retention Policies and Zero-Copy Transfer

### Retention and Log Compaction

Because Kafka stores partitions in segments, retention cleanup is cheap—old segment files are simply unlinked in $O(1)$ without scanning individual records:

- **Time-based retention** (`retention.ms`, default 7 days): delete segments whose newest message is older than the threshold.
- **Size-based retention** (`retention.bytes`): delete oldest segments once a partition exceeds a size cap.
- **Log compaction** (`cleanup.policy=compact`): instead of expiring by age, a background cleaner retains at least the **latest value for every message key** (deleting superseded older versions, and removing keys marked with a `null` tombstone). Useful for changelog topics, user profile snapshots, and Kafka's own `__consumer_offsets`.

### Zero-Copy (`sendfile`)

In a conventional server sending a file over TCP, data is copied **4 times** across kernel/user space (disk $\rightarrow$ kernel page cache $\rightarrow$ user-space JVM buffer $\rightarrow$ kernel socket buffer $\rightarrow$ NIC) with 4 context switches.

Kafka instead invokes Java's `FileChannel.transferTo()`, which calls the Linux **`sendfile`** system call[^kafka-design]:

```mermaid
flowchart LR
    subgraph Traditional["Traditional Read + Write (4 Copies)"]
        TD["Disk"] --> TPK["OS PageCache"]
        TPK --> TU["JVM User Space"]
        TU --> TSK["Kernel Socket Buffer"]
        TSK --> TNIC["NIC"]
    end

    subgraph ZeroCopy["Kafka Zero-Copy via sendfile (2 Copies, 0 User-Space Copies)"]
        ZD["Disk"] --> ZPK["OS PageCache"]
        ZPK -->|"DMA direct to NIC"| ZNIC["NIC"]
    end
```

By bypassing user-space entirely (when TLS is offloaded or with kernel TLS), Kafka eliminates redundant CPU copies and memory pressure, allowing broker read throughput to saturate the network interface card.

## Worked Example: Throughput Sizing and Consumer Lag Recovery

Suppose an order-tracking pipeline ingests GPS and order-state events into a Kafka topic.

**Inputs:**
- Peak producer ingress rate: $R_{\text{in}} = 60{,}000\text{ events/s}$.
- Average event size (after batching/compression): $S = 500\text{ bytes}$.
- Single consumer instance sustained processing rate (including DB write): $R_c = 5{,}000\text{ events/s}$.
- Outage duration where consumers stall (for example, downstream DB failover): $T_{\text{down}} = 120\text{ s}$.
- After recovery, you scale the consumer group to $M = 16$ instances (assume $P = 16$ partitions and uniform key distribution).

**Step 1: Peak write bandwidth (before replication) and cluster bandwidth with $RF = 3$.**

$$
B_{\text{ingress}} = 60{,}000 \times 500\text{ bytes/s} = 30{,}000{,}000\text{ bytes/s} \approx 28.6\text{ MiB/s}
$$

With $RF = 3$, leaders write once and 2 followers replicate, so total cluster disk/network write traffic across brokers is:

$$
B_{\text{total}} = 3 \times 28.6\text{ MiB/s} \approx 85.8\text{ MiB/s}
$$

**Step 2: Minimum partitions needed to keep up with peak ingress.**

$$
P_{\min} = \left\lceil \frac{R_{\text{in}}}{R_c} \right\rceil = \left\lceil \frac{60{,}000}{5{,}000} \right\rceil = 12\text{ partitions}
$$

Choosing $P = 16$ (or $24$ for future headroom) allows scaling to $M = 16$ active consumers for catch-up headroom.

**Step 3: Lag accumulated during the 120-second outage.**

$$
\text{Lag}_{\text{peak}} = R_{\text{in}} \times T_{\text{down}} = 60{,}000 \times 120 = 7{,}200{,}000\text{ events}
$$

**Step 4: Total consumption capacity and net drain rate with $M = 16$ instances.**

$$
R_{\text{out}} = M \times R_c = 16 \times 5{,}000 = 80{,}000\text{ events/s}
$$

$$
R_{\text{drain}} = R_{\text{out}} - R_{\text{in}} = 80{,}000 - 60{,}000 = 20{,}000\text{ events/s}
$$

**Step 5: Time to drain the backlog after consumers recover.**

$$
T_{\text{drain}} = \frac{\text{Lag}_{\text{peak}}}{R_{\text{drain}}} = \frac{7{,}200{,}000}{20{,}000} = 360\text{ s} = 6\text{ minutes}
$$

**Interpretation:** Provisioning only the exact minimum ($P = 12$ partitions) leaves zero catch-up headroom ($R_{\text{out}} - R_{\text{in}} = 0$), meaning a 2-minute outage would leave the group permanently 7.2 million events behind at peak traffic. Provisioning $P = 16$ partitions provides 33% headroom and drains the 2-minute outage in 6 minutes—provided the key distribution is even across partitions.

## Limitations & Common Pitfalls

- **Poison pill blocking a partition:** Because a partition is strictly ordered, a single malformed message that throws an unhandled exception in an infinite retry loop freezes the entire partition's offset. Route unrecoverable records to a DLQ (see [[Delivery Semantics and Idempotency]]).
- **Over-partitioning:** Creating thousands of partitions per broker increases file handles, leader election time during broker restarts, memory usage, and end-to-end rebalance overhead. Size partitions from measured consumer throughput plus realistic growth headroom.
- **Rebalance storms from slow processing:** If a consumer batch takes longer than `max.poll.interval.ms` (default 5 minutes), the broker evicts the consumer, triggers a rebalance, and hands the exact same slow batch to another consumer—creating a continuous crash/rebalance loop. Reduce `max.poll.records` or offload heavy work carefully.
- **Using Kafka as a random-access query database:** Kafka excels at sequential log streaming and replay, not arbitrary point lookups or relational joins; pair it with an operational DB (see [[Database Indexing]]) or [[Time-Series Database]] for serving queries.
- **Auto-commit with async worker threads:** Handing polled messages to an internal thread pool while `enable.auto.commit=true` commits offsets before worker threads finish—silently dropping messages on crash.

## Revision Exercise

> [!example] Exercise: Diagnosing Throughput and Ordering Issues
> A team creates a topic `payments` with **6 partitions**, `replication.factor = 3`, `min.insync.replicas = 2`, and `acks = all`.
>
> 1. Traffic doubles, so they scale their consumer group from 6 instances to **12 instances**, yet throughput does not budge. Why?
> 2. They decide to bump `payments` from 6 to 12 partitions live during peak traffic. What happens to ordering for an in-flight payment ID that receives `PAYMENT_AUTHORIZED` right before the change and `PAYMENT_CAPTURED` right after?
> 3. During a rack outage, 2 of the 3 brokers hosting Partition 0 go offline. What happens to new producer writes to Partition 0?

> [!example]- Solution
> 1. **Idle consumers:** Each partition can be assigned to at most **one** consumer in a consumer group. With 6 partitions and 12 consumers, 6 consumers process one partition each and the other 6 sit completely idle.
> 2. **Temporary per-key reordering:** Increasing partition count changes `hash(payment_id) mod P`. `PAYMENT_CAPTURED` can land on a newly added (empty) partition and be consumed *before* `PAYMENT_AUTHORIZED` finishes draining from its original partition.
> 3. **Writes rejected for Partition 0:** Only 1 replica remains in the ISR, which is below `min.insync.replicas = 2`. Producers using `acks = all` receive `NotEnoughReplicasException` until at least one follower rejoins the ISR, trading write availability for durability.

## Related Notes

- [[Delivery Semantics and Idempotency]] — Idempotent consumers, transactional outbox, backoff, and DLQs on top of Kafka.
- [[Saga Pattern]] — Event backbone for choreographed and orchestrated distributed workflows.
- [[System_Design - HLD/Kafka Consumer Lag Debugging|Kafka Consumer Lag Debugging]] — Deep-dive runbook for diagnosing and fixing consumer lag spikes.
- [[System_Design - HLD/Order State Orchestration and Live Tracking|Order State Orchestration and Live Tracking]] — Using Kafka to ingest high-frequency GPS updates alongside order state events.
- [[System_Design - HLD/Notification Service|Notification Service]] — Decoupling event producers from multi-channel notification workers via Kafka.
- [[Batch vs Streaming Data]] — Where Kafka fits in streaming vs batch data pipelines.
- [[CAP Theorem]] — Understanding `min.insync.replicas` and unclean leader election as explicit CP vs AP choices.

## References & Useful Links

[^kafka-design]: [Apache Kafka Documentation: Design](https://kafka.apache.org/documentation/#design) — Official architectural specification covering segmented append-only persistence, OS PageCache, zero-copy `sendfile`, replication/ISR/High Watermark, consumer groups, and delivery semantics.
