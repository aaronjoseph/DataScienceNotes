---
tags:
  - system-design
  - hld
  - backend
  - distributed-systems
---

## Problem Statement

Design a **distributed API rate limiter** that controls how many requests a client (identified by API key, user ID, IP address, or tenant) can send to backend services within a given time window. The limiter must protect downstream services from traffic spikes, abuse, and noisy neighbors while adding minimal latency to legitimate requests.

## Requirements

### Functional

- **Flexible scoping:** enforce quotas by user ID, IP address, API key, endpoint path, HTTP method, or weighted request cost.
- **Configurable algorithms & tiers:** support different rate-limiting algorithms and quotas per subscription tier (e.g., Free vs. Enterprise).
- **Clear client feedback:** return standard HTTP `429 Too Many Requests` responses with `Retry-After` and rate-limit headers.[^rfc6585][^rfc9110]
- **Dynamic rule updates:** allow operators to change quotas or block abusive clients within seconds without restarting gateways.

### Non-Functional

- **Ultra-low latency overhead:** keep rate-limit checks under $1\text{--}3\text{ ms}$ p99 so they do not dominate request [[Tail Latency]].
- **High availability & explicit failure policy:** clearly define fail-open vs. fail-closed behavior when the state store is unreachable.
- **Distributed accuracy:** prevent race conditions when dozens of stateless API gateway instances check the same key concurrently.
- **Memory efficiency:** support tens of millions of active keys without unbounded memory growth.

## Placement: Where Should the Rate Limiter Live?

| Placement | Pros | Cons | Best Fit |
|---|---|---|---|
| **Client-side** | Zero server overhead; reduces wasted network traffic | Untrustworthy and trivially bypassed by malicious or buggy clients | Polite SDK backoff only, never security enforcement |
| **API Gateway / Edge Proxy** | Centralized enforcement, uniform headers, shields all backend services before auth/compute | Harder to inspect deep business-logic attributes (e.g., payload cost or internal user tier) | Global IP, API key, route-level, and DDoS throttling |
| **Application Middleware / Sidecar** | Full access to authenticated user context, database tier, and operation cost | Duplicated enforcement across languages/services unless deployed as a uniform sidecar | Fine-grained business quotas (e.g., expensive search or report exports) |

In production, most architectures run a **two-layer design**: coarse IP and API-key limits at the **API Gateway** to drop abusive traffic early, paired with optional **service middleware** for domain-specific weighted quotas.

## High-Level Architecture

```mermaid
flowchart LR
    Client["Clients (Web / Mobile / API)"] --> LB["Load Balancer"]
    LB --> GW["API Gateway + Rate Limiter Middleware"]
    GW -->|"Check & decrement (Lua)"| Redis[("Redis Cluster (Sharded State)")]
    GW -->|"Read local rule cache"| RuleCache["In-Memory Rule Cache"]
    ConfigDB[("Rules Config Store (etcd / SQL)")] -->|"Pub/Sub push or poll"| RuleCache
    GW -->|"Allowed"| Backend["Upstream Microservices"]
    GW -->|"Rejected (HTTP 429)"| Client
```

- **API Gateway** intercepts requests, looks up matching quota rules in its **local in-memory rule cache** (zero DB hits on the hot path), and executes an atomic check against **Redis Cluster**.
- **Redis Cluster** stores counter/bucket state sharded across nodes using hash slots (analogous to [[System_Design - HLD/Consistent Hashing|Consistent Hashing]]).
- **Config Store** holds versioned rate-limit rules and broadcasts updates to gateways asynchronously.

## Deep Dive: The 5 Rate-Limiting Algorithms

Every rate-limiting algorithm trades off **memory per key**, **burst tolerance**, **boundary accuracy**, and **output smoothness**.

### 1. Token Bucket

A bucket holds up to $B$ tokens (burst capacity) and refills continuously at a constant rate $r$ tokens per second. Each incoming request consumes $1$ token (or $w$ tokens for weighted endpoints). If the bucket has enough tokens, the request passes; otherwise it is rejected.

