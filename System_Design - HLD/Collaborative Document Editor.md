---
tags:
  - system-design
  - hld
  - backend
  - distributed-systems
---

## Problem Statement

Design a **real-time collaborative document editor** that enables multiple users to edit the same structured text document concurrently from different devices, see each other's edits and cursors within milliseconds, recover cleanly from offline periods, and browse version history without losing committed work.

## Requirements

### Functional

- **Document lifecycle & ACLs:** create, organize, share, and enforce role-based access control (`owner`, `editor`, `commenter`, `viewer`).
- **Real-time concurrent editing:** multiple users insert, delete, and format text simultaneously while converging to an identical document state.
- **Live presence:** broadcast active participants, cursor positions, text selections, and typing indicators in real time.
- **Offline editing & reconnection sync:** allow edits during temporary network drops and reconcile cleanly upon reconnection.
- **Version history:** view and restore historical snapshots without blocking live editors.

### Non-Functional

- **Instant local responsiveness:** local keystrokes render optimistically in $< 16\text{ ms}$ (never wait for a server round-trip before painting).
- **Low remote propagation latency:** p99 edit visibility to peers under $200\text{ ms}$ within the same region (see [[Tail Latency]]).
- **Strong eventual consistency (convergence):** all clients that have received the same set of edits must display the exact same document, preserving user intent.
- **Durability:** once an edit is acknowledged by the server, it must survive node crashes.
- **Concurrency bounds:** scale horizontally to tens of millions of documents and up to roughly $100\text{--}200$ simultaneous editors (plus thousands of read-only viewers) on a single hot document.

## Capacity Estimation

Assume a collaborative workspace platform with the following inputs:

- Daily Active Users (DAU): $50 \times 10^6$
- Concurrent open document connections at peak: $C_{\text{peak}} = 10 \times 10^6$
- Fraction of open sessions actively typing at any instant: $10\%$ ($10^6$ active typists)
- Average batched edit operations per active typist: $0.5\text{ ops/s}$ (keystrokes coalesced every $100\text{--}300\text{ ms}$)
- Average serialized operation size: $150\text{ bytes}$
- Sustained WebSocket connections per gateway node: $50{,}000$

**Step 1: WebSocket Gateway fleet size.**

$$
N_{\text{gw}} = \frac{10 \times 10^6}{50{,}000} = 200 \text{ gateway nodes}
$$

With $30\%$ headroom for regional failovers and rolling deploys, provision roughly $260\text{--}300$ stateful gateway nodes.

**Step 2: Peak operation ingestion throughput.**

$$
R_{\text{ops}} = 10^6 \times 0.5\text{ ops/s} = 500{,}000 \text{ ops/s}
$$

**Step 3: Raw operation log ingestion bandwidth.**

$$
B_{\text{ingest}} = 500{,}000 \text{ ops/s} \times 150\text{ bytes} = 75\text{ MB/s}
$$

**Step 4: Daily operation log storage (assuming average traffic is $40\%$ of peak).**

$$
\text{Storage}_{\text{day}} = (0.4 \times 75\text{ MB/s}) \times 86{,}400\text{ s} \approx 2.59\text{ TB/day}
$$

Periodic snapshot compaction allows older granular operation logs to be compressed and archived to cheap object storage while keeping recent logs hot for fast catch-up.

## Real-Time Transport Trade-Off Analysis

Before choosing a transport layer, compare the four main web push/sync options for continuous bidirectional editing:

| Transport | Direction | Latency & Overhead | Firewall / Proxy Compatibility | Fit for Collaborative Editing |
|---|---|---|---|---|
| **Short Polling** | Client-initiated HTTP loop | High latency (bounded by poll interval); massive wasted empty polls | Universal | Unsuitable — wastes bandwidth and feels laggy |
| **Long Polling** | Held HTTP request + separate POST | Moderate latency; repeated HTTP header/TLS framing overhead under fast typing | High | Fallback only — degrades under rapid bidirectional edit bursts |
| **Server-Sent Events (SSE)** | Unidirectional (server $\to$ client) | Low server-push latency, but client edits require separate HTTP POSTs; UTF-8 text only | High (standard HTTP) | Good for read-only live viewers or feeds; awkward for high-frequency bidirectional edits + binary frames |
| **[[WebSockets]]** | Full-duplex bidirectional over one TCP connection | Lowest per-message framing overhead ($2\text{--}14\text{ bytes}$); supports compact binary protobuf frames | Good over TLS (`wss://`), occasional legacy proxy drops | **Primary choice** for active editors and presence streams[^rfc6455] |

**Choice:** Use **[[WebSockets]]** over TLS (`wss://`) with binary framing (Protobuf or MessagePack) for active editing sessions, multiplexing edit operations and throttled cursor presence over one persistent connection. Retain an automatic **SSE + HTTP POST fallback** only for restrictive corporate networks that strip HTTP `Upgrade` headers.

