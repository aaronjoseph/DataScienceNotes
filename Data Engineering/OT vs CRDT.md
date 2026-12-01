---
tags:
  - system-design
  - backend
  - distributed-systems
---

## Overview

When two users edit the same shared document simultaneously over a network, both want their local keystrokes to appear instantly — without waiting 100 ms for a server round-trip lock. The moment you allow optimistic local edits, however, **concurrent operations diverge** if you simply replay them verbatim.

Suppose Alice and Bob both start with the text `"CAT"` (positions `0='C'`, `1='A'`, `2='T'`):
- Alice inserts `'H'` at index `1` (`"CHAT"`).
- Concurrently, Bob deletes index `2` (`"CA"`).

If Bob receives Alice's `Insert('H', 1)` and applies it to `"CA"`, Bob gets `"CHA"`. If Alice receives Bob's `Delete(2)` and applies it blindly to `"CHAT"`, she deletes `'A'` (now at index `2`!) instead of `'T'`, getting `"CHT"`. Both replicas executed the exact same two edits yet ended up with **permanently different documents** (`"CHA"` vs `"CHT"`).

Three major families of algorithms solve real-time concurrent text convergence:
1. **Operational Transformation (OT)** — Transform incoming operations against concurrent operations so positional indices stay consistent.
2. **Conflict-free Replicated Data Types (CRDTs)** — Replace fragile array indices with globally unique, immutable element identities so concurrent operations commute by construction.
3. **Differential Synchronization (DS)** — Periodically diff and fuzzy-patch document states against synchronized shadow copies.

## Operational Transformation (OT)

Introduced by Ellis and Gibbs (1989), **Operational Transformation** keeps a simple linear document representation (a plain character array indexed $0, 1, 2, \dots$) and fixes index drift by mathematically transforming each remote operation against the concurrent operations that have already been applied locally.[^ellis-gibbs]

### Core Idea: The Transformation Function

Given two concurrent operations $op_a$ and $op_b$ generated against the same document state, an **inclusion transformation** function $T(op_a, op_b)$ produces an adjusted operation $op_a'$ that achieves $op_a$'s original intent *after* $op_b$ has already executed.

For simple single-character insertions $I(p, c)$ (insert character $c$ at index $p$) and deletions $D(p)$ (delete character at index $p$), the classic transformation rules are:

- **Insert vs Insert:** $T(I(p_1, c_1), I(p_2, c_2))$:
  - If $p_1 < p_2$, return $I(p_1, c_1)$ (the other insert happened to the right).
  - If $p_1 > p_2$, return $I(p_1 + 1, c_1)$ (shift right by 1).
  - If $p_1 = p_2$, break the tie deterministically using a fixed priority such as `client_id` (e.g., lower `client_id` stays left, higher shifts to $p_1 + 1$).
- **Delete vs Insert:** $T(D(p_1), I(p_2, c_2))$:
  - If $p_1 < p_2$, return $D(p_1)$.
  - If $p_1 \ge p_2$, return $D(p_1 + 1)$ (the target character shifted right by 1).
- **Insert vs Delete:** $T(I(p_1, c_1), D(p_2))$:
  - If $p_1 \le p_2$, return $I(p_1, c_1)$.
  - If $p_1 > p_2$, return $I(p_1 - 1, c_1)$ (shift left by 1).
- **Delete vs Delete:** $T(D(p_1), D(p_2))$:
  - If $p_1 < p_2$, return $D(p_1)$.
  - If $p_1 > p_2$, return $D(p_1 - 1)$.
  - If $p_1 = p_2$, return $\text{NoOp}$ (both users deleted the exact same character).

### Why Production OT Uses a Central Server

In a pure peer-to-peer network with 3+ concurrent editors, OT transformation functions must satisfy two algebraic properties:
- **TP1 (Convergence):** Applying $op_a$ then $T(op_b, op_a)$ produces the exact same state as applying $op_b$ then $T(op_a, op_b)$.
- **TP2 (Transformation Independence):** Transforming $op_c$ along two different equivalent paths produces the exact same operation.

Proving TP2 for rich text (inserts, deletes, formatting spans, tables) is notoriously error-prone; many published P2P OT algorithms were later shown to violate TP2. Production OT systems (following the **Jupiter** / **Google Wave** architecture) eliminate TP2 entirely by placing a **central server** as the single source of truth that assigns a total sequential revision order ($r_1, r_2, r_3, \dots$). Each client keeps at most one unacknowledged batch in flight and transforms its local buffer against incoming server revisions — reducing multi-party synchronization to a clean 2-party client/server problem.