- **State stored per key:** `(tokens, last_refill_ts)` — $O(1)$ memory ($\approx 16\text{--}32\text{ bytes}$).
- **Refill formula** at current timestamp $t$:

$$
\text{tokens}(t) = \min\Big(B,\; \text{tokens}(t_{\text{prev}}) + (t - t_{\text{prev}}) \cdot r\Big)
$$

- **Strength:** Permits short, legitimate traffic bursts up to $B$ while capping the long-term average rate at $r$. Easy to extend to weighted costs (e.g., bulk export costs 10 tokens).
- **Weakness:** Tuning both $B$ and $r$ requires understanding downstream burst tolerance.

### 2. Leaky Bucket

Requests enter a bounded queue (bucket) of capacity $B$ and drain out at a fixed constant rate $r$. If the queue is full, new arrivals are dropped. (A metering variant known as **GCRA** — Generic Cell Rate Algorithm — tracks a virtual theoretical arrival time instead of a physical queue, achieving $O(1)$ state.)

- **State stored per key:** FIFO queue of up to $B$ requests (shaping mode) or single `tat` timestamp (GCRA metering mode).
- **Strength:** Smooths spiky traffic into a perfectly steady outflow rate, protecting fragile downstream databases or third-party APIs with strict per-second ceilings.
- **Weakness:** Queueing mode introduces queueing delay for bursty legitimate traffic and can stall recent requests behind older queued ones.

### 3. Fixed Window Counter

Time is divided into fixed aligned windows of size $W$ (for example, `12:00:00–12:00:59`). Each request increments a counter keyed by `(client_id, window_id)`. Requests are rejected once the counter reaches limit $L$.

- **State stored per key:** single integer counter with TTL $W$ — $O(1)$ memory.
- **Strength:** Trivial to implement with `INCR` + `EXPIRE`.
- **Weakness (Boundary Burst Edge Case):** A client can send $L$ requests at the very end of window $k$ and another $L$ requests at the very start of window $k+1$, pushing $2L$ requests through in a tiny interval spanning the boundary.

### 4. Sliding Window Log

Store the exact timestamp of every accepted request for a key in a sorted set (for example, a Redis `ZSET`). On each arrival at time $t$, evict all timestamps older than $t - W$; if the remaining cardinality is strictly less than $L$, insert $t$ and allow the request.

- **State stored per key:** up to $L$ timestamps — $O(L)$ memory.
- **Strength:** Eliminates the boundary-burst problem completely; enforces the exact limit over every rolling window $[t - W, t]$.
- **Weakness:** High memory footprint and $O(\log L)$ Redis work per request when $L$ is large (e.g., $10{,}000$ requests per minute per tenant).

### 5. Sliding Window Counter

A hybrid approximation that keeps only two fixed-window counters — the **previous window** count $C_{\text{prev}}$ and the **current window** count $C_{\text{curr}}$ — and computes a weighted estimate of requests in the rolling window ending at elapsed offset $e \in [0, W)$ inside the current window:

$$
\hat{C} = C_{\text{prev}} \cdot \frac{W - e}{W} + C_{\text{curr}}
$$

- **State stored per key:** two integers — $O(1)$ memory.
- **Strength:** Smooths out boundary spikes nearly as well as Sliding Window Log while keeping $O(1)$ memory like Fixed Window.
- **Weakness:** Approximate — it assumes requests in the previous window were uniformly distributed, though empirical error is typically tiny for high-volume traffic.

### Algorithm Comparison & Selection Guide

