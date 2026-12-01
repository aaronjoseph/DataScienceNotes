---
tags:
  - system-design
  - backend
  - distributed-systems
  - databases
---

## Overview

Imagine transferring USD 500 from Account A on Shard 1 to Account B on Shard 2. Both databases must either **both commit** the transfer or **both abort** it—deducting USD 500 on Shard 1 while failing to credit Shard 2 destroys money. In a single database, local ACID transactions solve this automatically. Across multiple independent nodes, network failures and crashes mean one node can succeed while another dies.

**Two-Phase Commit (2PC)**, formalised by Jim Gray in 1978[^gray-1978], is an atomic commitment protocol that coordinates multiple distributed **participants** (databases or resource managers) through a single **coordinator** (transaction manager) so that either all participants commit a transaction or all of them abort it.

The intuition is a wedding ceremony:

1. **Phase 1 (Prepare / Voting):** The officiant (coordinator) asks every participant, *"Can you promise to commit this transaction?"* Each participant executes the work, acquires locks, flushes everything needed to survive a crash to its **Write-Ahead Log (WAL)**, and replies `YES` (a binding promise) or `NO`.
2. **Phase 2 (Commit / Abort):** Only if *every* participant voted `YES` does the coordinator durably record `COMMIT` in its own WAL and tell everyone to commit. If *any* participant voted `NO` or timed out, the coordinator records `ABORT` and tells everyone to roll back.

The core catch is that once a participant votes `YES`, it **gives up its right to decide unilaterally**. If the coordinator crashes before delivering Phase 2, that participant is stuck waiting—holding locks—until the coordinator recovers.

## Protocol Architecture and Mechanics

2PC involves two roles:

- **Coordinator (Transaction Manager):** Assigns a globally unique transaction ID (`xid`), drives Phase 1 and Phase 2, writes the authoritative commit/abort decision to its own WAL, and retries Phase 2 delivery until all participants acknowledge.
- **Participants (Resource Managers):** Individual database nodes (for example, shards in [[Database Sharding]] or separate relational databases) that execute local reads/writes, hold row locks, and persist prepared state.

### Role of the Write-Ahead Log (WAL)

Network messages alone cannot guarantee atomicity because any node can lose power mid-protocol. 2PC relies on **forced disk writes (`fsync`)** to a Write-Ahead Log at three critical moments:

1. **Participant `PREPARED` log record (end of Phase 1):** Before sending `VOTE_YES`, a participant writes all undo/redo records and a `PREPARED` entry for `xid` to durable storage. From this point on, the participant guarantees it can still commit `xid` even if it crashes and restarts, and it must keep holding all locks for `xid`.
2. **Coordinator `COMMIT` or `ABORT` log record (start of Phase 2):** Once all `VOTE_YES` replies arrive, the coordinator flushes a `COMMIT` record to its WAL. **This single disk write is the commit point of the entire distributed transaction.** Once it lands on disk, the transaction is logically committed even if the coordinator crashes one millisecond later.
3. **Participant `COMMITTED` / `ABORTED` log record (end of Phase 2):** After receiving the coordinator's decision, each participant writes the outcome to its WAL, applies or rolls back changes, releases locks, and sends `ACK` back to the coordinator so the coordinator can forget `xid`.

### Participant State Machine

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: Execute local operations
    ACTIVE --> PREPARED: Flush WAL + send VOTE_YES (in-doubt window)
    ACTIVE --> ABORTED: Local error or timeout -> send VOTE_NO
    PREPARED --> COMMITTED: Receive GLOBAL_COMMIT -> flush WAL + release locks
    PREPARED --> ABORTED: Receive GLOBAL_ABORT -> rollback + release locks
    COMMITTED --> [*]
    ABORTED --> [*]
```

The `PREPARED` state is called the **in-doubt (uncertain) state**: the participant knows it promised to be ready, but it does not know whether the other participants voted `YES` or `NO`, nor what the coordinator decided.

## Protocol Execution Paths

### 1. Happy Path (All Participants Vote YES)

```mermaid
sequenceDiagram
    participant App as Application
    participant Coord as Coordinator (WAL)
    participant P1 as Participant 1 (WAL)
    participant P2 as Participant 2 (WAL)

    App->>Coord: Begin distributed tx (xid)
    Coord->>P1: Execute debit 500 USD
    Coord->>P2: Execute credit 500 USD
    Note over Coord,P2: Phase 1 - Prepare (Voting)
    Coord->>P1: PREPARE (xid)
    Coord->>P2: PREPARE (xid)
    P1->>P1: Hold locks + fsync PREPARED
    P2->>P2: Hold locks + fsync PREPARED
    P1-->>Coord: VOTE_YES
    P2-->>Coord: VOTE_YES
    Note over Coord: Commit point: fsync GLOBAL_COMMIT
    Note over Coord,P2: Phase 2 - Commit
    Coord->>P1: GLOBAL_COMMIT (xid)
    Coord->>P2: GLOBAL_COMMIT (xid)
    P1->>P1: fsync COMMIT + release locks
    P2->>P2: fsync COMMIT + release locks
    P1-->>Coord: ACK
    P2-->>Coord: ACK
    Coord-->>App: Transaction committed