## Concurrency Control & Conflict Resolution

Naive last-write-wins (overwriting the whole document text) silently clobbers concurrent edits. Collaborative editors use specialized convergence algorithms — see [[OT vs CRDT]] for a deep algorithmic treatment.

| Approach | Coordination Model | Convergence Mechanism | Metadata Overhead | Offline / P2P Support | Strengths & Trade-Offs |
|---|---|---|---|---|---|
| **Operational Transformation (OT)** | Central authoritative server per document (Jupiter-style) | Transform concurrent operation indices against server-ordered history | Very low (plain text + revision integers) | Moderate (client rebases queued ops on reconnect) | Compact storage, natural ACL/audit sequencing, proven for rich text; transformation functions are notoriously subtle to prove bug-free |
| **CRDT (Sequence CRDTs: RGA, YATA, Fugue)** | Decentralized or server-assisted | Every character gets a globally unique, totally ordered ID; ops commute mathematically[^shapiro-crdt] | High (per-character IDs + deleted-char tombstones) | Excellent (merges arbitrary offline forks without a sequencer) | Zero central sequencer bottleneck, ideal for offline-first and local-first apps; requires tombstone compaction and careful interleaving prevention |
| **Differential Synchronization** | Client-server loop with twin shadow copies | Periodically computes text diffs against shadows and applies fuzzy patches[^diff-sync] | Low (holds shadow text copy) | Moderate (recovers from dropped packets) | Simple to prototype and fault-tolerant on lossy links; fuzzy patching is less deterministic for structured rich-text trees and exact revision logs |

**When to choose which:**

- **Choose Central-Server OT** when you already have an authoritative cloud backend enforcing permissions, audit logs, and version history, and want minimal document memory overhead for long documents.
- **Choose Sequence CRDTs** when offline-first editing (mobile apps offline for hours/days), multi-region active-active writes without cross-region routing, or peer-to-peer sync is a primary product requirement.
- **Hybrid pattern:** Many modern cloud editors use a **CRDT data model** (simplifying conflict resolution and offline merges) paired with a **central document server** for persistence, authentication, snapshot compaction, and broadcast fan-out.

## High-Level Architecture

```mermaid
flowchart LR
    Client["Editor Clients (Local State + Op Queue)"] --> LB["L4/L7 Load Balancer"]
    LB --> WSGW["WebSocket Gateway Fleet (Consistent Hash by doc_id)"]
    WSGW -->|"Edit ops"| Collab["Collaboration Session Service (Doc Coordinator)"]
    WSGW -->|"Ephemeral cursors"| Pres["Presence Service (In-Memory / Redis)"]
    Collab -->|"Append committed op"| OpLog[("Operation Log Store (Partitioned by doc_id)")]
    Collab -->|"Async snapshot trigger"| SnapSvc["Snapshot Worker"]
    SnapSvc --> Obj[("Object Storage (Document Snapshots)")]
    Collab -->|"Broadcast committed op"| PubSub["Redis Pub/Sub (Multi-Gateway Fan-Out)"]
    PubSub --> WSGW
    Collab --> MetaDB[("Metadata & ACL DB (PostgreSQL)")]
```

### Core Components

1. **WebSocket Gateway:** Terminates persistent `wss://` connections, validates JWT tokens, and routes all editors of `doc_id` to the same **Collaboration Session Service** instance using [[System_Design - HLD/Consistent Hashing|Consistent Hashing]] on `doc_id`.
2. **Collaboration / Session Service (Document Coordinator):** Owns the authoritative in-memory state of an active document while it is open. Under OT, it assigns monotonically increasing revision numbers $r = 1, 2, 3, \dots$, transforms incoming operations against concurrent edits, persists them to the Operation Log, and broadcasts the canonical operation to all connected peers.
3. **Operation Log + Periodic Snapshots:** Every committed operation is appended durably to an append-only **Operation Log** partitioned by `doc_id`. Every $N$ operations (e.g., $1{,}000$ ops) or every $5$ minutes, a background **Snapshot Worker** materializes a compressed document checkpoint into **Object Storage** (similar to blob versioning in [[System_Design - HLD/File Storage System|File Storage System]]). Opening a document loads the latest snapshot at revision $r_s$ plus only the tail operations $(r_s, r_{\text{head}}]$.
4. **Ephemeral Presence Channel:** Cursor coordinates, text highlights, and active-user badges are throttled (e.g., max 10 updates/sec), routed through an in-memory **Presence Service**, and **never written to the Operation Log**. Losing a cursor packet is harmless because the next update supersedes it.

