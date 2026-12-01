---
tags:
  - system-design
  - hld
  - distributed-systems
  - databases
---

## Problem Statement

Design a scalable **social media home feed (news feed) system** where users follow other accounts, publish posts (text, images, video), and scroll through a continuously updating, paginated timeline of posts from accounts they follow. The system must remain fast under extreme read-to-write skew and gracefully handle celebrity accounts followed by tens of millions of users.

For the core algorithmic merge pattern in a single-machine interview setting, see [[LeetCode/Heap and Priority Queue/Design Twitter|Design Twitter]].

## Requirements

### Functional

- **Publish posts:** users create posts with text, links, and media attachments, and can delete posts.
- **Social graph management:** users follow, unfollow, mute, and block other accounts.
- **Home timeline:** retrieve a paginated feed of recent (chronological or ranked) posts from followed accounts.
- **User profile timeline:** retrieve a paginated list of posts authored by a specific user.

### Non-Functional

- **Heavily read-skewed:** feed reads outnumber post writes by roughly $100:1$.
- **Low read latency:** p99 home feed load under $200\text{ ms}$ (see [[Tail Latency]]).
- **High availability over strong consistency:** new posts appearing in followers' feeds within $1\text{--}5\text{ s}$ is acceptable (eventual consistency; see [[CAP Theorem]]), whereas the feed failing to load is not.
- **Celebrity resilience:** a single post by an account with $50\text{M}$ followers must not stall ingestion or spike feed latency.
- **Stable infinite scroll:** paginating while new posts arrive must never duplicate or silently skip posts.

## Capacity Estimation

Assume a large-scale social platform with the following inputs:

- Daily Active Users (DAU): $300 \times 10^6$
- Average feed reads per DAU per day: $20$
- Average new posts per day: $60 \times 10^6$ ($1$ post per $5$ DAU)
- Peak-to-average traffic multiplier: $3\times$
- Average follower count per user: $200$ (highly skewed — power-law distribution)
- Precomputed timeline cache depth per active user: $800$ post entries
- Cached entry size in Redis Sorted Set: $16\text{ bytes}$ (8-byte time-ordered `post_id` + 8-byte timestamp/score; actual overhead with Redis ZSET skiplist pointers is roughly $64\text{--}80\text{ bytes}$)

**Step 1: Read QPS (average and peak).**

$$
\text{QPS}_{\text{read,avg}} = \frac{300 \times 10^6 \times 20}{86{,}400\text{ s}} \approx 69{,}444 \text{ req/s}
$$

$$
\text{QPS}_{\text{read,peak}} = 3 \times 69{,}444 \approx 208{,}333 \text{ req/s}
$$

**Step 2: Write QPS (average and peak).**

$$
\text{QPS}_{\text{write,avg}} = \frac{60 \times 10^6}{86{,}400\text{ s}} \approx 694 \text{ posts/s}
$$

$$
\text{QPS}_{\text{write,peak}} = 3 \times 694 \approx 2{,}083 \text{ posts/s}
$$

This confirms a $100:1$ read-to-write ratio, making precomputation on the read path attractive — except when write amplification explodes.

**Step 3: Naive fan-out write amplification.**

$$
\text{FanOut}_{\text{avg}} = 694 \text{ posts/s} \times 200 \text{ followers} \approx 138{,}800 \text{ timeline writes/s}
$$

However, a single post by a celebrity with $30 \times 10^6$ followers injects $30\text{M}$ writes in one burst, overwhelming queues for minutes if handled naively.

**Step 4: Timeline ID cache footprint (storing IDs only, not full post text).**

Assuming $64\text{ bytes}$ effective memory per ZSET entry (including Redis structural overhead) for $100\text{M}$ recently active cached users:

$$
\text{RAM}_{\text{timelines}} = 100 \times 10^6 \times 800 \times 64\text{ bytes} \approx 5.12\text{ TB}
$$

Storing only post IDs instead of full $1\text{ KB}$ post payloads cuts cache RAM by over $15\times$ and fits across roughly $80\text{--}100$ memory-optimized Redis shards.

## Social Graph Storage & Sharding

The follow graph is a directed graph where an edge `(follower_id -> followee_id)` must answer two opposite access patterns at high QPS:

1. **Outbound query (read path):** "Who does `user_X` follow?" (needed for pull-based feeds and celebrity merges).
2. **Inbound query (write path):** "Who follows `user_Y`?" (needed for push-based fan-out workers).

