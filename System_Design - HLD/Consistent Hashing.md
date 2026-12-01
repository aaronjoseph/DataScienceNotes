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

**Consistent hashing assigns keys to servers so that adding or removing a server changes only part of the assignment.** This is useful for distributed caches and [[Database Sharding|sharded storage]] whose membership changes (see [Stanford CS168 Lecture 1: Consistent Hashing](https://theory.stanford.edu/~tim/s16/l/l1.pdf)).

Back to [[Action-Plan Kanban#HLD|HLD]].

## The Problem: Modulo Hashing Breaks When Servers Change

Imagine you have **3 cache servers** (`A`, `B`, `C`) storing product pages. When a request arrives for `product_10`, your router needs a fast, deterministic rule to know which server holds it without asking all 3 servers.

The simplest approach hashes the key into an integer and takes the remainder modulo the number of servers $N$:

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

**Why this breaks in production:** The moment you add a 4th server (or one server crashes so $N$ drops to 2), the divisor $N$ changes and almost every key remaps to a different server (roughly $(N - 1)/N$ of all keys). For a cache, that causes a massive cache-miss storm that slams your database; for a distributed database, it forces petabytes of data to shuffle across the network ([Stanford CS168 Lecture 1: Consistent Hashing](https://theory.stanford.edu/~tim/s16/l/l1.pdf)).

## The Fix: Put Servers and Keys on a Hash Ring

Consistent hashing decouples key placement from $N$, as formalized in [Karger et al. (STOC 1997) — Consistent Hashing and Random Trees](https://www.cs.princeton.edu/courses/archive/fall09/cos518/papers/chash.pdf):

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

### What "a key moves" actually means (routing vs. data)

Consistent hashing is **only a routing map**, not a data-copying tool. Saying *"key `k = 25` moves from `B` to `C`"* means future requests for `k = 25` will be **sent** to `C` instead of `B` — it does not magically copy `B`'s bytes over to `C`.

Here is what happens step by step when `B` crashes:

1. **Before the crash:** `product_25` was stored only on `B`; `C` never held a copy of it.
2. **`B` crashes:** `B` goes offline with its local memory/disk, and the router removes `B` from the ring.
3. **Next request for `k = 25`:** Walking clockwise from `25` now lands on `C`, **but `C` has never seen `product_25` before**.

How systems handle that gap depends on whether they are caches or durable databases:

- **In a cache (e.g., Redis, Memcached):** `C` returns a **cache miss**. Your application fetches `product_25` from the backing database, returns it to the user, and writes it into `C`. Only `B`'s slice `(10, 40]` sees temporary misses while warming up.
- **In a durable database (e.g., Dynamo, Cassandra):** If `B` held the only copy, that data is **lost** — routing requests to `C` cannot recover it. Durable [[System_Design - HLD/Key-Value Store|key-value stores]] therefore pair consistent hashing with **replication**: each key is written to the first $R$ distinct physical servers clockwise (e.g., both `B` and `C`), so `C` already holds a backup copy when `B` crashes (see Section 4.3 of the [Amazon Dynamo paper (DeCandia et al., SOSP 2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)).

The exact same rule applies when **adding Server `D` at `60`**: `D` starts completely empty. A cache fills `D` lazily on cache misses (while `C`'s old copy expires), whereas a database must run a **rebalancing / migration** job to copy `(40, 60]` from `C` to `D` before `D` serves reads.

![[Excalidraw/Consistent Hashing - Server Changes.excalidraw|700]]

## Why virtual nodes help

Placing each physical server at only one point on the ring fails in two predictable ways:

- **Non-uniform key partitions:** Random hashing can cluster servers closely together. For example, with `A` at `10`, `B` at `15`, and `C` at `80`, Server `B` owns only `(10, 15]` (5% of the ring) while Server `C` owns `(15, 80]` (65% of the ring) — leaving `C` overloaded and `B` mostly idle.
- **Single-neighbour failure cascades:** If `B` crashes in a 1-token-per-server ring, 100% of `B`'s traffic immediately dumps onto its single clockwise neighbour (`C`), risking a cascading overload.

**Virtual nodes (vnodes)** fix both problems by giving each physical server **multiple interleaved positions** around the ring instead of just one.

### How virtual nodes work under the hood

Rather than hashing `"ServerA"` once, the coordinator hashes the server identifier with $V$ distinct suffixes to generate $V$ **virtual nodes** (also called **tokens**):

```text
Server A tokens: h("ServerA#0") = 10, h("ServerA#1") = 65, ..., h("ServerA#(V-1)")
Server B tokens: h("ServerB#0") = 30, h("ServerB#1") = 85, ..., h("ServerB#(V-1)")
```

In the [Apache Cassandra Documentation — Dynamo Architecture & Virtual Nodes](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html), each physical machine has a single **host ID** (network **endpoint**) that owns multiple **tokens** on the ring, where each `(token, host_id)` ownership slice is one **virtual node (vnode)**.

Inside the router or coordinator, all $T = N \cdot V$ tokens across $N$ physical servers are kept in a sorted array or balanced search tree of `(token_position, physical_host)` entries:

1. Hash the incoming key `k` to get position `p = h(k)` on the ring.
2. Run binary search in $O(\log T)$ time (using $O(T)$ memory) to find the first `token_position >= p`, wrapping back to index `0` if `p` exceeds the largest token ([Stanford CS168 Lecture 1: Consistent Hashing](https://theory.stanford.edu/~tim/s16/l/l1.pdf)).
3. Follow that token's pointer to its `physical_host`.

In our simplified 0–99 ring with 2 servers and 2 vnodes each, `A` owns tokens at `10` and `65` while `B` owns tokens at `30` and `85`. Key `k = 50` walks clockwise to `A:1 (65)` and routes to physical Server `A`.

![[Excalidraw/Consistent Hashing - Virtual Nodes.excalidraw|700]]

### Why more virtual nodes flatten load skew

Think of splitting a pizza among 3 friends: if each friend gets only 1 random cut, one person easily ends up with half the pie. If you cut the pizza into 300 thin slices and deal 100 slices randomly to each person, the large slices and tiny slices cancel out and everyone gets close to one third.

This exact intuition was proposed in [Karger et al. (STOC 1997) — Consistent Hashing and Random Trees](https://www.cs.princeton.edu/courses/archive/fall09/cos518/papers/chash.pdf) (each server simulates $\Theta(\log N)$ or more random points on the circle) and turned into a practical storage primitive in the [Amazon Dynamo paper (DeCandia et al., SOSP 2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf).

For $N$ servers each owning $V$ independent random tokens, each server's expected ring share is $1/N$, and the relative standard deviation (standard deviation divided by the mean) shrinks roughly as $1/\sqrt{V}$:

$$
\frac{\sigma}{\mu} \approx \frac{1}{\sqrt{V}}
$$

Here is how spread tightens as $V$ increases:

- **1 token per server ($V = 1$):**

  $$
  \frac{\sigma}{\mu} \approx \frac{1}{\sqrt{1}} = 100\%
  $$

- **100 tokens per server ($V = 100$):**

  $$
  \frac{\sigma}{\mu} \approx \frac{1}{\sqrt{100}} = 10\%
  $$

- **200 tokens per server ($V = 200$):**

  $$
  \frac{\sigma}{\mu} \approx \frac{1}{\sqrt{200}} \approx 7.1\%
  $$

[Tom White — Consistent Hashing (2007)](https://tom-e-white.com/2007/11/consistent-hashing.html) confirmed this experimentally: increasing vnode replicas to **100–200 per physical server** brings key-count standard deviation down to roughly **5%–10% of the mean**, eliminating severe skew even in small clusters.

### Four operational benefits

- **Even key distribution:** Every server owns a mix of small and medium ring intervals, so total keys per machine stay balanced across small and large clusters alike.
- **Heterogeneous hardware weighting:** A machine with $2\times$ RAM or NVMe capacity can be assigned $2\times$ as many virtual tokens so it stores and serves proportionally more keys (Section 4.2 of the [Amazon Dynamo paper (DeCandia et al., SOSP 2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)).
- **Smooth failover:** If Server `B` crashes, its $V$ small arcs sit before many different surviving hosts, spreading recovery traffic evenly across the whole cluster instead of overwhelming one neighbour.
- **Parallel rebalancing and bootstrapping:** When a new physical node joins, it takes small token slices from many peers and streams data from all of them in parallel rather than saturating a single neighbour ([Apache Cassandra Documentation — Dynamo Architecture & Virtual Nodes](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html)).

### Choosing the number of virtual nodes (the tradeoff)

More virtual nodes are not strictly free — picking $V$ balances **key skew** against **operational overhead and outage blast radius**:

- **Too few random vnodes ($V = 1$–$4$ random):** High key/storage imbalance across servers; uneven capacity utilization.
- **Too many vnodes ($V = 256+$):**
  1. **Larger ring metadata and gossip overhead:** Every router and node must store and gossip $T = N \cdot V$ token entries (e.g., 1,000 servers $\times$ 256 vnodes = 256,000 tokens).
  2. **Higher multi-node outage blast radius (availability paradox):** When every server shares tiny token arcs with dozens of different peer combinations, losing any two or three physical machines is much more likely to hit at least one shared replica slice and cause partial quorum unavailability — analyzed in [The Last Pickle — The Impacts of Changing the Number of VNodes in Apache Cassandra (2021)](https://thelastpickle.com/blog/2021/01/29/impacts-of-changing-the-number-of-vnodes-in-apache-cassandra.html).
  3. **Slower repairs and range scans:** Anti-entropy Merkle-tree repairs and analytics range scans have to iterate over many tiny fragmented token intervals.
- **Modern production tuning:** Older Cassandra clusters defaulted to `256` random tokens per node, whereas modern clusters reduce `num_tokens` to **`4`–`16`** and replace purely random token placement with smart allocation (`allocate_tokens_for_keyspace`) to keep skew low without blowing up availability risk ([The Last Pickle — Even Token Distribution in Cassandra (2019)](https://thelastpickle.com/blog/2019/02/21/how-to-set-up-a-cluster-with-even-token-distribution.html)).

| Strategy | Key balance | Failover spread | Repair & metadata overhead | Multi-node outage blast radius |
|---|---|---|---|---|
| Single token (`V = 1`) | Poor | Hits 1 neighbour | Lowest | Lowest |
| High random vnodes (`V = 100–256`) | Very even | Spread cluster-wide | High | High |
| Low smart-allocated vnodes (`V = 4–16`) | Even | Spread well | Low | Low |

### Replication and hot-key boundaries

Two practical caveats remain even with well-tuned vnodes:

- **Replication requires distinct physical hosts:** To store $R = 3$ replicas of a key, walk clockwise and pick the first 3 **distinct physical servers** (and distinct racks/AZs in multi-rack deployments), skipping consecutive virtual tokens that map back to a host already selected (Section 4.3 of the [Amazon Dynamo paper (DeCandia et al., SOSP 2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)).
- **Balanced tokens do not balance hot keys:** Virtual nodes smooth **key count** under uniform hashing, not **request rate** when one key goes viral. Beyond client-side caching or key salting, systems facing heavy traffic skew use extensions like [Google Research — Consistent Hashing with Bounded Loads (2017)](https://research.google/blog/consistent-hashing-with-bounded-loads/), which caps each server's load at a small multiple of the average and overflows excess requests clockwise (used in Google Cloud Pub/Sub and adopted by Vimeo in HAProxy).

## Three Common Traps (and Operational Boundaries)

1. **"Consistent" ≠ strong data consistency:** Consistent hashing only means stable routing when servers join or leave. It does not copy lost data on a crash or guarantee read/write consistency; caches refill misses from the source while durable stores need explicit replication, quorum, and recovery policies (see [[System_Design - HLD/Key-Value Store|Key-Value Store]] and Section 4.3 of the [Amazon Dynamo paper (DeCandia et al., SOSP 2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)).
2. **All routers must share identical ring configuration:** Every routing node must agree on cluster membership, the hash function (e.g., MurmurHash3 or MD5), and key encoding; otherwise two routers send the same key to different hosts ([Stanford CS168 Lecture 1: Consistent Hashing](https://theory.stanford.edu/~tim/s16/l/l1.pdf)).
3. **One viral key still hits one server:** Regardless of whether you configure $V = 1$ or $V = 200$, a single hot key hashes to a single ring point and lands on one primary owner unless mitigated with local caching, read replicas, request coalescing, key salting (`key#1`, `key#2`), or [Google Research — Consistent Hashing with Bounded Loads (2017)](https://research.google/blog/consistent-hashing-with-bounded-loads/).

For search serving, consistent hashing can route product IDs to metadata-cache owners. It does not determine relevance ranking or whether a query must fan out across index shards. Connect this distinction to [[Search Caching]] and [[Database Sharding]].

> [!question] How do vector databases scale search and handle hot shards?
> See [[System_Design - HLD/Vector Search Scaling|Vector Search Scaling]] for an infographic and worked examples connecting consistent hashing, HNSW, exact KNN, query fan-out, and hot-spot handling.

## Revision exercise

Using the original A:10, B:40, C:80 ring, add E at 95. Where do keys at 90 and 5 go? If E fails with no replica, can the ring recover a value stored only on E?

> [!example]- Check your answer
> Position 90 moves from A to E; position 5 stays on A. Removing E sends position 90 back to A, but routing alone cannot restore the lost value. A cache may reload it from the source; durable storage requires another recovery mechanism.

## References & Useful Links

- [Stanford CS168 Lecture 1: Consistent Hashing](https://theory.stanford.edu/~tim/s16/l/l1.pdf) — Modulo routing failure, clockwise ring ownership, membership changes, and $O(\log T)$ binary-search successor lookup.
- [Karger et al. (STOC 1997) — Consistent Hashing and Random Trees](https://www.cs.princeton.edu/courses/archive/fall09/cos518/papers/chash.pdf) — Original paper introducing consistent hashing and mapping each cache to multiple ring points.
- [Amazon Dynamo paper (DeCandia et al., SOSP 2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) — Sections 4.2–4.3 explain virtual nodes, heterogeneous hardware weighting, smooth failover, and replication on $N$ distinct physical hosts.
- [Tom White — Consistent Hashing (2007)](https://tom-e-white.com/2007/11/consistent-hashing.html) — Empirical standard-deviation analysis showing 100–200 virtual nodes reduce key skew to roughly 5%–10% of the mean.
- [Apache Cassandra Documentation — Dynamo Architecture & Virtual Nodes](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html) — Official documentation of tokens, endpoints, host IDs, virtual nodes (`vnodes`), and parallel peer streaming during bootstrapping.
- [The Last Pickle — The Impacts of Changing the Number of VNodes in Apache Cassandra (2021)](https://thelastpickle.com/blog/2021/01/29/impacts-of-changing-the-number-of-vnodes-in-apache-cassandra.html) — Why very high vnode counts (e.g., 256) increase multi-node outage blast radius and slow repairs and range scans.
- [The Last Pickle — Even Token Distribution in Cassandra (2019)](https://thelastpickle.com/blog/2019/02/21/how-to-set-up-a-cluster-with-even-token-distribution.html) — Modern tuning guidance for `num_tokens: 4`–`16` with smart token allocation (`allocate_tokens_for_keyspace`).
- [Google Research — Consistent Hashing with Bounded Loads (2017)](https://research.google/blog/consistent-hashing-with-bounded-loads/) — Extending consistent hashing with strict per-server load bounds for skewed traffic (Google Cloud Pub/Sub and Vimeo/HAProxy).