## Worked Concurrent-Edit Trace (OT vs. CRDT)

**Setup:** Document starts at revision $r = 0$ with text `"CAT"` (0-indexed: `C=0, A=1, T=2`).

- **User A** inserts `"H"` at index $1$, intending `"CHAT"`: $O_A = \text{Ins}(1, \text{"H"})$ based on $r = 0$.
- **User B** concurrently deletes $1$ character at index $2$ (`"T"`), intending `"CA"`: $O_B = \text{Del}(2, 1)$ based on $r = 0$.

```mermaid
sequenceDiagram
    participant A as Client A
    participant S as Doc Coordinator
    participant B as Client B

    Note over A: Local optimistic apply Ins(1,"H") -> "CHAT"
    Note over B: Local optimistic apply Del(2,1) -> "CA"
    A->>S: Submit O_A = Ins(1,"H") at base r=0
    B->>S: Submit O_B = Del(2,1) at base r=0
    S->>S: Accept O_A first -> r=1 ("CHAT")
    S-->>A: ACK O_A (r=1)
    S-->>B: Broadcast O_A = Ins(1,"H") (r=1)
    Note over B: Transform O_A vs unacked O_B -> Ins(1,"H") on "CA" -> "CHA"
    S->>S: Transform O_B (base r=0) vs O_A (r=1) -> O_B' = Del(3,1)
    S->>S: Apply O_B' to "CHAT" -> r=2 ("CHA")
    S-->>B: ACK O_B (r=2)
    S-->>A: Broadcast O_B' = Del(3,1) (r=2)
    Note over A: Apply O_B' = Del(3,1) to "CHAT" -> "CHA"
```

**Step-by-step index transformation (Server-Sequenced OT):**

1. **Server receives $O_A$ first:** Base revision matches $r = 0$. Server applies $\text{Ins}(1, \text{"H"})$ to `"CAT"`, yielding `"CHAT"` at $r = 1$.
2. **Server receives $O_B$ next:** Its base revision is $r = 0$, which lags the server's $r = 1$. Server transforms $O_B = \text{Del}(2, 1)$ against $O_A = \text{Ins}(1, \text{"H"})$. Because $O_A$ inserted $1$ character at position $1 \le 2$, the target character `"T"` shifted right by $1$:

$$
O_B' = T\big(\text{Del}(2, 1),\; \text{Ins}(1, \text{"H"})\big) = \text{Del}(2 + 1, 1) = \text{Del}(3, 1)
$$

3. **Server applies $O_B'$ to `"CHAT"`:** Deletes index $3$ (`"T"`), yielding `"CHA"` at $r = 2$, and broadcasts $O_B'$ to Client A.
4. **Client B receives $O_A$ while $O_B$ is still unacknowledged:** Client B transforms incoming $O_A = \text{Ins}(1, \text{"H"})$ against its in-flight $O_B = \text{Del}(2, 1)$. Because $1 < 2$, the insertion index is unaffected, so Client B applies $\text{Ins}(1, \text{"H"})$ to `"CA"`, converging to `"CHA"`.

**How a Sequence CRDT resolves the exact same race:**

Each character has an immutable unique ID: `[C@1, A@2, T@3]`. User A emits `Insert(id=H@4, after=C@1)` and User B emits `Tombstone(target=T@3)`. Because neither operation depends on shifting array positions, applying them in either order produces `[C@1, H@4, A@2, (T@3 dead)]`, which renders as `"CHA"` without needing a central transformation step.[^shapiro-crdt]

## Offline Edits & Reconnection Sync

Clients persist their latest acknowledged snapshot and unacknowledged local operations in local browser storage (e.g., IndexedDB) so refreshes or network drops never discard typed text.

```mermaid
stateDiagram-v2
    [*] --> ONLINE_SYNCED
    ONLINE_SYNCED --> IN_FLIGHT_ACK: Local edit sent (1 batch in flight)
    IN_FLIGHT_ACK --> ONLINE_SYNCED: Server ACK received
    ONLINE_SYNCED --> OFFLINE_BUFFERING: WebSocket disconnected
    IN_FLIGHT_ACK --> OFFLINE_BUFFERING: Connection drop / timeout
    OFFLINE_BUFFERING --> RECONNECTING_CATCHUP: Network restored (send last_acked_rev)
    RECONNECTING_CATCHUP --> ONLINE_SYNCED: Missed ops rebased & local queue flushed
    RECONNECTING_CATCHUP --> RESYNC_SNAPSHOT: Offline gap exceeds op-log retention
    RESYNC_SNAPSHOT --> ONLINE_SYNCED: Load snapshot + merge/rebase local buffer
```

