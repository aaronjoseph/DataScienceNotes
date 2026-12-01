---
tags:
  - system-design
  - hld
  - backend
  - distributed-systems
---

## Interview Question

Design a **10–20 minute hyperlocal quick-commerce platform** (dark-store based instant grocery and essentials delivery) that survives sudden **5x–10x peak-hour traffic surges**—such as evening rush, unexpected rainstorms, or festival flash events—without cascading failures, inventory overselling, or checkout collapse.

Key follow-up questions addressed below:

1. How do dark-store locality and hot-zone sharding isolate blast radius when a localized weather surge hits one part of a city?
2. How do you isolate read-heavy catalog browsing from write-heavy checkout and inventory reservation?
3. How do you protect checkout and prevent overselling when thousands of shoppers compete for scarce dark-store SKUs?
4. What degrades first when load hits 10x baseline, and how do circuit breakers prevent tail-latency collapse?
5. How do dynamic delivery ETAs and surge pricing apply backpressure when *physical* dark-store capacity (pickers and riders) saturates?

## Requirements & Surge Capacity Math

**Functional**

- Map every shopper's GPS location to their serving **dark store** (hyperlocal micro-warehouse within ~2–3 km) and display only live stock available at that specific store.
- Reserve SKU quantities atomically at checkout with sub-second response times and zero overselling.
- Dispatch confirmed orders immediately to in-store pickers and nearby riders to meet a 10–20 minute delivery promise.
- Dynamically adjust delivery ETAs, delivery fees, or store availability when a dark store's physical fulfillment queue approaches saturation.

**Non-functional**

- **Surge resilience:** Absorb sudden 5x–10x traffic spikes (often arriving in under 60 seconds when rain starts) without database collapse or retry storms.
- **Bounded tail latency:** Keep browse/availability p99 under $150\text{ ms}$ and checkout reservation p99 under $500\text{ ms}$ during surges ([[Tail Latency]]).
- **Blast-radius isolation:** Saturation in one neighborhood's dark stores must never degrade unrelated zones or cities.
- **Graceful degradation:** Shed personalization, recommendations, and non-critical widgets before touching core cart and checkout paths.

### Capacity Math

**Assumptions:**

- $1{,}000$ dark stores across 20 cities, averaging $5{,}000$ active SKUs per dark store.
- Baseline platform traffic: $20{,}000\text{ reads/s}$ (browse, search, availability checks) and $500\text{ checkouts/s}$.
- Rainstorm/festival surge: $10\times$ read multiplier and $8\times$ checkout multiplier, with $40\%$ of checkout surge concentrated in the top $50$ hot dark stores.
- Each `(store_id, sku_id)` stock record occupies roughly $128\text{ bytes}$ in Redis (key, integer stock, overhead).

**Step 1: Platform-wide surge read and checkout throughput.**

$$
\text{Reads}_{\text{surge}} = 20{,}000 \times 10 = 200{,}000\text{ reads/s}
$$

$$
\text{Checkouts}_{\text{surge}} = 500 \times 8 = 4{,}000\text{ checkouts/s}
$$

**Step 2: Hot-zone concentration on the top 50 dark stores.**

$$
\text{Hot\_Store\_Checkouts}_{\text{avg}} = \frac{4{,}000 \times 0.40}{50} = 32\text{ checkouts/s per hot store}
$$

**Step 3: Total real-time inventory footprint across all dark stores.**

$$
\text{Total\_SKU\_Entries} = 1{,}000 \times 5{,}000 = 5{,}000{,}000\text{ entries}
$$

$$
\text{Inventory\_RAM} = 5{,}000{,}000 \times 128\text{ bytes} = 6.4 \times 10^{8}\text{ bytes} \approx 640\text{ MB}
$$

Two critical architectural insights emerge immediately from these numbers:

1. **All live inventory fits in RAM:** Roughly $640\text{ MB}$ (under $2\text{ GB}$ with 3x replication) holds the live stock of every SKU at every dark store in the country. Moving atomic stock checks into a sharded Redis cluster removes hot-row SQL lock contention entirely.
2. **Physical capacity saturates before software:** $32\text{ checkouts/s}$ at one dark store equals $1{,}920\text{ orders/minute}$—far beyond what 15–25 human pickers and 40–60 riders at a micro-warehouse can pack and deliver in 15 minutes. Software must therefore enforce *physical* admission control (waiting rooms, dynamic ETAs, store throttling) rather than blindly accepting orders the store cannot fulfill.

## High-Level Surge-Resilient Architecture

The platform separates the **Read Plane**, **Write Plane**, and **Surge Control Plane** so a surge in browsing or a slow recommendation service never starves checkout.

```mermaid
flowchart LR
    Client["Mobile and Web Apps"] --> CDN["CDN and Edge Cache (Static Catalog)"]
    Client --> GW["API Gateway (Rate Limiter and Load Shedder)"]

    GW --> ReadSvc["Catalog and Availability Service"]
    ReadSvc --> L1["L1 Local Cache (1-5s TTL)"]
    L1 --> L2["L2 Redis Cluster (Sharded by store_id)"]
    L2 --> ReadDB[("Catalog Read Replicas")]
    ReadSvc --> CB["Circuit Breaker"]
    CB --> Recs["Personalization and Recs Service"]

    GW --> Admit["Admission Control and Waiting Room"]
    Admit --> Checkout["Checkout Service"]
    Checkout --> RedisStock[("Redis Inventory Shards (Lua Atomic Holds)")]
    Checkout --> Kafka["Kafka (checkout-orders, key: store_id)"]
    Kafka --> OrderWorker["Order Persistence Workers"]
    OrderWorker --> OrderDB[("Sharded PostgreSQL (by zone_id)")]
    OrderWorker --> Picker["Dark-Store Picker and Dispatch"]

    Picker --> Monitor["Real-Time Store Load Monitor"]
    Monitor --> SurgeCtrl["Dynamic ETA and Surge Pricing Engine"]
    SurgeCtrl --> GW
    SurgeCtrl --> ReadSvc
```

## Dark-Store Locality and Hot-Zone Sharding

Unlike national e-commerce ([[System_Design - HLD/Order Management System|Order Management System]]) where any regional warehouse can fulfill an order, quick-commerce inventory is strictly local:

- **Geofence resolution:** On app launch, the user's `(lat, lng)` is mapped via an in-memory spatial grid (such as H3 hexagons or polygon lookup) to a primary `dark_store_id` and an optional nearby fallback `dark_store_id`. This mapping is cached on the client and attached as a routing header (`X-Dark-Store-Id`) on subsequent calls.
- **Zone and dark-store sharding ([[Database Sharding]]):** Partition Redis inventory shards, [[Kafka]] checkout partitions, and PostgreSQL order shards by `(city_zone_id, dark_store_id)`. All operations for one dark store stay local to a single shard.
- **Bulkhead blast-radius isolation:** When a sudden rainstorm spikes demand in one metro district, only the Redis slots, Kafka partitions, and worker pools owning those dark stores experience load. Other cities—and even adjacent dry zones—run at normal latency.
- **Pre-splitting hot zones:** Top-tier urban dark stores (known from historical evening-rush telemetry) are placed on dedicated high-memory Redis shards and separate worker pools ahead of predictable festival surges ([[Horizontal & Vertical Scaling]]).

## Read/Write Surge Isolation

During a rainstorm, 95%+ of incoming requests are users opening the app, refreshing homepages, and checking whether groceries are in stock. Isolating reads from writes prevents browsing traffic from exhausting checkout resources:

| Data Tier | Mutability | Serving Path | Staleness Tolerance |
|---|---|---|---|
| Product metadata (name, photo, weight) | Very low | CDN + edge cache | Hours (versioned URLs) |
| Dark-store catalog & pricing | Low–moderate | L1 in-process cache + L2 Redis ([[Search Caching]]) | 5–30 seconds |
| Live SKU in-stock badge | High | L1 short cache (1–2s) + L2 Redis inventory shard | 1–3 seconds (strictly re-checked at checkout) |
| Checkout & stock reservation | Critical write | Admission Control -> Redis Lua -> Kafka -> Sharded PostgreSQL | Zero (strict atomic decrement) |

- **Cache stampede defense:** Under a 10x read surge, an expiring hot key (such as a dark store's homepage catalog) can trigger thousands of simultaneous cache misses. Combine **jittered TTLs**, **request coalescing (singleflight)** so only one worker recomputes a missing key, and **stale-while-revalidate** so callers receive a slightly stale cached response rather than waiting on a slow origin query ([[Tail Latency]]).
- **Separate connection pools and compute fleets:** Read services query read replicas only and never share database connection pools or thread pools with Checkout and Order Workers ([[System_Design - HLD/Web Application Scaling|Web Application Scaling]]).

## Protecting Checkout and Inventory Under Flash Spikes

When hundreds of shoppers in the same dark store simultaneously click "Pay" for limited stock (milk, umbrellas, festival sweets), three layered defenses protect both accuracy and stability.

```mermaid
sequenceDiagram
    participant U as User App
    participant GW as Gateway and Rate Limiter
    participant WR as Waiting Room / Admission Control
    participant CS as Checkout Service
    participant R as Redis Inventory Shard (Lua)
    participant K as Kafka (store_id partition)
    participant W as Order Worker and PostgreSQL

    U->>GW: POST /checkout (store_id, cart, idempotency_key)
    GW->>GW: Per-user rate limit and priority check
    GW->>WR: Check store concurrency and picker backlog

    alt Dark Store Above Safe Admission Limit
        WR-->>U: 202 Queued (signed waiting-room token + ETA)
    else Admitted to Checkout
        WR->>CS: Forward checkout request
        CS->>R: EVALSHA reserve_cart.lua (atomic multi-SKU check)
        alt Insufficient Stock for Any SKU
            R-->>CS: ERR_OUT_OF_STOCK (failed_sku_ids)
            CS-->>U: 409 Conflict (suggest substitute SKU)
        else All SKUs Reserved (TTL 5m)
            R-->>CS: OK (reservation_id)
            CS->>K: Publish OrderAccepted (key=store_id)
            CS-->>U: 202 Order Processing (proceed to payment)
            K->>W: Consume at steady DB drain rate
            W->>W: Persist order and stock ledger in PostgreSQL
        end
    end
```

### Layer 1: Admission Control and Rate Limiting

- **Edge rate limiting ([[System_Design - HLD/Rate Limiter|Rate Limiter]]):** Token-bucket limits per user/device block automated scalpers and impatient double-taps before requests reach core services.
- **Priority-based load shedding:** Tag every request at the gateway with a criticality tier (Tier 0: checkout/payment; Tier 1: cart/active order tracking; Tier 2: search/catalog; Tier 3: recommendations/reviews/analytics). When CPU, memory, or queue depth crosses threshold, shed lower-priority tiers first so checkout capacity stays intact.[^aws-shed]

### Layer 2: Virtual Waiting Room and Queue-Based Load Leveling

- **Virtual waiting room:** When a dark store's active checkout rate or physical picker backlog exceeds safe bounds, excess shoppers enter a lightweight waiting room that issues a signed, time-bounded queue token and polls a static/CDN-backed status endpoint rather than retrying checkout directly.
- **Queue-based load leveling ([[Kafka]]):**[^azure-qll] Accepted reservations are published to [[Kafka]] partitioned by `dark_store_id`. Order Persistence Workers drain partitions at a steady, bounded rate matched to PostgreSQL's optimal write throughput ([[Latency vs Throughput]]), avoiding database connection exhaustion.
- **Bounded queue depth:** Never let queues grow without limit; if a checkout message waits longer than the reservation TTL (e.g., 5 minutes), drop stale work early rather than building an insurmountable backlog.[^aws-backlog]

### Layer 3: Pre-Computed Dark-Store Stock in Redis with Atomic Lua Decrements

Because a cart contains multiple SKUs from the *same* dark store, prefix all inventory keys with a Redis Cluster hash tag `{store:<dark_store_id>}` so every SKU for that store lives on the same Redis shard. A single `EVALSHA` Lua script executes atomically on Redis's single-threaded event loop in under 1 millisecond:[^redis-lua]

Illustrative Lua script (not executed here):

```lua
-- KEYS[1] = "inv:{store:42}" (Hash of sku_id -> available_qty)
-- KEYS[2] = "res:{store:42}:" .. reservation_id (idempotency & TTL marker)
-- ARGV    = [ttl_sec, sku_1, qty_1, sku_2, qty_2, ...]

if redis.call("EXISTS", KEYS[2]) == 1 then
  return {1, "ALREADY_RESERVED"}
end

local ttl = tonumber(ARGV[1])
-- Pass 1: Verify every requested SKU has sufficient stock
for i = 2, #ARGV, 2 do
  local sku = ARGV[i]
  local qty = tonumber(ARGV[i + 1])
  local avail = tonumber(redis.call("HGET", KEYS[1], sku) or "0")
  if avail < qty then
    return {0, sku}
  end
end

-- Pass 2: Deduct all SKUs atomically and record timed reservation
for i = 2, #ARGV, 2 do
  local sku = ARGV[i]
  local qty = tonumber(ARGV[i + 1])
  redis.call("HINCRBY", KEYS[1], sku, -qty)
  redis.call("HSET", KEYS[2], sku, qty)
end
redis.call("EXPIRE", KEYS[2], ttl)
return {1, "RESERVED"}
```

**Keeping Redis and PostgreSQL in sync:**

- **Normal path:** The Kafka Order Worker persists the confirmed order and inventory ledger movement into PostgreSQL. If payment fails or the 5-minute hold expires without confirmation, an idempotent compensation script restores the quantities in `inv:{store:<id>}` (only if the reservation marker has not already been rolled back).
- **Failover and drift reconciliation:** Redis asynchronous replication can lose a few milliseconds of writes on an abrupt primary failover. A background reconciler compares PostgreSQL's confirmed stock minus active holds against Redis every few minutes and corrects drift. For the rare edge case where a failover allows 1 extra unit to sell, the dark-store picker app offers an instant item substitution or automatic partial refund ([[System_Design - HLD/Order Management System|Order Management System]]).

## Graceful Degradation, Circuit Breakers, and Physical Backpressure

### Surge Degradation Ladder

Instead of failing catastrophically at 10x load, pre-define automated degradation levels triggered by gateway latency, error rates, and store backlog metrics:

```mermaid
flowchart TD
    L0["Level 0: Normal (1x-2x load) - Full personalization, 10m ETA, all features"] --> L1["Level 1: Elevated (3x-5x load) - Disable ML recs and banners, serve static top-sellers"]
    L1 --> L2["Level 2: Heavy Surge (6x-8x load) - Shed reviews and non-essential APIs, extend cache TTLs, apply surge fee and dynamic ETA"]
    L2 --> L3["Level 3: Extreme Surge (10x or Store Saturated) - Enable waiting room, raise min cart value, pause saturated dark store or route to fallback"]
```

### Circuit Breakers and Store Surge State

Wrap every non-critical downstream dependency (personalized ranking, cross-sell carousels, loyalty points preview, marketing promos) in a **Circuit Breaker**[^fowler-cb]:

```mermaid
stateDiagram-v2
    [*] --> CLOSED: normal traffic
    CLOSED --> OPEN: error rate or p99 exceeds threshold
    OPEN --> HALF_OPEN: cooldown window elapses
    HALF_OPEN --> CLOSED: probe requests succeed
    HALF_OPEN --> OPEN: probe requests fail
```

When the recommendation service's p99 jumps from $40\text{ ms}$ to $800\text{ ms}$ during a surge, the breaker trips to `OPEN` and immediately serves a pre-computed per-store popular-items list from L1 cache—protecting gateway worker threads and keeping overall page [[Tail Latency]] flat.

### Physical-World Backpressure: Dynamic ETAs and Surge Pricing

Software scaling alone cannot make a dark store pack orders faster than its human staff and rider fleet allow. Model each dark store's real-time estimated delivery time as a function of physical backlog:

**Inputs:** $Q_{\text{pick}}$ queued orders waiting to be packed, picker throughput $\mu_{\text{pick}}$ (orders/minute), $Q_{\text{dispatch}}$ packed orders waiting for riders, rider arrival/dispatch rate $\mu_{\text{ride}}$ (orders/minute), and median road travel time $T_{\text{drive}}$ (minutes, inflated during rain).

$$
\text{ETA}_{\text{store}} = \frac{Q_{\text{pick}}}{\mu_{\text{pick}}} + \frac{Q_{\text{dispatch}}}{\mu_{\text{ride}}} + T_{\text{drive}}
$$

**Worked Example:** During dry baseline hours, a dark store has $Q_{\text{pick}} = 6$, $\mu_{\text{pick}} = 3\text{ orders/min}$, $Q_{\text{dispatch}} = 4$, $\mu_{\text{ride}} = 2\text{ orders/min}$, and $T_{\text{drive}} = 7\text{ min}$.

**Step 1: Baseline ETA.**

$$
\text{ETA}_{\text{base}} = \frac{6}{3} + \frac{4}{2} + 7 = 2 + 2 + 7 = 11\text{ min}
$$

**Step 2: Rainstorm surge ($Q_{\text{pick}} = 36$, $Q_{\text{dispatch}} = 24$, rain halves rider availability to $\mu_{\text{ride}} = 1\text{ order/min}$ and slows roads to $T_{\text{drive}} = 14\text{ min}$).**

$$
\text{ETA}_{\text{rain}} = \frac{36}{3} + \frac{24}{1} + 14 = 12 + 24 + 14 = 50\text{ min}
$$

When $\text{ETA}_{\text{store}}$ crosses configured SLA thresholds (e.g., $25\text{ min}$ and $40\text{ min}$), the Surge Control Plane applies graduated physical backpressure:

1. **Truthful dynamic ETA:** Update storefront ETA immediately so customers are not promised 10 minutes and left angry.
2. **Economic demand shaping:** Activate surge delivery fee or higher minimum cart value (reducing small single-item orders that consume a full rider trip).
3. **Catalog trimming & store pause:** Temporarily hide slow-to-pack items (fresh produce requiring weighing), shift traffic to an adjacent fallback dark store if within range, or temporarily mark the store "High demand — reopening shortly" until $Q_{\text{pick}}$ drains below threshold.

## Scaling Patterns and Latency Tradeoffs

- **Pre-warming vs reactive autoscaling ([[Horizontal & Vertical Scaling]]):** Kubernetes HPA or VM autoscaling takes 2–5 minutes to launch pods, warm JIT/connections, and populate caches—too slow for a sudden cloudburst. Keep warm spare capacity on stateless gateways and checkout services, and pre-scale ahead of predictable evening (6–9 PM) and festival windows.
- **Utilization headroom ([[Latency vs Throughput]]):** By queueing theory, latency grows non-linearly as server utilization approaches $100\%$. Aim for steady-state peak utilization around $60\text{–}70\%$ on checkout workers and Redis shards so sudden micro-bursts do not push p99 latency off a cliff ([[Tail Latency]]).
- **Stateless edge, stateful sharded core ([[System_Design - HLD/Web Application Scaling|Web Application Scaling]]):** Keep API gateways, catalog aggregators, and checkout API servers completely stateless for fast horizontal scaling; concentrate state into small, hot-zone-partitioned Redis and PostgreSQL shards.

## Limitations & Common Pitfalls

- **Missing Redis hash tags in multi-SKU Lua scripts:** In Redis Cluster, if SKU keys for the same dark store hash to different slots, a multi-key Lua script fails with `CROSSSLOT`. Always colocate a store's inventory under `{store:<id>}` hash tags.
- **Over-relying on unbounded queues:** Pushing unlimited checkouts into Kafka without admission control creates stale backlogs where users wait 15 minutes only to have payment tokens expire ([[System_Design - HLD/Kafka Consumer Lag Debugging|Kafka Consumer Lag Debugging]]).[^aws-backlog]
- **Ignoring Redis-to-DB drift:** Treating Redis as the sole permanent ledger risks silent stock drift after crashes or partial failovers; PostgreSQL remains the durable system of record, reconciled periodically with Redis.
- **Scaling web servers while ignoring dark-store physics:** Auto-scaling checkout pods to accept $5{,}000\text{ orders/s}$ for stores that can physically pack $200\text{ orders/s}$ turns a software victory into a mass-cancellation customer disaster.
- **Client retry storms:** Aggressive mobile retries on `503` responses multiply a 5x surge into a 20x storm. Enforce client-side jittered exponential backoff and honor `Retry-After` headers ([[Delivery Semantics and Idempotency]]).

## Related Notes

- [[System_Design - HLD/Rate Limiter|Rate Limiter]] — token-bucket and sliding-window throttling at the API Gateway.
- [[Kafka]] — queue-based load leveling partitioned by `dark_store_id`.
- [[Search Caching]] — multi-tier caching, stampede prevention, and freshness tradeoffs for catalog reads.
- [[Horizontal & Vertical Scaling]] — pre-warming, stateless tier scaling, and scaling bottlenecks.
- [[System_Design - HLD/Web Application Scaling|Web Application Scaling]] — read/write separation, CDN offloading, and database replication patterns.
- [[Tail Latency]] — why circuit breakers, request coalescing, and bounded queues protect p99 latency.
- [[Latency vs Throughput]] — queueing saturation curves and why utilization headroom matters under spikes.
- [[Database Sharding]] — hot-zone and dark-store partitioning for blast-radius isolation.
- [[Delivery Semantics and Idempotency]] — idempotent checkout retries and jittered backoff to avoid retry storms.
- [[System_Design - HLD/Order Management System|Order Management System]] — durable checkout saga, payment ledger, and reconciliation behind the surge buffer.
- [[System_Design - HLD/Order State Orchestration and Live Tracking|Order State Orchestration and Live Tracking]] — post-checkout fulfillment orchestration and live rider tracking.
- [[System_Design - HLD/Kafka Consumer Lag Debugging|Kafka Consumer Lag Debugging]] — monitoring and draining checkout queue backlogs during spikes.

## References & Useful Links

[^aws-shed]: [Amazon Builders' Library: Using load shedding to avoid overload](https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/) — Prioritizing critical checkout traffic and shedding lower-priority requests before systems collapse.
[^aws-backlog]: [Amazon Builders' Library: Avoiding insurmountable queue backlogs](https://aws.amazon.com/builders-library/avoiding-insurmountable-queue-backlogs/) — Bounding queue wait times and rejecting work early to prevent congested retry spirals.
[^azure-qll]: [Microsoft Azure Architecture Center: Queue-Based Load Leveling pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling) — Decoupling bursty request producers from steady-rate downstream database writers via message queues.
[^redis-lua]: [Redis Documentation: Scripting with Lua](https://redis.io/docs/latest/develop/programmability/eval-script/) — Executing multi-key inventory checks and decrements atomically inside Redis via `EVALSHA`.
[^fowler-cb]: [Martin Fowler: Circuit Breaker](https://martinfowler.com/bliki/CircuitBreaker.html) — Failing fast when non-critical dependencies degrade to prevent cascading thread exhaustion.