### Worked Example: OT Concurrent Insert and Delete

**Inputs:**
- Initial synchronized document at revision $r = 0$: `"CAT"` (indices `0='C'`, `1='A'`, `2='T'`).
- Alice (`site_id = 1`) executes $op_A = I(1, \text{'H'})$ locally at $r = 0$, giving `"CHAT"`.
- Bob (`site_id = 2`) executes $op_B = D(2)$ locally at $r = 0$, giving `"CA"`.
- Alice's operation reaches the central server first.

**Step 1: Server commits Alice's operation as revision $r = 1$.**

$$
\text{Server state at } r = 1:\quad \text{"CAT"} \xrightarrow{I(1, \text{'H'})} \text{"CHAT"}
$$

**Step 2: Server receives Bob's $op_B = D(2)$ based on $r = 0$, and transforms it against $op_A = I(1, \text{'H'})$.**

Since $p_1 = 2 \ge p_2 = 1$, the Delete-vs-Insert rule shifts Bob's delete index right by 1:

$$
op_B' = T\bigl(D(2),\; I(1, \text{'H'})\bigr) = D(2 + 1) = D(3)
$$

$$
\text{Server state at } r = 2:\quad \text{"CHAT"} \xrightarrow{D(3)} \text{"CHA"}
$$

**Step 3: Server broadcasts $op_B' = D(3)$ to Alice and $op_A = I(1, \text{'H'})$ to Bob.**

- Alice applies $D(3)$ to her local `"CHAT"`, removing `'T'` at index 3 to get **`"CHA"`**.
- Bob's local copy has already executed $op_B = D(2)$ (unacknowledged), so Bob transforms incoming $op_A = I(1, \text{'H'})$ against his pending $op_B = D(2)$. Since $p_1 = 1 \le p_2 = 2$:

$$
op_A' = T\bigl(I(1, \text{'H'}),\; D(2)\bigr) = I(1, \text{'H'})
$$

Bob applies $I(1, \text{'H'})$ to `"CA"` to get **`"CHA"`**. Server, Alice, and Bob all converge to `"CHA"` while preserving both users' intentions (Alice inserted `'H'` after `'C'`, Bob deleted `'T'`).

```mermaid
sequenceDiagram
    participant A as "Alice (starts: CAT, r=0)"
    participant S as "Central OT Server (CAT, r=0)"
    participant B as "Bob (starts: CAT, r=0)"

    Note over A: "Local I(1, 'H') -> CHAT"
    Note over B: "Local D(2) -> CA"
    A->>S: "Send I(1, 'H') at r=0"
    B->>S: "Send D(2) at r=0"
    Note over S: "Commit r=1: I(1, 'H') -> CHAT"
    Note over S: "Transform D(2) vs I(1, 'H') -> D(3)"
    Note over S: "Commit r=2: D(3) -> CHA"
    S-->>A: "Ack r=1, Broadcast r=2: D(3)"
    S-->>B: "Broadcast r=1: I(1, 'H'), Ack r=2"
    Note over A: "Apply D(3) to CHAT -> CHA"
    Note over B: "Transform I(1, 'H') vs local D(2) -> I(1, 'H'); Apply to CA -> CHA"
```

## Conflict-free Replicated Data Types (CRDTs)

Formalized by Marc Shapiro et al. (2011), **CRDTs** are data structures designed so that **any two replicas that have received the same set of updates automatically converge to the exact same state**, regardless of the order in which updates arrive, without any central server or lock.[^shapiro-crdt][^crdt-papers] This property is called **Strong Eventual Consistency (SEC)**.

### State-Based (CvRDT) vs Operation-Based (CmRDT)

| Variant | What Travels Over the Network | Merge / Delivery Requirement | Tradeoffs |
|---|---|---|---|
| **State-based (`CvRDT`)** | Full replica state (or **delta-state** summaries) | Merge operator $\sqcup$ must form a **join-semilattice**: commutative, associative, and idempotent. | Tolerates message duplication, reordering, and drops effortlessly; larger payload unless delta-state CRDTs are used. |
| **Operation-based (`CmRDT`)** | Small update operations (e.g., insert/delete ID) | Concurrent operations must **commute**; network must provide reliable causal broadcast (no drops or duplicates). | Tiny network messages (ideal for keystrokes over [[WebSockets]]); requires causal delivery metadata (version vectors). |