- **OT single-in-flight pipeline:** While online, a client keeps at most one unacknowledged batch in flight and composes additional keystrokes into a local buffer. Once `ACK` arrives, it sends the composed buffer. This keeps client-side OT state simple (at most two states to transform against: in-flight + buffered).
- **Reconnection catch-up:** On reconnect, the client sends `(doc_id, last_acked_rev, client_op_ids)`. The server checks `client_op_ids` for idempotency (in case the last in-flight op was actually committed before the socket dropped — see [[Delivery Semantics and Idempotency]]), returns all missed canonical operations $(r_{\text{acked}}, r_{\text{head}}]$, and lets the client transform/rebase its offline buffer before submitting it.
- **CRDT reconnection:** The client sends its causal version vector (highest seen clock per replica), exchanges missing operations in both directions, and merges deterministically — making multi-day offline merges far cleaner than rebasing thousands of OT operations.

## Scaling, Failure Modes & Limitations

- **Document coordinator failover:** If the Collaboration Service node owning `doc_id` crashes, the consistent-hash ring reassigns `doc_id` to a standby node. The new coordinator loads the latest Object Storage snapshot plus the tail of the durable Operation Log to rebuild the exact state at $r_{\text{head}}$, and WebSocket gateways reconnect clients seamlessly with their `last_acked_rev`.
- **Hot document (thousands of viewers):** A viral announcement document with 10 editors and $10{,}000$ viewers will overwhelm a single coordinator if every viewer connects directly. Separate **editors** (routed to the coordinator) from **read-only viewers** (subscribed via tiered Redis Pub/Sub or CDN-backed fan-out nodes receiving compacted read-only diffs).
- **Mid-session permission revocation:** When an owner removes an editor's access in the Metadata DB, publish a revocation event to the document coordinator and WebSocket Gateway so the user's socket is immediately downgraded to read-only or closed — never rely solely on initial handshake JWT expiry.
- **Collaborative undo/redo:** Pressing `Ctrl+Z` must **not** pop the global revision stack (which would undo another collaborator's edit). Instead, maintain a per-user undo stack and invert only that user's operation, transforming the inverse through all subsequent operations from other users.
- **CRDT tombstone bloat:** In long-lived documents with heavy editing, deleted-character tombstones can outnumber live text by $5\times\text{--}10\times$. Compact tombstones periodically once all active replicas acknowledge a causal stability barrier, or cut a fresh epoch snapshot for inactive documents.

> [!example]- Revision Exercise: Handling a Dropped ACK
> Client A sends operation $O_A$ with `op_id = uuid-99` at `base_rev = 41`. The Collaboration Service persists $O_A$ as `rev = 42` and broadcasts it to Client B, but Client A's Wi-Fi drops before receiving the `ACK`.
>
> **Question:** When Client A reconnects and retries `uuid-99`, what prevents $O_A$ from being applied twice (duplicating the inserted text)?
>
> **Solution:**
> Every client operation carries a client-generated **idempotency key** (`client_id`, `client_seq` or `op_id`), stored alongside the committed operation in the Operation Log and indexed in the coordinator's recent-op window. On reconnect, Client A first pulls missed revisions after `last_acked_rev = 41` and sees `rev = 42` tagged with its own `op_id = uuid-99`, clearing `uuid-99` from its pending queue. Even if Client A re-submits `uuid-99` first, the coordinator detects the duplicate `op_id` and returns the existing `ACK (rev = 42)` without re-applying the edit.

## Related Notes

- [[OT vs CRDT]] — detailed mechanics, convergence proofs, and data structures for OT and sequence CRDTs.
- [[WebSockets]] — protocol handshake, framing, heartbeats, and connection scaling.
- [[System_Design - HLD/Consistent Hashing|Consistent Hashing]] — sticky routing of document sessions to stateful coordinators.
- [[Delivery Semantics and Idempotency]] — idempotent operation submission across reconnects and dropped ACKs.
- [[System_Design - HLD/File Storage System|File Storage System]] — chunked blob storage and versioned snapshots in object storage.
- [[Tail Latency]] — why optimistic local rendering and low-p99 broadcast latency are critical for perceived responsiveness.

## References & Useful Links

[^rfc6455]: [IETF RFC 6455: The WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455) — Specification of full-duplex bidirectional framing over a single upgraded TCP connection.
[^shapiro-crdt]: [Shapiro, Preguiça, Baquero, and Zawirski (2011): A Comprehensive Study of Convergent and Commutative Replicated Data Types (INRIA RR-7506)](https://hal.inria.fr/inria-00555588) — Foundational formalization of state-based and operation-based CRDTs and strong eventual consistency.
[^diff-sync]: [Neil Fraser (2009): Differential Synchronization](https://neil.fraser.name/writing/sync/) — Shadow-copy diff/patch synchronization algorithm as an alternative to OT and CRDTs.
