---
tags:
  - system-design
  - hld
  - data-engineering
  - distributed-systems
  - databases
---

A distributed key-value store (also called a non-relational or NoSQL key-value database) stores data as unique `key → value` pairs and scales horizontally across many commodity machines while surviving server and network failures.

Back to [[Action-Plan Kanban#HLD|HLD]].

## Overview & Requirements

Think of a key-value store as a **giant persistent dictionary** spread across a cluster of servers. Each key uniquely identifies a value (plain text, JSON, binary blob) and supports two core operations:

- `put(key, value)` — insert or overwrite the value for `key`.
- `get(key)` — retrieve the value associated with `key`.

**Design scope:**

- **Small pairs:** Each key-value pair is small (under 10 KB).
- **Big data:** Total dataset can grow to terabytes or petabytes across many nodes.
- **High availability (HA):** System responds quickly even during node or network failures.
- **Automatic scaling:** Adding or removing servers automatically rebalances data with minimal disruption.
- **Tunable consistency:** Callers can trade strict freshness for lower latency depending on the use case.
- **Low latency:** Reads and writes complete in milliseconds.

## Single-Server Key-Value Store

The simplest key-value store lives on a single machine and keeps everything in an in-memory hash table:

- **Why it is fast:** Hash-table lookups and writes run in $O(1)$ average time with zero network hops.
- **Why it hits a wall:** RAM is expensive and capped per machine.

Two optimizations push a single server slightly further:

1. **Data compression:** Compress values before storing them so more keys fit in RAM.
2. **Hot/cold tiering:** Keep frequently accessed ("hot") keys in memory and spill cold keys to disk.

Even with both optimizations, a single server eventually runs out of disk/memory capacity and remains a **single point of failure (SPOF)**. Supporting big data and high availability requires a **distributed** key-value store.

## Distributed Key-Value Store & CAP Theorem

Once data is spread across multiple servers over a network, packets can be delayed or dropped — so **Partition Tolerance (P) is mandatory**, and the cluster must trade **Consistency (C)** against **Availability (A)** during a split (configured below via tunable quorums).

> [!note]- CAP Theorem (click to expand full note)
> ![[CAP Theorem]]

## System Components at a Glance

Every core requirement maps to one standard distributed-systems building block:

| Problem | Technique Used | Vault Deep Dive |
|---|---|---|
| Distribute keys evenly & scale smoothly | Consistent hashing + virtual nodes | [[System_Design - HLD/Consistent Hashing\|Consistent Hashing]] |
| Ensure high availability | Replicate across $N$ distinct nodes | Data Replication (below) |
| Balance consistency vs. latency | Quorum consensus ($W + R > N$) | Consistency & Quorum (below) |
| Resolve conflicting concurrent writes | Versioning + vector clocks | Vector Clocks (below) |
| Detect crashed nodes without flooding | Gossip protocol | Failure Detection (below) |
| Survive brief node downtime | Sloppy quorum + hinted handoff | Temporary Failures (below) |
| Sync permanently divergent replicas | Anti-entropy with Merkle trees | Permanent Failures (below) |
| Survive whole-region outages | Cross-datacenter replication | DC Outage (below) |
| Achieve fast writes & fast reads on each node | Commit log + Memtable + SSTables + Bloom filter | Write & Read Path (below) |

## Data Partition

Large datasets must be split across many servers (**data partitioning**). Using [[System_Design - HLD/Consistent Hashing|Consistent Hashing]]:

1. Hash both servers and keys onto the same circular ring ($0$ to $2^{32} - 1$).
2. To find which server owns a key, hash the key and walk **clockwise** to the first server.
3. Assign each physical server multiple **virtual nodes (vnodes)** around the ring (for example, 100–200 tokens per machine).

**Why consistent hashing + vnodes fit here:**

- **Automatic scaling:** Adding or removing a server only moves roughly $1/N$ of keys instead of reshuffling the whole cluster (see [[Database Sharding]]).
- **Heterogeneity:** A server with $2\times$ capacity simply receives $2\times$ as many virtual nodes.

## Data Replication

Storing each key on only one node means losing that node loses data. To achieve high availability and durability, replicate every key onto **$N$ servers** (typically $N = 3$):[^dynamo]

- After hashing a key onto the ring, walk clockwise and pick the first $N$ **distinct physical servers**.
- **Important vnode rule:** Because one physical machine owns many virtual nodes, skip extra vnodes belonging to a server you already selected.
- **Rack / datacenter awareness:** For higher reliability, choose replicas across different racks or datacenters so a single power or switch failure cannot wipe out all $N$ copies.

## Consistency & Quorum Consensus

When data is replicated on $N$ nodes, a **coordinator** node (any node receiving the client's request) mediates reads and writes using **quorum consensus**:

- **$N$** = total number of replicas per key.
- **$W$** = write quorum — how many replicas must acknowledge a `put` before the coordinator reports success to the client.
- **$R$** = read quorum — how many replicas the coordinator must query on a `get` before returning the result.

### The Strong Consistency Formula

If the write set and read set are guaranteed to overlap on at least one node, at least one replica returned on every read holds the latest write:

$$
W + R > N
$$

Notice that $W$ and $R$ control *latency* as well as consistency: the coordinator only waits for the fastest $W$ (or $R$) nodes and replicates to the rest asynchronously.

| Configuration ($N = 3$) | Effect                                        | Tradeoff                                                       |
| ----------------------- | --------------------------------------------- | -------------------------------------------------------------- |
| $W = 1, R = 1$          | Ultra-fast reads and writes                   | Eventual consistency ($1 + 1 \le 3$); reads may see stale data |
| $W = 3, R = 1$          | **Fast reads** ($R = 1$), strong consistency  | Slow writes (all $3$ replicas must ACK)                        |
| $W = 1, R = 3$          | **Fast writes** ($W = 1$), strong consistency | Slow reads (must query and reconcile all $3$ replicas)         |
| $W = 2, R = 2$          | **Balanced strong consistency** ($2 + 2 > 3$) | Tolerates 1 down node for both reads and writes                |

![[Excalidraw/Key-Value Store - Quorum Configurations.excalidraw|700]]

### Consistency Models

- **Strong consistency:** Any read returns the value of the most recent completed write; clients never see out-of-date data. Achieved via $W + R > N$ (or synchronous leader consensus), at the cost of higher latency or unavailability during partitions.
- **Weak consistency:** Subsequent reads may or may not see the latest write immediately.
- **Eventual consistency:** A specific form of weak consistency — if no new writes occur for a key, all replicas *eventually* converge to the same value (used by AP systems such as Dynamo-style stores).[^dynamo]

## Inconsistency Resolution: Versioning & Vector Clocks

In an AP system ($W + R \le N$, or during network partitions), two clients can concurrently update the same key on different replicas, creating **conflicting versions**. We detect and resolve these using **versioning** and **vector clocks**:

- A **vector clock** is a list of `[server, counter]` pairs attached to every version of a value.
- Whenever server $S_i$ handles a write for key $k$, it either increments its own counter if $S_i$ is already in the clock, or adds `[S_i, 1]`.

### Worked Example: Detecting Ancestor vs. Conflict

1. Client writes `x = "milk"` via `Sx` → version $D_1([S_x, 1])$.
2. Same client updates `x = "milk, eggs"` via `Sx` → version $D_2([S_x, 2])$. Since every counter in $D_1$ is $\le$ $D_2$, **$D_1$ is an ancestor of $D_2$** (no conflict; $D_2$ safely overwrites $D_1$).
3. Now two clients concurrently read $D_2$ and write via different servers:
   - Client 1 writes via `Sy` → $D_3([S_x, 2], [S_y, 1])$.
   - Client 2 writes via `Sz` → $D_4([S_x, 2], [S_z, 1])$.
4. Neither $D_3$ nor $D_4$ has all counters $\ge$ the other (`[Sy, 1]` is missing in $D_4$, and `[Sz, 1]` is missing in $D_3$). Therefore **$D_3$ and $D_4$ are true concurrent conflicts**.
5. On the next read, the system returns *both* sibling versions to the client, which merges them (for example, unioning shopping-cart items) and writes back a reconciled version.

**Drawbacks of vector clocks:**
- Client applications must implement merge/conflict-resolution logic.
- Clocks can grow indefinitely if many servers touch a key; production stores cap the vector length and prune the oldest `[server, counter]` entries.

## Handling Failures

### Failure Detection (Gossip Protocol)

Sending all-to-all heartbeats across hundreds of nodes creates $O(N^2)$ network chatter. Instead, nodes use a **gossip protocol**:[^dynamo]

1. Every node maintains a local **membership table** mapping `{node_id, heartbeat_counter, last_updated_time}`.
2. Each node periodically increments its own heartbeat counter and sends its table to a few randomly chosen peer nodes.
3. Peers merge tables by keeping the highest heartbeat counter seen for each node.
4. If a node's heartbeat counter has not increased for a configured threshold (e.g., 30 seconds), peers mark it **offline**. Requiring multiple peers to confirm prevents false alarms from brief network hiccups.

### Handling Temporary Failures (Sloppy Quorum & Hinted Handoff)

Strict quorums can block writes when nodes are temporarily down. To preserve availability:

- **Sloppy quorum:** Instead of failing when a primary replica (`S2`) is unreachable, the coordinator writes to the next healthy server further down the hash ring (`S4`).
- **Hinted handoff:** `S4` stores the write with a **hint** in its metadata noting the intended owner (`S2`). Once `S2` recovers, `S4` pushes the missed writes back to `S2`.

### Handling Permanent Failures (Anti-Entropy with Merkle Trees)

If a replica dies permanently and a replacement server joins empty, or a node missed hinted handoffs while offline too long, **anti-entropy** brings replicas back into sync using **Merkle trees** (hash trees):

1. Each node builds a binary hash tree over its key ranges — leaf nodes store hashes of individual key values, and parent nodes store hashes of their children combined.
2. Two replicas compare their **root hashes**. If the roots match, every key in that range is identical — done in one comparison!
3. If the roots differ, they recursively compare left and right child hashes to pinpoint and transfer **only the divergent key ranges**, avoiding scanning gigabytes of identical data.

### Handling Data Center Outage

Power loss, fiber cuts, or natural disasters can take an entire datacenter offline. Replicate each key across **multiple geographically separated datacenters** (often asynchronously for local write latency, or via cross-DC quorums when strict durability is required).

## System Architecture, Write Path & Read Path

A production key-value store uses a **decentralized peer-to-peer architecture** where any node can act as the **coordinator** for a client request — eliminating any single point of failure:

![[Excalidraw/Key-Value Store - Architecture and Replication.excalidraw|700]]

Inside each individual storage node, writes and reads follow an **LSM-tree (Log-Structured Merge-tree)** storage engine optimized for fast sequential disk I/O:[^cassandra]

![[Excalidraw/Key-Value Store - Write and Read Path.excalidraw|700]]

### Write Path

1. Client sends `put(key, value)` to a replica node.
2. **Append to Commit Log (Disk):** The mutation is appended sequentially to an on-disk write-ahead **commit log** for crash recovery. Because disk appends are sequential (no random disk seeks), this is very fast.[^cassandra]
3. **Write to Memtable (RAM):** Simultaneously, the key-value pair is inserted into an in-memory sorted cache called a **Memtable** (often a balanced tree or skip list), and the node acknowledges the write.
4. **Flush to SSTable (Disk):** Once the Memtable reaches a size threshold (e.g., 64 MB), it is frozen and flushed sequentially to disk as an immutable **Sorted String Table (SSTable)**, while a fresh active Memtable accepts new writes.
5. **Background Compaction:** Periodically, background jobs merge multiple SSTables into fewer sorted files, discarding overwritten versions and deletion markers (**tombstones**).

### Read Path

1. Client sends `get(key)` to a replica node.
2. **Check Memtable (RAM):** Look up `key` in the active Memtable first. If found, return immediately without touching disk.
3. **Consult Bloom Filters:** If `key` is not in the Memtable, check each SSTable's in-memory **Bloom filter** — a space-efficient probabilistic structure that guarantees either *"definitely not in this SSTable"* (skipping disk I/O completely) or *"might be in this SSTable"*.
4. **Read Candidate SSTables (Disk):** Fetch `key` from any SSTables not ruled out by the Bloom filter (checking newest SSTables first).
5. **Merge & Return:** If multiple versions are returned across SSTables (or across replicas at the coordinator), pick the latest version by timestamp / vector clock and return it.

## Revision Exercise

A cluster uses replication factor $N = 3$ with $W = 2$ and $R = 2$.
1. Is strong consistency guaranteed, and how many dead replicas can a write still tolerate?
2. If you switch to $W = 1, R = 2$ for faster writes, what can happen on a subsequent read?

> [!example]- Check your answer
> 1. Yes: $W + R = 2 + 2 = 4 > 3$, so every read quorum overlaps with the latest write quorum on at least 1 replica. A write needs $W = 2$ ACKs, so it tolerates $3 - 2 = 1$ dead replica.
> 2. Now $W + R = 1 + 2 = 3 \not> 3$, so the write set and read set may not overlap. A read can hit the two replicas that have not received the new write yet and return stale data (**eventual consistency**).

## Related Notes

- [[System_Design - HLD/Consistent Hashing|Consistent Hashing]] — Ring partitioning, virtual nodes, and rebalancing.
- [[Data Engineering/CAP Theorem|CAP Theorem]] — Consistency, availability, and partition-tolerance tradeoffs.
- [[Database Sharding]] — Horizontal partitioning strategies and hot-shard mitigation.
- [[Database Indexing]] — Comparing B+ Trees with LSM/SSTable storage tradeoffs.
- [[Time-Series Database]] — Another LSM/TSM write-optimized storage engine.
- [[Delivery Semantics and Idempotency]] — Idempotent retries and failure recovery patterns.

## References & Useful Links

[^dynamo]: [Giuseppe DeCandia et al. — Dynamo: Amazon’s Highly Available Key-value Store (SOSP 2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) — Original architecture for consistent hashing with vnodes, $N/W/R$ quorums, vector clocks, gossip failure detection, sloppy quorums, hinted handoff, and Merkle-tree anti-entropy.
[^cassandra]: [Apache Cassandra Documentation — Storage Engine](https://cassandra.apache.org/doc/latest/cassandra/architecture/storage-engine.html) — Official documentation of the CommitLog, Memtable, SSTable flush, Bloom filter read optimization, and compaction pipeline.