For a state-based CRDT, merging two states $x$ and $y$ satisfies the join-semilattice laws:

$$
x \sqcup y = y \sqcup x \quad (\text{Commutative})
$$

$$
(x \sqcup y) \sqcup z = x \sqcup (y \sqcup z) \quad (\text{Associative})
$$

$$
x \sqcup x = x \quad (\text{Idempotent})
$$

### Sequence CRDTs for Collaborative Text

Integers (`0, 1, 2`) shift whenever an earlier character is inserted or deleted. Text CRDTs eliminate shifting indices by giving every character a **globally unique, immutable identifier** and ordering characters by those IDs. Two major designs exist:

1. **Fractional Indexing / Tree-Path IDs (Logoot, LSEQ):**
   - Assign each character a dense ordered position between its left and right neighbors, plus a unique `site_id` to break ties.
   - Example: `'C'` at `1.0`, `'A'` at `2.0`, `'T'` at `3.0`. Inserting `'H'` between `'C'` and `'A'` assigns position `1.5`. Deleting `'T'` simply removes ID `3.0` — `'H'` stays at `1.5` regardless of order!
   - **Why naive floating-point numbers fail:** IEEE 754 floats lose precision after ~52 consecutive midpoints at the same spot. Production algorithms like **LSEQ** use arbitrary-depth path lists (sequences of integers + site IDs) with adaptive boundary allocation so you never run out of room between two adjacent characters.
2. **Causal Linked Lists (RGA — Replicated Growable Array, YATA / Yjs, Automerge):**
   - Each character carries a unique `(lamport_clock, site_id)` identifier and points to the **ID of the character immediately to its left** at the moment of insertion.
   - Concurrent inserts after the same left neighbor are deterministically ordered by comparing their `(lamport_clock, site_id)` pairs (higher timestamp or tie-broken `site_id` wins the left slot).
   - **Interleaving protection:** Modern list CRDTs (such as Yjs's YATA and Automerge's RGA variant) keep contiguous typed runs together instead of randomly interleaving characters when two users type full words at the exact same cursor position.

```mermaid
sequenceDiagram
    participant A as "Replica A (offline-capable)"
    participant B as "Replica B (offline-capable)"

    Note over A,B: "Initial state: C(1,0), A(2,0), T(3,0)"
    Note over A: "Offline: Insert H after C -> ID (4,A)"
    Note over B: "Offline: Delete T(3,0) -> mark tombstone"
    Note over A: "Local text: CHAT"
    Note over B: "Local text: CA"
    A->>B: "Sync op: Insert H(4,A) after C(1,0)"
    B->>A: "Sync op: Tombstone T(3,0)"
    Note over A: "Mark T(3,0) tombstone -> CHA"
    Note over B: "Insert H(4,A) after C(1,0) -> CHA"
```

### Tombstones and Metadata Growth

In linked-list CRDTs like RGA, when a user deletes character `X`, replicas **cannot physically erase `X`'s node immediately**: another offline replica might still send an operation saying "insert `'Y'` right after `X`." Instead, deletion flips a flag turning `X` into a hidden **tombstone**.

Over thousands of editing sessions, a 10 KB document can accumulate megabytes of tombstones and per-character metadata. Practical CRDT engines combat this through:
- **Run-length encoding / columnar compression:** Merging contiguous keystrokes from the same user into a single span block (Yjs and Automerge compress metadata dramatically on disk and in RAM).
- **Safe tombstone garbage collection:** Pruning tombstones only once every known replica has observed the deletion (hard in open-ended offline P2P systems, much easier when a central sync server tracks active client watermarks or cuts periodic snapshots).

## Differential Synchronization

Proposed by Neil Fraser (2009), **Differential Synchronization (DS)** takes a radically different approach: instead of tracking every individual edit operation, both the client and the server maintain a **shadow copy** representing the last mutually agreed-upon version of the document, and continuously run a background **diff-and-patch** loop.[^fraser-ds]