```mermaid
erDiagram
    USERS ||--o{ FOLLOWS_OUTBOUND : "follows"
    USERS ||--o{ FOLLOWS_INBOUND : "followed_by"
    USERS ||--o{ POSTS : "authors"

    USERS {
        bigint user_id PK
        varchar handle
        int follower_count
        boolean is_celebrity
    }
    FOLLOWS_OUTBOUND {
        bigint follower_id PK
        bigint followee_id PK
        timestamp created_at
    }
    FOLLOWS_INBOUND {
        bigint followee_id PK
        bigint follower_id PK
        timestamp created_at
    }
    POSTS {
        bigint post_id PK
        bigint author_id
        text body
        varchar media_url
        timestamp created_at
    }
```

- **Bidirectional adjacency lists & sharding:** A single table sharded by `follower_id` makes "Who follows `user_Y`?" a scatter-gather query across every shard. Instead, maintain **two sharded projections** (see [[Database Sharding]] and [[Database Indexing]]):
  - `follows_outbound` sharded by `follower_id` with composite key `(follower_id, followee_id)`.
  - `follows_inbound` sharded by `followee_id` with composite key `(followee_id, follower_id)`.
- **Synchronization:** Write the primary follow edge in `follows_outbound` alongside an outbox event published to [[Kafka]], which updates `follows_inbound`, increments `follower_count`, and invalidates cached adjacency lists (see [[Delivery Semantics and Idempotency]]).
- **Celebrity flag:** Store an `is_celebrity` flag (or evaluate dynamically against a hysteresis threshold, e.g., promote at $50{,}000$ followers, demote at $40{,}000$) so write-path workers check in $O(1)$ whether to fan out.

## Feed Generation: Push vs. Pull vs. Hybrid

| Strategy | Write Complexity | Read Complexity | Main Advantage | Primary Failure Mode |
|---|---|---|---|---|
| **Fan-Out on Write (Push)** | $O(F_{\text{followers}})$ | $O(1)$ cache slice | Instant feed reads from precomputed Redis timeline | Celebrity fan-out storms; wasted writes to dormant users |
| **Fan-Out on Read (Pull)** | $O(1)$ | $O(F_{\text{followees}} \log k)$ merge | Zero write amplification; no stale timelines on unfollow | Slow reads and high [[Tail Latency]] for users following thousands of accounts |
| **Hybrid (Push + Celebrity Pull)** | $O(F_{\text{active}})$ for normal users; $O(1)$ for celebrities | $O(1)$ timeline read + $O(C_{\text{celebs}})$ merge | Fast reads AND immune to celebrity write storms | Slightly more complex read-time merge logic |

### Write Path (Hybrid Fan-Out Architecture)

```mermaid
flowchart LR
    Author["Author Client"] --> API["Post Service"]
    API --> PostDB[("Posts DB (Sharded by post_id / author_id)")]
    API --> PostCache[("Author Post Cache (Redis)")]
    API --> Bus["Kafka (post_created topic)"]
    Bus --> Router{"Author follower_count >= 50k?"}
    Router -->|"Yes (Celebrity)"| Skip["Skip Fan-Out (Served via Pull at Read Time)"]
    Router -->|"No (Normal User)"| Workers["Fan-Out Worker Pool"]
    Workers --> Graph["Social Graph Service (Inbound Followers)"]
    Workers --> ActiveCheck{"Follower active in last 30d?"}
    ActiveCheck -->|"No (Dormant)"| Drop["Skip Cache Write"]
    ActiveCheck -->|"Yes"| Timelines[("Home Timeline Cache (Redis ZSETs)")]
```

- **Time-ordered IDs (Snowflake-style 64-bit IDs):** Generate globally unique, roughly time-sorted `post_id` values encoding `(timestamp_ms | shard_id | sequence)`. This provides a single monotonically increasing sort key and cursor anchor without relying on cross-node wall clocks.
- **Skip dormant users:** Never waste Redis RAM or fan-out IOPS updating timelines for accounts inactive for $> 30\text{ days}$. If a dormant user returns, backfill their timeline lazily on the first read.

### Read Path (Hybrid Merge, Ranking & Hydration)

```mermaid
sequenceDiagram
    participant User as Reader Client
    participant Feed as Feed Aggregator Service
    participant TL as Home Timeline Cache (Redis)
    participant Graph as Graph Cache (Followed Celebs)
    participant Celeb as Author Post Cache (Redis)
    participant Rank as Ranking Service
    participant Hydrate as Post & User Caches

    User->>Feed: GET /v1/feed?limit=20&cursor=eyJ...
    par Fetch precomputed normal-user feed
        Feed->>TL: ZREVRANGEBYSCORE tl:user_1 (cursor, -inf) LIMIT 40
        TL-->>Feed: Normal post_ids
    and Fetch followed celebrity posts
        Feed->>Graph: Get celebrity followees of user_1
        Graph-->>Feed: [celeb_A, celeb_B]
        Feed->>Celeb: Fetch recent post_ids older than cursor
        Celeb-->>Feed: Celebrity post_ids
    end
    Feed->>Feed: K-way merge, dedup & filter blocked/muted authors
    Feed->>Rank: Score & re-rank candidate post_ids (optional)
    Rank-->>Feed: Top 20 ordered post_ids
    Feed->>Hydrate: MGET post payloads, author profiles & engagement counts
    Hydrate-->>Feed: Hydrated post objects
    Feed-->>User: 200 OK (items + next_cursor + has_next_page)
```