| Algorithm | Memory / Key | Allows Bursts? | Boundary Accuracy | Traffic Smoothing | Best Use Case |
|---|---|---|---|---|---|
| **Token Bucket** | $O(1)$ | Yes (up to $B$) | Exact refill rate | No (allows bursts) | General public APIs, bursty user traffic, weighted endpoints |
| **Leaky Bucket** | $O(B)$ queue or $O(1)$ GCRA | No (smooths bursts) | Exact outflow rate | Yes (strictly smooth) | Protecting rate-sensitive downstreams, webhook dispatchers |
| **Fixed Window Counter** | $O(1)$ | Yes (up to $2\times$ at edges) | Poor (edge spikes) | No | Coarse internal quotas, low-stakes analytics limits |
| **Sliding Window Log** | $O(L)$ | Only within rolling $W$ | Exact | No | Strict low-volume limits (OTP, login, password reset) |
| **Sliding Window Counter** | $O(1)$ | Mildly bounded | High (weighted approx.) | Moderate | High-scale distributed API gateways needing low memory and low edge bursts |

```mermaid
flowchart TD
    Start["Select Rate-Limiting Algorithm"] --> Q1{"Must smooth bursts into constant outflow?"}
    Q1 -->|"Yes"| LB["Leaky Bucket / GCRA"]
    Q1 -->|"No"| Q2{"Allow controlled short bursts or weighted costs?"}
    Q2 -->|"Yes"| TB["Token Bucket"]
    Q2 -->|"No"| Q3{"Need exact rolling-window enforcement with small L?"}
    Q3 -->|"Yes"| SWL["Sliding Window Log"]
    Q3 -->|"No"| Q4{"Can tolerate 2x spikes at window edges?"}
    Q4 -->|"Yes"| FWC["Fixed Window Counter"]
    Q4 -->|"No"| SWC["Sliding Window Counter"]
```

## Worked Numerical Example: Boundary Burst Comparison

**Inputs:** Quota limit $L = 10$ requests per minute ($W = 60\text{ s}$). A client sends **8 requests** at $t = 55\text{ s}$ (near the end of Window 1: $[0\text{ s}, 60\text{ s})$), then sends **5 more requests** at $t = 65\text{ s}$ (5 seconds into Window 2: $[60\text{ s}, 120\text{ s})$). All 13 requests occur inside a 10-second span.

**Step 1: Fixed Window Counter at $t = 65\text{ s}$.**

Window 1 counter was $8 \le 10$ (all 8 allowed). Window 2 starts fresh at $0$:

$$
C_{\text{win2}} = 0 + 5 = 5 \le 10 \implies \text{all 5 allowed}
$$

Fixed Window allows **13 requests in 10 seconds** ($1.3\times$ the limit; up to $20$ in the worst case if 10 arrived at $t=59\text{ s}$ and 10 at $t=60\text{ s}$).

**Step 2: Sliding Window Log at $t = 65\text{ s}$.**

The rolling window is $[5\text{ s}, 65\text{ s}]$. All 8 timestamps from $t = 55\text{ s}$ are still inside the window, so only $10 - 8 = 2$ slots remain:

$$
\text{Allowed at } t = 65\text{ s}: \; 10 - 8 = 2 \text{ requests (requests 3, 4, 5 rejected)}
$$

Total accepted in $[5\text{ s}, 65\text{ s}]$ is exactly $10$, completely blocking the boundary burst.

**Step 3: Sliding Window Counter at $t = 65\text{ s}$.**

Here $C_{\text{prev}} = 8$ and elapsed time in Window 2 is $e = 5\text{ s}$, giving the previous-window overlap weight:

$$
w = \frac{60 - 5}{60} = \frac{55}{60} \approx 0.917
$$

Before the 1st request at $t = 65\text{ s}$ ($C_{\text{curr}} = 0$):

$$
\hat{C}_1 = 8 \times \frac{55}{60} + 0 \approx 7.33 < 10 \implies \text{allow } (C_{\text{curr}} \to 1)
$$

After allowing requests 1 and 2 ($C_{\text{curr}} = 2$), check request 3:

$$
\hat{C}_3 = 8 \times \frac{55}{60} + 2 \approx 9.33 < 10 \implies \text{allow } (C_{\text{curr}} \to 3)
$$