```mermaid
flowchart LR
    CT["Client Text (live editor)"]
    CS["Client Shadow"]
    PatchCS["Patch -> Network"]
    SS["Server Shadow"]
    ST["Server Text (canonical)"]
    PatchSC["Patch -> Network"]

    CT -->|"1. Diff(Client Shadow, Client Text)"| PatchCS
    CT -.->|"2. Copy to Client Shadow"| CS
    PatchCS -->|"3. Fuzzy-patch onto Server Shadow & Server Text"| ST
    PatchCS --> SS
    ST -->|"4. Diff(Server Shadow, Server Text)"| PatchSC
    ST -.->|"5. Copy to Server Shadow"| SS
    PatchSC -->|"6. Fuzzy-patch onto Client Shadow & Client Text"| CT
    PatchSC --> CS
```

### How One Cycle Works

1. **Client Diff:** Compute `edits = diff(client_shadow, client_text)`, immediately copy `client_text` into `client_shadow`, and transmit `edits` to the server.
2. **Server Patch:** Apply `edits` identically to `server_shadow` (guaranteed exact match if no packet was lost) and **best-effort fuzzy patch** `edits` onto `server_text` (using context matching such as Bitap so minor surrounding edits still land in the right spot).
3. **Reverse Half-Cycle:** The server diffs `server_shadow` against `server_text`, updates `server_shadow`, and sends the resulting reverse patches back to the client.
4. **Packet-Loss Recovery (Guaranteed Delivery):** Keeping a **backup shadow** on the server lets the protocol detect a dropped response via version numbers and cleanly roll back the shadow to re-sync without corrupting state.[^fraser-ds]

**Strengths & limits:** DS is simple to bolt onto existing plain-text or JSON editors and naturally coalesces rapid edits into compact diffs. However, because fuzzy patching relies on surrounding text context rather than formal character identity, simultaneous overlapping edits in repetitive text can occasionally drop a conflicting edit or land slightly off-target compared to OT or CRDTs.

## Comparison: OT vs CRDT vs Differential Synchronization

| Dimension | Operational Transformation (OT) | CRDT (Sequence / Text) | Differential Synchronization (DS) |
|---|---|---|---|
| **Coordination Model** | Central server (in production) | Decentralized / P2P or server-relayed | Client-server (pairwise shadows) |
| **Offline Editing** | Limited (hard to merge long divergent branches cleanly) | Native first-class support (merge on reconnect) | Moderate (fuzzy patch degrades on heavily diverged text) |
| **Convergence Guarantee** | Provable with central server; hard in P2P (TP2) | Mathematically guaranteed (SEC) | Best-effort (fuzzy patching can drop conflicting edits) |
| **Memory & Storage Overhead** | Low (plain text + bounded op history) | Higher (per-character IDs + tombstones, mitigated by run compression) | Moderate (2–3 document copies per active client on server) |
| **Implementation Complexity** | High (transformation matrix grows quadratically with op types, e.g., rich text) | Moderate-High (tricky interleaving & GC, but mature libraries exist: Yjs, Automerge) | Low (reuses standard Diff-Match-Patch libraries) |
| **Server CPU / State** | Stateful per document (transforms ops) | Server can be a dumb encrypted relay or storage node | Server stores a per-client shadow copy (memory-heavy at high concurrency) |
| **Best Fit** | Cloud-first web docs with central authority & rich formatting | Local-first apps, offline mobile collaboration, P2P, end-to-end encrypted docs | Quick collaborative sync for small teams or plain-text fields where occasional fuzzy-merge glitches are acceptable |

## Limitations & Common Pitfalls

- **Underestimating rich-text complexity:** Plain-text insert/delete is only the starting point. Bold/italic spans, nested bullet lists, and collaborative tables multiply OT's transformation matrix and require specialized rich-text CRDTs (e.g., Peritext) to preserve formatting intent across concurrent edits.
- **Expecting CRDTs to handle semantic invariants:** CRDTs guarantee *syntactic* convergence, not arbitrary business rules. For example, a CRDT cannot enforce "account balance must never go below zero" without coordination — see [[CAP Theorem]].
- **Ignoring undo/redo semantics:** In a multiplayer editor, pressing `Ctrl+Z` should undo *your* last edit, not revert someone else's subsequent keystroke. Both OT and CRDTs require tracking per-user inverse operations rather than simply popping the global history stack.
- **Unbounded CRDT history in long-lived documents:** If a team edits a single design doc for years without periodic compaction or snapshots, loading the full CRDT operation log slows initial page load. Always checkpoint compacted state snapshots and stream only recent deltas.