Because an average user follows only a small number of celebrity accounts (typically $5\text{--}30$), pulling their recent post IDs from Redis in parallel and running a $k$-way merge with the precomputed timeline adds only a few milliseconds while eliminating millions of background writes.

## Pagination API Design: Cursor vs. Offset

Infinite-scroll feeds mutate continuously as new posts arrive and old ones are deleted. Choosing the wrong pagination scheme causes both user-visible bugs and database collapse.[^no-offset]

### Why Offset Pagination Breaks

An offset query such as `SELECT ... ORDER BY post_id DESC LIMIT 20 OFFSET 40` has two fatal flaws in a live feed:

1. **Duplicate and skipped items under live writes (worked trace):**
   - Suppose the timeline initially holds `[P10, P9, P8, P7, P6, P5]`.
   - Page 1 (`OFFSET 0, LIMIT 3`) returns `[P10, P9, P8]`.
   - Before Page 2 is requested, two new posts `P12, P11` arrive at the top: `[P12, P11, P10, P9, P8, P7, P6, P5]`.
   - Page 2 (`OFFSET 3, LIMIT 3`) returns `[P9, P8, P7]` — **`P9` and `P8` appear twice!**
   - Conversely, if `P10` and `P9` are deleted before Page 2, the timeline becomes `[P8, P7, P6, P5]`, and `OFFSET 3` returns `[P5]` — **`P7` and `P6` are silently skipped!**
2. **Linear scan degradation:** Relational databases cannot jump directly to offset $N$; `LIMIT 20 OFFSET 50000` forces the engine to read and discard $50{,}020$ index entries ($O(\text{offset} + \text{limit})$), degrading [[Latency vs Throughput|latency and CPU]] sharply on deep scrolls.[^no-offset]

### Cursor-Based (Keyset) Pagination

Instead of counting rows to skip, anchor each page to the last seen sort key (the **cursor**) and seek directly in the index or Redis Sorted Set:[^no-offset][^relay-spec]

```sql
-- Reverse-chronological keyset query using composite index (created_at DESC, post_id DESC)
SELECT post_id, author_id, body, created_at
FROM posts
WHERE (created_at, post_id) < (:cursor_created_at, :cursor_post_id)
ORDER BY created_at DESC, post_id DESC
LIMIT 21; -- fetch limit + 1 to compute has_next_page without COUNT(*)
```

With Snowflake-style monotonic `post_id` values, the predicate simplifies to `WHERE post_id < :cursor_post_id` in SQL or `ZREVRANGEBYSCORE tl:user_1 (cursor_score -inf LIMIT 0 21` in Redis.

```mermaid
flowchart LR
    subgraph OffsetDrift["Offset Pagination Under Live Inserts"]
        O1["Page 1 (OFFSET 0): P10, P9, P8"] --> O2["New posts P12, P11 inserted at top"]
        O2 --> O3["Page 2 (OFFSET 3): P9, P8, P7 (P9 & P8 duplicated!)"]
    end

    subgraph KeysetStable["Cursor / Keyset Pagination"]
        K1["Page 1: P10, P9, P8 (endCursor = P8)"] --> K2["New posts P12, P11 inserted at top"]
        K2 --> K3["Page 2 (post_id < P8): P7, P6, P5 (Zero duplicates or skips)"]
    end
```

| Dimension | Offset Pagination (`LIMIT`/`OFFSET`) | Cursor / Keyset Pagination |
|---|---|---|
| **Deep-page complexity** | $O(\text{offset} + \text{limit})$ full scan and discard | $O(\log N + \text{limit})$ direct B-Tree / ZSET seek |
| **Live inserts & deletes** | Causes duplicate or skipped posts | Stable boundary — immune to insertions above cursor |
| **Arbitrary page jump ("Page 7")** | Supported natively | Not supported (sequential next/prev only) |
| **API contract** | `?page=3&size=20` | Opaque base64 cursor (`?after=eyJ...&limit=20`), matching Relay Connection semantics (`edges`, `pageInfo.endCursor`, `hasNextPage`)[^relay-spec] |

**Tip for ranked (non-chronological) feeds:** When an ML ranker re-orders candidates dynamically, engagement scores shift every second, which would reshuffle pages even with score-based cursors. Solve this by caching the user's ranked list of $200\text{--}500$ `post_id` values in a short-lived **session feed snapshot** (TTL $10\text{--}15\text{ min}$) keyed by `session_id`, and encoding `(session_id, position)` inside the opaque cursor.