```

### 2. Abort Path (Any Participant Votes NO or Times Out)

Suppose Participant 2 encounters a constraint violation, deadlock, or disk failure during Phase 1 (or fails to reply before the coordinator's prepare timeout).

```mermaid
sequenceDiagram
    participant App as Application
    participant Coord as Coordinator (WAL)
    participant P1 as Participant 1 (WAL)
    participant P2 as Participant 2 (WAL)

    Note over Coord,P2: Phase 1 - Prepare (Voting)
    Coord->>P1: PREPARE (xid)
    Coord->>P2: PREPARE (xid)
    P1->>P1: Hold locks + fsync PREPARED
    P2->>P2: Constraint check fails -> rollback locally
    P1-->>Coord: VOTE_YES
    P2-->>Coord: VOTE_NO
    Note over Coord: fsync GLOBAL_ABORT
    Note over Coord,P2: Phase 2 - Abort
    Coord->>P1: GLOBAL_ABORT (xid)
    Coord->>P2: GLOBAL_ABORT (xid)
    P1->>P1: Rollback + release locks
    P1-->>Coord: ACK
    P2-->>Coord: ACK
    Coord-->>App: Transaction aborted
```

### 3. The Coordinator Crash Blocking Problem

This is the fundamental weakness of 2PC. Suppose both participants flush `PREPARED` and send `VOTE_YES`, and then the coordinator crashes (or becomes partitioned from the network) right before sending Phase 2 messages.

```mermaid
sequenceDiagram
    participant Coord as Coordinator (WAL)
    participant P1 as Participant 1 (WAL)
    participant P2 as Participant 2 (WAL)

    Coord->>P1: PREPARE (xid)
    Coord->>P2: PREPARE (xid)
    P1->>P1: Hold locks + fsync PREPARED
    P2->>P2: Hold locks + fsync PREPARED
    P1-->>Coord: VOTE_YES
    P2-->>Coord: VOTE_YES
    Note over Coord: CRASH before sending Phase 2!
    Note over P1,P2: Both P1 and P2 are IN-DOUBT
    Note over P1: Cannot commit (P2 might have voted NO)
    Note over P2: Cannot abort (Coord may have already committed!)
    Note over P1,P2: Row locks held indefinitely until Coord recovers
```

Why can't Participant 1 and Participant 2 just talk to each other and agree to abort? Consider the case where the coordinator *did* write `GLOBAL_COMMIT` to its WAL and managed to deliver it to Participant 2, and then crashed before reaching Participant 1—or where Participant 2 crashed right after committing. Participant 1 cannot distinguish "coordinator crashed before committing" from "coordinator committed and crashed before telling me." Making the wrong guess violates atomicity. Therefore, **2PC is a blocking protocol**.

## Crash Recovery Rules

Every failure scenario in 2PC resolves cleanly once crashed nodes recover with their WALs intact:

| Failure Scenario | Recovery Behaviour |
|---|---|
| Participant crashes *before* writing `PREPARED` | On restart, participant finds no `PREPARED` record and rolls back locally. Coordinator times out waiting for its vote and aborts everyone (**presumed abort**). |
| Participant crashes *after* writing `PREPARED` | On restart, participant replays its WAL, restores locks for the in-doubt transaction, and queries the coordinator for the decision (`COMMIT` or `ABORT`). |
| Coordinator crashes *before* writing `GLOBAL_COMMIT` | On restart, coordinator sees no commit record in its WAL, writes `GLOBAL_ABORT`, and instructs all participants to abort. |
| Coordinator crashes *after* writing `GLOBAL_COMMIT` | On restart, coordinator replays its WAL, sees `GLOBAL_COMMIT` without all `ACK`s, and keeps resending `GLOBAL_COMMIT` until every participant acknowledges. |
| Coordinator disk is permanently destroyed | Participants remain stuck in `PREPARED` forever until an operator manually forces a **heuristic decision** (`COMMIT PREPARED` or `ROLLBACK PREPARED`), risking split-brain inconsistency. |

### Concrete Example: PostgreSQL Prepared Transactions

PostgreSQL exposes the participant side of 2PC through `PREPARE TRANSACTION`, `COMMIT PREPARED`, and `ROLLBACK PREPARED`[^pg-prepare]. Sketch, not executed here:

```sql
-- On Shard 1 (Participant 1):
BEGIN;
UPDATE accounts SET balance = balance - 500 WHERE account_id = 101;
PREPARE TRANSACTION 'tx_transfer_9001';