Check request 4 ($C_{\text{curr}} = 3$):

$$
\hat{C}_4 = 8 \times \frac{55}{60} + 3 \approx 10.33 \ge 10 \implies \text{reject requests 4 and 5}
$$

Sliding Window Counter admits 3 requests instead of 2 (11 total across the 10-second burst instead of 13) while using only two integers per key instead of a full timestamp log.

**Step 4: Token Bucket refill check.**

Suppose $B = 10$ tokens and $r = 10/60 \approx 0.167\text{ tokens/s}$. Starting full at $t = 55\text{ s}$, the 8 requests leave $2$ tokens. By $t = 65\text{ s}$ ($\Delta t = 10\text{ s}$):

$$
\text{tokens}(65) = \min\left(10,\; 2 + 10 \times \frac{10}{60}\right) \approx 3.67 \text{ tokens}
$$

The bucket admits 3 of the 5 requests (leaving $0.67$ tokens) and rejects requests 4 and 5 with a computed `Retry-After`:

$$
\text{retry\_after} = \left\lceil \frac{1 - 0.67}{10/60} \right\rceil = \lceil 2.0\text{ s} \rceil = 2\text{ s}
$$

## Distributed Rate Limiting with Redis & Atomic Lua Scripts

When multiple stateless API gateway replicas enforce limits against a shared Redis store, naive multi-step commands suffer from **Time-of-Check to Time-of-Use (TOCTOU) race conditions**.[^redis-rl]

```mermaid
sequenceDiagram
    participant GW1 as Gateway A
    participant GW2 as Gateway B
    participant R as Redis Cluster

    Note over GW1,R: Broken non-atomic pattern (race condition)
    par Concurrent requests
        GW1->>R: GET user:42 (returns 9)
        GW2->>R: GET user:42 (returns 9)
    end
    GW1->>R: INCR user:42 (becomes 10 -> Allow)
    GW2->>R: INCR user:42 (becomes 11 -> Allow! Limit breached)

    Note over GW1,R: Fixed atomic Lua script (EVALSHA)
    GW1->>R: EVALSHA token_bucket(user:42)
    R-->>GW1: Allowed (remaining = 0)
    GW2->>R: EVALSHA token_bucket(user:42)
    R-->>GW2: Rejected (429, retry_after = 2)
```

Because Redis executes each Lua script atomically on its single command thread, no other client command can interleave between reading state, calculating refill/window weights, checking the limit, and updating state.[^redis-lua]

### Atomic Token Bucket Lua Sketch

Illustrative Redis Lua script (not executed here). Using `redis.call('TIME')` avoids clock skew across gateway servers:

```lua
-- KEYS[1]: bucket key (e.g., "rl:tb:{user_42}")
-- ARGV[1]: capacity (B), ARGV[2]: refill_rate (tokens/sec)
-- ARGV[3]: cost (tokens), ARGV[4]: ttl_seconds
local key = KEYS[1]
local capacity = tonumber(ARGV[1])
local rate = tonumber(ARGV[2])
local cost = tonumber(ARGV[3])
local ttl = tonumber(ARGV[4])

local t = redis.call("TIME")
local now = tonumber(t[1]) + (tonumber(t[2]) / 1000000)

local data = redis.call("HMGET", key, "tokens", "ts")
local tokens = tonumber(data[1]) or capacity
local last_ts = tonumber(data[2]) or now

local elapsed = math.max(0, now - last_ts)
tokens = math.min(capacity, tokens + elapsed * rate)

if tokens >= cost then
    tokens = tokens - cost
    redis.call("HSET", key, "tokens", tokens, "ts", now)
    redis.call("EXPIRE", key, ttl)
    return {1, math.floor(tokens), 0}
else
    local retry_after = math.ceil((cost - tokens) / rate)
    redis.call("HSET", key, "tokens", tokens, "ts", now)
    redis.call("EXPIRE", key, ttl)
    return {0, 0, retry_after}
end
```