## Revision Exercise

> [!example] Exercise: Transforming Concurrent Edits and Comparing Architectures
> Two collaborators, Alice (`site_id = 1`) and Bob (`site_id = 2`), start with the string `"CODE"` at revision $r = 0$.
> - Alice executes `Delete(1)` (deleting `'O'`, leaving `"CDE"`).
> - Concurrently, Bob executes `Insert(3, 'R')` (inserting `'R'` before `'E'`, giving `"CODRE"`).
>
> **Questions:**
> 1. Using centralized **OT**, suppose Bob's `Insert(3, 'R')` reaches the server first (revision $r = 1$). Compute the transformed operation $op_A'$ for Alice's `Delete(1)` and verify the final string on the server, Alice, and Bob.
> 2. Now suppose you are building a **local-first, end-to-end encrypted** note-taking app where users edit documents on airplanes for hours and the server is never allowed to read plaintext. Would you pick OT, CRDT, or Differential Synchronization? Explain why.

> [!tip]- Solution
> 1. **OT trace:**
>    - **Server commits $r = 1$ (Bob's `Insert(3, 'R')`):** `"CODE"` becomes `"CODRE"`.
>    - **Server transforms Alice's `Delete(1)` against `Insert(3, 'R')`:** Since $p_1 = 1 < p_2 = 3$, the insertion happened strictly to the right of Alice's delete, so Alice's index does not shift:
>
>      $$
>      op_A' = T\bigl(D(1),\; I(3, \text{'R'})\bigr) = D(1)
>      $$
>
>    - **Server commits $r = 2$ (`Delete(1)`):** `"CODRE"` becomes `"CDRE"`.
>    - **Bob receives `Delete(1)`:** applies it to `"CODRE"` to get **`"CDRE"`**.
>    - **Alice receives `Insert(3, 'R')` while holding local pending `Delete(1)`:** transforms $I(3, \text{'R'})$ against $D(1)$. Since $p_1 = 3 > p_2 = 1$, the insert index shifts left by 1:
>
>      $$
>      op_B' = T\bigl(I(3, \text{'R'}),\; D(1)\bigr) = I(2, \text{'R'})
>      $$
>
>      Alice applies `Insert(2, 'R')` to `"CDE"` to get **`"CDRE"`**. All three converge to `"CDRE"`.
> 2. **Architecture choice:** **CRDTs.** Both centralized OT and Differential Synchronization require the server to inspect plaintext operations or compute diffs/patches on the document, which breaks end-to-end encryption. Furthermore, hours of offline airplane edits create deep divergent histories that CRDTs merge deterministically on client devices while treating the server as an untrusted encrypted blob/operation relay.

## Related Notes

- [[System_Design - HLD/Collaborative Document Editor|Collaborative Document Editor]] — End-to-end system design combining [[WebSockets]], persistence, presence cursors, and OT/CRDT synchronization.
- [[WebSockets]] — Full-duplex transport layer commonly used to stream real-time OT operations or CRDT deltas.
- [[CAP Theorem]] — Why offline-first CRDTs choose Availability and Partition Tolerance with Strong Eventual Consistency rather than linearizability.

## References & Useful Links

[^ellis-gibbs]: [Ellis & Gibbs (1989): Concurrency Control in Groupware Systems (SIGMOD '89)](https://doi.org/10.1145/67544.66963) — Foundational paper introducing Operational Transformation for real-time collaborative editing.
[^shapiro-crdt]: [Shapiro, Preguiça, Baquero & Zawirski (2011): Conflict-free Replicated Data Types (SSS 2011)](https://doi.org/10.1007/978-3-642-24550-3_29) — Formal definition of state-based (`CvRDT`) and operation-based (`CmRDT`) CRDTs and Strong Eventual Consistency.
[^crdt-papers]: [CRDT.tech Papers Repository](https://crdt.tech/papers/) — Curated bibliography of sequence CRDTs (RGA, Logoot, LSEQ, YATA), delta-state CRDTs, and formal proofs.
[^fraser-ds]: [Neil Fraser (2009): Differential Synchronization](https://neil.fraser.name/writing/sync/) — Complete explanation of the shadow-copy diff/patch loop, fuzzy patching, and backup shadows for guaranteed delivery.