## Caching & Ranking Pipeline

- **Multi-tier caching ([[Search Caching]]):**
  - **CDN:** serves immutable images, thumbnails, and video segments at the edge.
  - **Home Timeline Cache (Redis ZSET):** stores only `(score, post_id)` per active user, capped at $800$ entries via `ZREMRANGEBYRANK`.
  - **Post & Profile Hydration Cache (Redis / Memcached):** stores serialized post objects and author metadata. Because a viral celebrity post is read by millions simultaneously, protect the single hot Redis shard with **replicated read shards** or a short-TTL **in-process L1 cache** ($1\text{--}5\text{ s}$) on Feed Aggregator nodes.
- **Two-stage ranking extension:**
  1. **Candidate generation:** pull ~200–500 candidate `post_id` values from the precomputed timeline, followed celebrities, and optional out-of-network recommendation indices.
  2. **Scoring & re-ranking:** fetch lightweight user/author/post features, score engagement probability (`like`, `reply`, `dwell`), and apply business rules (author diversity cap, freshness boost, mute/block filtering) before hydrating only the final page of 20 posts.

## Failure Modes & Edge Cases

- **Unfollow, mute, block, and post deletion:** Removing a deleted or blocked post asynchronously from millions of Redis timelines is slow and race-prone. Always apply **read-time filtering** during hydration: check the user's cached block/mute set and skip any `post_id` that returns tombstoned/deleted from the Post Cache. Privacy and block rules must be enforced synchronously at read time so blocked content never leaks.
- **Hot-key overload on viral posts:** When a post goes viral, millions of Feed Aggregators request the same `post_id` and increment its like/view counters concurrently. Serve reads from L1/replicated caches, and buffer write-heavy engagement counters in memory or [[Kafka]] before periodically flushing batched deltas to storage.
- **Celebrity threshold thrashing:** If an account fluctuates around $50{,}000$ followers, repeatedly toggling push vs. pull causes missing posts. Use a **hysteresis band** (switch to pull at $50{,}000$, revert to push only below $40{,}000$) and temporarily read from both sources during transitions.
- **Cold cache / returning dormant user:** On a timeline cache miss, fall back to a bounded pull query across the user's top recently active followees, populate the Redis ZSET asynchronously, and serve the first page immediately.

> [!example]- Revision Exercise: Designing an Opaque Cursor for a Hybrid Chronological Feed
> A user requests Page 1 of their chronological home feed (`limit = 20`). The hybrid merger combines 16 posts from their Redis timeline and 4 posts from followed celebrities. The 20th post returned has `created_at = 1735689000` and `post_id = 98765432101`.
>
> **Question:** What should `next_cursor` encode, and how does Page 2 use it across both data sources?
>
> **Solution:**
> Encode the composite key `{"ts": 1735689000, "id": 98765432101}` as an opaque URL-safe base64 token (optionally HMAC-signed so clients cannot tamper with internal fields). On Page 2, the Feed Aggregator decodes the cursor and queries **both** the user's precomputed Redis timeline (`ZREVRANGEBYSCORE ... (98765432101 -inf`) and each followed celebrity's author post cache strictly older than `post_id = 98765432101`, merges the two bounded candidate lists, and returns the next 20 posts with zero duplicates or gaps even if 100 new posts arrived while the user read Page 1.

## Related Notes

- [[LeetCode/Heap and Priority Queue/Design Twitter|Design Twitter]] — single-node $k$-way heap merge behind pull-based timeline assembly.
- [[Database Sharding]] — horizontal partitioning strategies for social graphs and posts.
- [[Database Indexing]] — composite B-Tree indexes that make keyset/cursor seeks $O(\log N)$.
- [[Search Caching]] — multi-tier caching, hot-key mitigation, and hydration caches.
- [[Kafka]] — decoupling post publication from asynchronous fan-out workers and graph projection updates.
- [[Delivery Semantics and Idempotency]] — outbox updates for bidirectional social graph edges.
- [[Tail Latency]] — why fan-out-on-read struggles when users follow thousands of accounts.
- [[System_Design - HLD/Rate Limiter|Rate Limiter]] — protecting post creation and follow endpoints from spam bursts.

## References & Useful Links

[^no-offset]: [Use The Index, Luke!: We Need Tool Support for Keyset Pagination (No Offset)](https://use-the-index-luke.com/no-offset) — Detailed SQL analysis of why `OFFSET` degrades linearly and how keyset (seek) pagination uses indexes for stable, constant-time paging.
[^relay-spec]: [Relay Documentation: GraphQL Cursor Connections Specification](https://relay.dev/graphql/connections.htm) — Standardized opaque cursor pagination contract (`edges`, `node`, `cursor`, `pageInfo`).