### Atomic Sliding Window Log Sketch (Sorted Set)

For strict low-volume endpoints (e.g., login or OTP), a Lua script wraps a Redis `ZSET` where member = unique `request_id` and score = millisecond timestamp:

1. `ZREMRANGEBYSCORE key 0 (now - window_ms)` to evict expired timestamps.
2. `ZCARD key` to count requests inside the rolling window.
3. If `count < limit`, run `ZADD key now request_id`, `PEXPIRE key window_ms`, and return `allowed = 1`; otherwise compute `retry_after` from the oldest member's score via `ZRANGE key 0 0 WITHSCORES`.

## Multi-Region Synchronization Trade-Offs

Enforcing a single global quota across geographically distributed regions (e.g., US-East, EU-West, AP-South) hits a classic [[CAP Theorem]] and [[Latency vs Throughput]] trade-off:

| Strategy | Added Latency | Global Accuracy | Failure Behavior | When to Use |
|---|---|---|---|---|
| **Global central Redis** | High ($50\text{--}150\text{ ms}$ WAN RTT) | Exact | Cross-region link outage breaks checks | Almost never on hot API paths |
| **Sticky region routing** | Low ($< 2\text{ ms}$ local Redis) | Exact while user stays in home region | Region failover resets/lags counters briefly | Best default when users/tenants have a home region |
| **Local quota splitting** | Low ($< 2\text{ ms}$) | Never exceeds global cap, may under-utilize skewed regions | Fully independent per region | Predictable regional traffic splits or strict legal caps |
| **Local + async eventual sync** | Low ($< 2\text{ ms}$) | Slight temporary overshoot during sync lag ($100\text{--}500\text{ ms}$) | Regions continue enforcing local estimates | Global multi-region API keys hitting multiple POPs concurrently |

In the **local + async sync** pattern, each region increments local Redis counters and periodically broadcasts delta counts (CRDT-style grow-only counters per window) to peer regions. A client hammering two regions simultaneously may exceed its quota briefly during the sync interval, which is an acceptable trade-off for keeping p99 latency under $2\text{ ms}$.

## Failure Policy, HTTP Headers & Dynamic Rule Reload

### Fail-Open vs. Fail-Closed

When the Redis cluster times out or suffers a partition, gateways must follow an explicit per-route policy:

```mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> RedisTimeout: Latency > timeout budget
    RedisTimeout --> FailOpen: Standard read API (allow traffic)
    RedisTimeout --> LocalFallback: Degraded mode (in-memory per-node cap)
    RedisTimeout --> FailClosed: Auth / payment / OTP (return 503 or 429)
    FailOpen --> Healthy: Circuit breaker half-open succeeds
    LocalFallback --> Healthy: Circuit breaker half-open succeeds
    FailClosed --> Healthy: Circuit breaker half-open succeeds
```

- **Fail-open:** Allow requests through if Redis is unavailable, protecting user-facing availability at the risk of brief unthrottled traffic. Preferable for general read APIs backed by autoscaling services.
- **Fail-closed:** Reject requests when quota state cannot be verified. Required for brute-force-sensitive endpoints (login, OTP verification, password reset) and costly external paid APIs.
- **Local in-memory fallback (recommended middle ground):** When Redis trips a circuit breaker, each gateway enforces a conservative local in-memory limit of $L / N_{\text{gateways}}$ until Redis recovers.

### Standard HTTP Response Headers

