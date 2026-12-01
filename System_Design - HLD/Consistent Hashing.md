---
note_type: concept
search_stage: serving
tags:
  - system-design
  - hld
  - distributed-systems
  - search-eng
---

## Core idea

**Consistent hashing assigns keys to servers so that adding or removing a server changes only part of the assignment.** This is useful for distributed caches and [[Database Sharding|sharded storage]] whose membership changes.[^lecture]

Back to [[Action-Plan Kanban#HLD|HLD]].

## The Problem: Modulo Hashing Breaks When Servers Change

Imagine you have **3 cache servers** (`A`, `B`, `C`) storing product pages. When a request arrives for `product_10`, your router needs a fast, deterministic rule to know which server holds it without asking all 3 servers.

The simplest approach hashes the key into an integer and takes the remainder modulo the number of servers $N$:[^lecture]

$$
\operatorname{server}(k) = h(k) \bmod N
$$

Suppose we have 4 keys with hash values `10, 11, 12, 13` and $N = 3$ servers (`0 = A`, `1 = B`, `2 = C`), and then we add a 4th server `D = 3`:

| Key hash | `hash % 3` (3 servers) | `hash % 4` (after adding Server D = 3) | Moved? |
|---:|---|---|---|
| 10 | `1` (B) | `2` (C) | **Yes** |
| 11 | `2` (C) | `3` (D) | **Yes** |
| 12 | `0` (A) | `0` (A) | No |
| 13 | `1` (B) | `1` (B) | No |

**Why this breaks in production:** The moment you add a 4th server (or one server crashes so $N$ drops to 2), the divisor $N$ changes and almost every key remaps to a different server (roughly $(N - 1)/N$ of all keys). For a cache, that causes a massive cache-miss storm that slams your database; for a distributed database, it forces petabytes of data to shuffle across the network.[^lecture]

## The Fix: Put Servers and Keys on a Hash Ring

Consistent hashing decouples key placement from $N$:[^lecture]

1. **Create a fixed circular ring** of hash values — e.g., $0$ to $2^{32} - 1$ (visualised below as a clock face from `0` to `99` wrapping back to `0`).
2. **Hash each server** (using its IP or name) onto a position on the ring: `A` at `10`, `B` at `40`, `C` at `80`.
3. **Hash each key** onto the same ring, then **walk clockwise** until you hit the first server (a key landing directly on a server position belongs to that server).

```text
Clockwise order, with wraparound:
0 → A:10 → B:40 → C:80 → 99 → 0
```

| Key position | First server clockwise | Owner |
|---|---|---|
| 5 | A at 10 | A |
| 25 | B at 40 | B |
| 55 | C at 80 | C |
| 90 | A at 10 after wrapping | A |

![[Excalidraw/Consistent Hashing - Ring Routing.excalidraw|700]]

## Why Adding or Removing a Server Barely Disrupts Anything

### Add Server D at position 60

`D` takes only positions `(40, 60]` from `C`. Key `k = 55` moves from `C` to `D`, while `k = 5`, `k = 25`, and `k = 90` stay put. On average, only $1/N$ of keys remap instead of nearly all keys.

### Remove or crash Server B at position 40

Treat this as a separate case, without `D`. Only `B`'s slice `(10, 40]` falls forward clockwise to `C` (`k = 25` moves from `B` to `C`), while everything owned by `A` and `C` stays untouched.

These are **ownership changes**: if `B` crashed, routing requests for `(10, 40]` to `C` does not restore `B`'s lost stored values.

![[Excalidraw/Consistent Hashing - Server Changes.excalidraw|700]]

## Why virtual nodes help

With only 3 physical servers on a ring, random hashing can leave uneven intervals (e.g., `A` at `10`, `B` at `15`, `C` at `80`) so one server holds almost the entire ring while another sits nearly idle. Worse, if `B` crashes, 100% of `B`'s traffic dumps onto a single neighbour (`C`), risking a cascading failure.

**Solution — Virtual Nodes (vnodes):** Instead of placing each physical server at 1 point on the ring, hash it multiple times (typically 100–200 tokens such as `A:0`, `A:1`, …, `A:199`) so every server owns many small slices interleaved around the ring:[^dynamo]

- **Even distribution:** The law of large numbers smooths out key balance dramatically.
- **Heterogeneous hardware:** A machine with $2\times$ RAM can be assigned $2\times$ as many virtual tokens.[^dynamo]
- **Smoother failover:** If `B` dies, its small slices are spread across all surviving servers instead of overwhelming one neighbour.
- **Tradeoff:** Routers store a larger sorted token list — $O(T)$ routing metadata and $O(\log T)$ binary search per lookup for $T$ total tokens.[^lecture]

For example, `A` can own tokens at `10` and `65` while `B` owns tokens at `30` and `85`. Key `k = 50` walks clockwise to `A:1 (65)` and routes to physical Server `A`.

![[Excalidraw/Consistent Hashing - Virtual Nodes.excalidraw|700]]

Balanced token counts smooth out **key distribution** under uniform hashing, not necessarily **request traffic**.

## Three Common Traps (and Operational Boundaries)

1. **"Consistent" ≠ strong data consistency:** Consistent hashing only means stable routing when servers join or leave. It does not copy lost data on a crash or guarantee read/write consistency; caches refill misses from the source while durable stores need a safe migration and recovery policy.[^dynamo]
2. **Replication requires distinct physical hosts:** To store 3 replicas of a key, walk clockwise and pick the first 3 **distinct physical servers**, skipping consecutive virtual tokens that belong to a machine already selected.[^dynamo]
3. **Virtual nodes do NOT fix hot keys:** If one viral post or celebrity profile receives 50% of all traffic, it hashes to one point on the ring and hits one server regardless of vnode count. Handle hot keys with local caching, read replicas, request coalescing, or key salting (`key#1`, `key#2`).

- **Lookup and membership:** Keep token positions sorted for $O(\log T)$ successor lookup in $O(T)$ space; all routers must agree on ring membership, hash function, and key encoding so they route the same key identically.[^lecture]

For search serving, consistent hashing can route product IDs to metadata-cache owners. It does not determine relevance ranking or whether a query must fan out across index shards. Connect this distinction to [[Search Caching]] and [[Database Sharding]].

> [!question] How do vector databases scale search and handle hot shards?
> See [[System_Design - HLD/Vector Search Scaling|Vector Search Scaling]] for an infographic and worked examples connecting consistent hashing, HNSW, exact KNN, query fan-out, and hot-spot handling.

## Revision exercise

Using the original A:10, B:40, C:80 ring, add E at 95. Where do keys at 90 and 5 go? If E fails with no replica, can the ring recover a value stored only on E?

> [!example]- Check your answer
> Position 90 moves from A to E; position 5 stays on A. Removing E sends position 90 back to A, but routing alone cannot restore the lost value. A cache may reload it from the source; durable storage requires another recovery mechanism.

## References & Useful Links

[^lecture]: [Tim Roughgarden and Gregory Valiant — CS168 Lecture 1: Introduction and Consistent Hashing](https://theory.stanford.edu/~tim/s16/l/l1.pdf) — Modulo routing, clockwise ownership, membership changes, and successor lookup.
[^dynamo]: [Giuseppe DeCandia et al. — Dynamo: Amazon’s Highly Available Key-value Store (2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) — Sections 4.2–4.3 explain virtual nodes, capacity weighting, and replication on distinct physical hosts; the broader architecture separates placement from recovery and consistency.