-- On Shard 2 (Participant 2):
BEGIN;
UPDATE accounts SET balance = balance + 500 WHERE account_id = 202;
PREPARE TRANSACTION 'tx_transfer_9001';

-- Once both PREPARE calls succeed and Coordinator fsyncs GLOBAL_COMMIT:
-- Run on Shard 1 and Shard 2:
COMMIT PREPARED 'tx_transfer_9001';
```

In PostgreSQL, `max_prepared_transactions` defaults to `0` specifically because orphaned prepared transactions are operationally dangerous: an unresolved prepared transaction survives database restarts, continues holding row locks, and blocks `VACUUM` from reclaiming dead tuples until manually resolved via `pg_prepared_xacts`[^pg-prepare].

> [!note] What about Three-Phase Commit (3PC)?
> Three-Phase Commit adds a `PRE-COMMIT` phase between `PREPARE` and `COMMIT` so participants can time out safely in a crash-only network. However, in real asynchronous networks with **network partitions**, 3PC can still violate atomicity (one side of a partition times out and aborts while the other commits). Production distributed databases instead solve coordinator blocking by **replicating the coordinator's log with Raft or Paxos** rather than using 3PC.

## Worked Example: Latency and Availability Impact of 2PC

Let us quantify why 2PC hurts latency and availability in a distributed service architecture.

**Inputs:**
- Number of participants: $N = 4$ services across different hosts.
- Single network round-trip time (RTT): $t_{\text{rtt}} = 4\text{ ms}$.
- Local WAL `fsync` time per node: $t_{\text{fsync}} = 3\text{ ms}$.
- Individual participant availability: $a = 0.999$ (three nines, assuming independent failures).

**Step 1: Minimum critical-path commit latency (ignoring business query time).**

Phase 1 requires one parallel round trip plus participant `fsync`; the coordinator then performs its own `fsync`; Phase 2 requires another round trip plus participant `fsync`:

$$
L_{\text{2PC}} = t_{\text{rtt}} + t_{\text{fsync}} + t_{\text{fsync}} + t_{\text{rtt}} + t_{\text{fsync}}
$$

Substituting the inputs:

$$
L_{\text{2PC}} = 4 + 3 + 3 + 4 + 3 = 17\text{ ms}
$$

**Step 2: Combined write availability across $N = 4$ participants (plus coordinator availability $a_c = 0.999$).**

Because *every* participant and the coordinator must be reachable to commit, availability multiplies across all $N + 1 = 5$ nodes:

$$
A_{\text{total}} = a^{N + 1} = 0.999^{5} \approx 0.99501
$$

**Interpretation:** Even before counting tail latency (where Phase 1 must wait for the *slowest* of all $N$ participants, amplifying [[Tail Latency]]), 2PC adds two network round trips and three sequential disk flushes while holding database locks the entire time. Worse, combining 5 three-nines components drops effective write availability from $99.9\%$ to $99.5\%$—increasing expected annual downtime from about $8.8$ hours to nearly $44$ hours.

## Why Microservices Generally Prefer Sagas Over 2PC

In a [[Microservices]] architecture, engineers almost universally choose [[Saga Pattern]] + [[Delivery Semantics and Idempotency]] over 2PC for five practical reasons:

1. **Blocking and lock contention:** Holding row locks across network round trips causes throughput to collapse under contention, and a coordinator hiccup can freeze hot tables across multiple services.
2. **Multiplicative availability loss:** As shown in the worked example above, every added participant becomes a hard synchronous dependency (a direct tradeoff under [[CAP Theorem]]).
3. **Heterogeneous technology stacks:** Most modern NoSQL databases, search engines, message brokers, and external HTTP APIs (such as payment gateways or SMS providers) do not implement XA / 2PC.
4. **Cross-service coupling:** 2PC forces services to expose low-level database transaction handles to an external coordinator, breaking service encapsulation and independent deployability.
5. **Operational risk of in-doubt transactions:** Resolving orphaned prepared transactions requires manual DBA intervention and blocks database maintenance like vacuuming and schema migrations.

### Where 2PC *Is* Still Used

2PC is far from dead—it simply moved **inside** distributed storage engines:

- **Internally in distributed SQL databases** (such as Google Spanner, CockroachDB, and TiDB), where every shard and the transaction coordinator are themselves replicated Raft/Paxos groups. Because consensus eliminates the single-point-of-failure coordinator, 2PC becomes effectively non-blocking within a single database cluster.
- **Homogeneous legacy enterprise systems** (for example, XA transactions across two relational databases inside the same low-latency data centre) where strict ACID isolation outweighs horizontal elasticity.

## Limitations & Common Pitfalls

- **Confusing 2PC with consensus (Raft / Paxos):** Consensus agrees on a value despite minority node failures; 2PC requires *unanimous* agreement from all participants, so a single unreachable participant forces an abort (or blocks if already prepared).
- **Forgetting to `fsync` the WAL before sending `VOTE_YES`:** If a participant replies `YES` while its prepared state sits only in volatile RAM, a power loss lets it wake up and abort a transaction the coordinator already committed—silently corrupting data.
- **Running 2PC over high-latency or unreliable networks:** Wide-area links dramatically widen the lock-holding and in-doubt windows.
- **Ignoring orphaned prepared transactions in monitoring:** Any system using PostgreSQL `PREPARE TRANSACTION` or XA must alert on prepared transactions older than a few seconds.

## Revision Exercise

> [!example] Exercise: Diagnosing Two 2PC Crash Points
> A distributed transfer runs 2PC across Coordinator $C$, Bank A ($P_1$), and Bank B ($P_2$). Both $P_1$ and $P_2$ flush `PREPARED` to disk and send `VOTE_YES`.
>
> 1. **Case 1:** $C$ crashes *before* flushing `GLOBAL_COMMIT` to its WAL. What happens to $P_1$ and $P_2$ while $C$ is down, and what happens after $C$ restarts?
> 2. **Case 2:** $C$ flushes `GLOBAL_COMMIT` to its WAL, sends `GLOBAL_COMMIT` to $P_1$ (which commits), and then crashes before sending `GLOBAL_COMMIT` to $P_2$. Meanwhile, $P_2$'s operator manually runs `ROLLBACK PREPARED` because $P_2$'s locks were blocking traffic. What goes wrong?

> [!example]- Solution
> 1. **Case 1:** While $C$ is down, both $P_1$ and $P_2$ are blocked in the `PREPARED` (in-doubt) state and continue holding row locks. When $C$ restarts, it scans its WAL, finds no `GLOBAL_COMMIT` record for this transaction, logs `GLOBAL_ABORT`, and sends `GLOBAL_ABORT` to $P_1$ and $P_2$. Both roll back safely and release locks.
> 2. **Case 2:** Atomicity is permanently violated (a **heuristic hazard**). $P_1$ already committed the debit, while $P_2$ manually rolled back the credit. When $C$ restarts, it sees `GLOBAL_COMMIT` in its WAL and tries to deliver `GLOBAL_COMMIT` to $P_2$, only to discover the transaction was already heuristically aborted—requiring manual financial reconciliation.

## Related Notes

- [[Saga Pattern]] — Non-blocking, eventually consistent alternative preferred in microservice architectures.
- [[Delivery Semantics and Idempotency]] — Combining local transactions with reliable messaging (transactional outbox) without needing 2PC between a DB and a broker.
- [[CAP Theorem]] — Why synchronous atomic commitment sacrifices availability during partitions.
- [[Database Sharding]] — Cross-shard transactions are the primary scenario where 2PC appears inside databases.
- [[System_Design - HLD/Order Management System|Order Management System]] — Comparing 2PC vs Saga for order, inventory, and payment consistency.
- [[Tail Latency]] — Why waiting for the slowest of $N$ participants amplifies 2PC commit latency.

## References & Useful Links

[^gray-1978]: [Jim Gray (1978), *Notes on Data Base Operating Systems*, LNCS Vol. 60, Springer](https://doi.org/10.1007/3-540-08755-9_9) — Seminal paper formalising transaction management, Write-Ahead Logging, and the Two-Phase Commit protocol.
[^pg-prepare]: [PostgreSQL Documentation: `PREPARE TRANSACTION`](https://www.postgresql.org/docs/current/sql-prepare-transaction.html) — Official reference for PostgreSQL's 2PC participant commands, session disassociation, durability guarantees, and operational caveats around orphaned locks.