When rejecting a request, return `429 Too Many Requests` (RFC 6585) with `Retry-After` (RFC 9110) and standard informational headers so well-behaved clients back off cleanly (see [[Delivery Semantics and Idempotency]] for exponential backoff with jitter):[^rfc6585][^rfc9110]

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 2
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1735689612
```

### Dynamic Rule Reload

- Store rate-limit definitions in a versioned configuration store (e.g., etcd, ZooKeeper, or a relational database fronted by a config service).
- Gateways subscribe to change notifications (or poll version hashes every few seconds), validate the incoming rule bundle schema, compile route matchers, and atomically swap an immutable in-memory reference.
- If a bad rule payload arrives, gateways reject it and retain the last known-good snapshot while alerting operators.

## Limitations & Common Pitfalls

- **Hot-key contention in Redis:** A single viral tenant or a global unauthenticated IP (corporate NAT) routes all traffic to one Redis shard. Mitigate with local L1 token leasing (gateways pre-fetch batches of e.g. 50 tokens from Redis instead of calling Redis on every single request).
- **Missing key TTLs:** Forgetting `EXPIRE` inside Lua scripts leaks memory indefinitely for one-off IPs; always set a TTL at least equal to the refill or window duration.
- **Clock drift across gateways:** Passing gateway-local wall-clock timestamps into Redis causes inconsistent refill math when servers drift; read `TIME` directly on Redis or synchronize via NTP.
- **IP-only rate limiting collateral damage:** Shared NAT gateways, universities, and mobile carriers place thousands of legitimate users behind one IPv4 address. Prefer authenticated user/API-key limits over strict IP limits wherever possible.

> [!example]- Revision Exercise: Token Leasing Under High QPS
> A single high-volume API key has a quota of $50{,}000\text{ req/s}$ spread evenly across $10$ API gateways. Calling Redis on every request forces $50{,}000$ Lua evaluations per second onto a single Redis shard key.
>
> **Question:** How can you cut Redis calls on that hot key by $98\%$ while preserving quota accuracy?
>
> **Solution:**
> Use **batch token leasing** (local sub-buckets). Instead of requesting `cost = 1` token per HTTP request, each gateway requests a lease of $k = 50$ tokens from the central Redis Token Bucket whenever its local cache runs dry, with a short local TTL (e.g., $200\text{ ms}$).
>
> $$
> \text{Redis calls/s} = \frac{50{,}000}{50} = 1{,}000 \text{ calls/s} \quad (98\% \text{ reduction})
> $$
>
> The trade-off is that up to $10 \times 50 = 500$ tokens ($1\%$ of 1 second's quota) may sit temporarily reserved across gateway memories, which is negligible at $50{,}000\text{ req/s}$.

## Related Notes

- [[System_Design - HLD/Consistent Hashing|Consistent Hashing]] — sharding rate-limiter state across cache nodes without mass key remapping.
- [[Delivery Semantics and Idempotency]] — client retry policies, exponential backoff with jitter, and safe retries after `429`.
- [[Tail Latency]] — why single-millisecond middleware overhead and Redis timeouts must be tightly bounded.
- [[Latency vs Throughput]] — trade-offs between global consistency and regional latency.
- [[CAP Theorem]] — why multi-region rate limiters choose availability/low latency over global linearizability.
- [[System_Design - HLD/Web Application Scaling|Web Application Scaling]] — gateway tiering and horizontal scaling patterns.

## References & Useful Links

[^rfc6585]: [IETF RFC 6585: Additional HTTP Status Codes](https://datatracker.ietf.org/doc/html/rfc6585) — Section 4 defines the `429 Too Many Requests` status code for rate-limiting responses.
[^rfc9110]: [IETF RFC 9110: HTTP Semantics](https://datatracker.ietf.org/doc/html/rfc9110) — Specification of the `Retry-After` response header for guiding client backoff.
[^redis-rl]: [Redis Documentation: Rate Limiting Patterns](https://redis.io/docs/latest/develop/use-cases/rate-limiter/) — Distributed rate-limiter implementations in Redis and why check-then-act patterns require atomic execution.
[^redis-lua]: [Redis Documentation: Scripting with Lua (`EVAL`)](https://redis.io/docs/latest/develop/programmability/eval-intro/) — Atomic server-side execution of Lua scripts via `EVAL` and `EVALSHA`.
