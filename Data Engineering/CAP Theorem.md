---
tags:
  - system-design
  - distributed-systems
  - databases
---

The **CAP Theorem** ([Gilbert & Lynch, 2002](https://paperswelove.org/file/pwl-nyc/the-distributed-consensus-collection/Gilbert2002.pdf)) states that a distributed data store can guarantee at most **two of three** properties simultaneously when a network partition splits the cluster.

## The Three Properties

- **Consistency (C)**
	- Every read receives the most recent write or returns an error.
	- All nodes see the exact same data at the same time (linearizability).
- **Availability (A)**
	- Every request to a non-failing node receives a non-error response.
	- No guarantee that the response contains the latest version of the data.
- **Partition Tolerance (P)**
	- The system keeps operating despite arbitrary message drops or delays between nodes.
	- Real networks are never 100% reliable, so **P is mandatory** — the real tradeoff during a partition is **CP vs. AP**.

![[Excalidraw/CAP Theorem - Partition Tradeoffs.excalidraw|700]]

## CP vs. AP During a Partition

- **CP — Consistency + Partition Tolerance**
	- Rejects or times out requests on the partitioned side rather than serving stale data.
	- Best when business rules require atomic, up-to-date reads and writes (banking, payments, inventory holds, leader election).
	- Examples: ZooKeeper, etcd, HBase, relational DBs with synchronous replication.
- **AP — Availability + Partition Tolerance**
	- Returns the most readily available version from any reachable node, even if temporarily stale.
	- Propagates and reconciles missed writes once the partition heals (eventual consistency).
	- Best when uptime matters more than instant freshness (social feeds, shopping carts, caches).
	- Examples: Apache Cassandra, Amazon DynamoDB (eventual reads), CouchDB.

## Nuances & Beyond CAP

- **The tradeoff only triggers during a partition**
	- Under normal network conditions, you can have both **C** and **A** — see [Eric Brewer — CAP Twelve Years Later (InfoQ, 2012)](https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed/).
	- Consistency and availability can vary per operation or subsystem rather than across the entire database.
- **Real databases are rarely purely CP or AP**
	- Many systems let you tune consistency per query (e.g., $W + R > N$ quorums) — see [Martin Kleppmann — Please stop calling databases CP or AP (2015)](https://martin.kleppmann.com/2015/05/11/please-stop-calling-databases-cp-or-ap.html).
- **PACELC Theorem (what happens when there is no partition)**
	- Extends CAP to healthy clusters ([Daniel Abadi — PACELC paper, 2012](https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf)):
	- If **P**artition → trade **A**vailability vs. **C**onsistency.
	- **E**lse (normal operation) → trade **L**atency vs. **C**onsistency (synchronous replication adds round-trip latency).

## Related Notes

- [[System_Design - HLD/Key-Value Store|Key-Value Store]] — Applies CAP tradeoffs ($N/W/R$ quorums, CP vs. AP behavior during partitions, sloppy quorums, and vector clocks) in a distributed key-value architecture.
- [[System_Design - HLD/Consistent Hashing|Consistent Hashing]] — Ring partitioning and virtual nodes paired with replication in Dynamo-style stores.
- [[Data Engineering/Two-Phase Commit|Two-Phase Commit]] — Synchronous atomic commitment that sacrifices availability during partitions.
- [[Data Engineering/Saga Pattern|Saga Pattern]] — Eventual-consistency workflow favoring availability over distributed locks.

## References & Useful Links

- [Gilbert & Lynch (2002) — Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services](https://paperswelove.org/file/pwl-nyc/the-distributed-consensus-collection/Gilbert2002.pdf) — Formal proof of the CAP Theorem.
- [Eric Brewer — CAP Twelve Years Later: How the "Rules" Have Changed (InfoQ, 2012)](https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed/) — Clarifies why partitions are anomalies, not a permanent "pick 2 of 3" state.
- [Martin Kleppmann — Please stop calling databases CP or AP (2015)](https://martin.kleppmann.com/2015/05/11/please-stop-calling-databases-cp-or-ap.html) — Practical critique of binary CP/AP labels and tunable quorum behavior.
- [Daniel Abadi — Consistency Tradeoffs in Modern Distributed Database System Design: PACELC (2012)](https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf) — Extends CAP with the latency vs. consistency tradeoff during normal operation.
