---
tags:
  - system-design
  - hld
  - backend
  - distributed-systems
---

## Interview Question

Design the **Order State Orchestration and Live Delivery Tracking** backend for a large-scale food-delivery platform.

The system consists of two tightly coupled halves:

1. **Order State Orchestration:** Drive every order reliably from placement through payment, restaurant preparation, courier assignment, pickup, and delivery—including safe recovery when a restaurant cancels an order *after* accepting it.
2. **Live Delivery Partner Tracking:** Ingest continuous GPS updates from hundreds of thousands of active couriers and stream live map coordinates to waiting customers with sub-second latency.

Key follow-up questions addressed below:

- What happens step by step when a restaurant accepts an order and later cannot fulfill it?
- How do you guarantee idempotent, strictly ordered state transitions under retries and concurrent actors?
- Why store orders in a relational database but live GPS coordinates in an in-memory geo store?
- How do you route real-time location updates to the exact WebSocket server holding a customer's persistent connection?

## Requirements & Capacity Estimation

**Functional**

- Orchestrate orders across four independent actors: Customer, Restaurant, Delivery Partner (Courier), and Payment Provider.
- Guarantee valid state transitions, safe cancellation compensations, and complete audit history.
- Ingest courier GPS pings every few seconds while on duty and stream live coordinates and ETAs to customers tracking an active order.
- Enforce privacy boundaries: stream courier location only while an order is actively assigned or en route, never before assignment or after delivery/cancellation.

**Non-functional**

- **Order state:** Strongly consistent, durable, zero lost transitions, exactly-once payment effect.
- **Live location:** High write throughput, low end-to-end delivery latency ($< 1\text{ s}$ p95), tolerant of occasional dropped GPS frames (the next ping self-heals the map pin).
- **Scale:** Handle dinner-rush concurrency cleanly across both REST order APIs and persistent [[WebSockets]].

### Capacity Math

**Assumptions:**

- $500{,}000$ concurrent active orders during dinner peak.
- Each assigned courier sends 1 GPS ping every $4\text{ seconds}$ (payload $\approx 120\text{ bytes}$).
- Average active order lasts $35\text{ minutes}$ ($2{,}100\text{ seconds}$) and undergoes $\approx 10$ state transitions.
- Each active order has $1$ customer WebSocket connection open, and each WebSocket gateway instance comfortably holds $50{,}000$ concurrent TCP connections.

**Step 1: Peak GPS ingestion rate.**

$$
\text{GPS}_{\text{peak}} = \frac{500{,}000}{4} = 125{,}000\text{ pings/s}
$$

**Step 2: Raw GPS payload bandwidth.**

$$
\text{Bandwidth}_{\text{raw}} = 125{,}000 \times 120\text{ bytes/s} = 15{,}000{,}000\text{ bytes/s} \approx 15\text{ MB/s}
$$

**Step 3: Peak order state transition write rate.**

$$
\text{Transitions}_{\text{peak}} = \frac{500{,}000 \times 10}{2{,}100} \approx 2{,}381\text{ writes/s}
$$

**Step 4: Minimum WebSocket gateway fleet size (before headroom).**

$$
\text{WS\_Nodes}_{\min} = \frac{500{,}000}{50{,}000} = 10\text{ nodes}
$$

Adding $2\times$ headroom for rolling deploys, uneven traffic, and reconnect bursts yields roughly $20$ to $25$ WebSocket gateway instances. Crucially, live GPS write volume ($125{,}000\text{ writes/s}$) is over $50\times$ higher than order state writes ($\approx 2{,}400\text{ writes/s}$) and has completely different durability needs—which drives the split storage architecture below.

## Part 1: End-to-End Order State Orchestration

### Order Lifecycle State Machine

A food-delivery order coordinates both restaurant preparation and courier dispatch. Notice that courier dispatch (`DRIVER_ASSIGNED`) often overlaps with kitchen preparation (`PREPARING`) so the courier arrives right as food is ready; modeling `ORDER_STATUS` with explicit failure and compensation states keeps the lifecycle unambiguous.

```mermaid
stateDiagram-v2
    [*] --> CREATED: customer places order
    CREATED --> PAYMENT_AUTHORIZED: payment hold succeeds
    CREATED --> PAYMENT_FAILED: payment declined
    PAYMENT_AUTHORIZED --> RESTAURANT_ACCEPTED: kitchen accepts
    PAYMENT_AUTHORIZED --> RESTAURANT_REJECTED: kitchen rejects or timeout
    RESTAURANT_ACCEPTED --> PREPARING: kitchen starts cooking
    PREPARING --> DRIVER_ASSIGNED: courier matched and en route
    DRIVER_ASSIGNED --> PICKED_UP: courier collects food
    PICKED_UP --> DELIVERED: handoff confirmed
    RESTAURANT_ACCEPTED --> COMPENSATING: restaurant cancels post-accept
    PREPARING --> COMPENSATING: restaurant cancels post-accept
    DRIVER_ASSIGNED --> COMPENSATING: restaurant cancels before pickup
    RESTAURANT_REJECTED --> COMPENSATING: release payment hold
    COMPENSATING --> CANCELLED_REFUNDED: refund and unassign complete
    COMPENSATING --> MANUAL_REVIEW: compensation retry exhausted
    PAYMENT_FAILED --> [*]
    DELIVERED --> [*]
    CANCELLED_REFUNDED --> [*]
```

- **Orthogonal sub-states in practice:** Production food-delivery platforms often separate `kitchen_status` (`ACCEPTED`, `PREPARING`, `READY_FOR_PICKUP`) from `delivery_status` (`SEARCHING_DRIVER`, `DRIVER_ASSIGNED`, `AT_RESTAURANT`, `PICKED_UP`, `DELIVERED`) inside the same `orders` row so a driver can be reassigned if they drop out without resetting kitchen progress. The parent `order_status` summarizes the customer-facing milestone.

### Idempotent State Transitions and Optimistic Concurrency

Mobile networks at restaurants and on delivery scooters are flaky: taps are retried, and two actors can act at the exact same moment (for example, a restaurant cancels an order the same second a courier swipes "Picked Up").

Enforce three rules in the Order Orchestrator:

1. **Deterministic transition table:** Validate `(current_status, target_status, actor_role)` before touching the database.
2. **Optimistic version check:** Every update includes the expected `version` counter on the `orders` row:

```sql
UPDATE orders
SET status     = $2,
    version    = version + 1,
    updated_at = now()
WHERE order_id = $1
  AND version  = $3
  AND status   = $4
RETURNING version;
```

   If zero rows update, another actor already mutated the order; the caller reads the latest state and rejects invalid races with `409 Conflict`.
3. **Transition deduplication + transactional outbox ([[Delivery Semantics and Idempotency]]):** Store a unique `transition_id` (client-generated UUID per action) in `order_state_history` alongside an `outbox_events` insert in the **same PostgreSQL transaction**.[^ms-outbox] Replaying the same `transition_id` returns `200 OK` with the already-recorded state instead of failing or emitting duplicate [[Kafka]] events.

### Deep Dive: Restaurant Accepts Order, Then Cannot Fulfill It

This is the classic distributed failure scenario in food delivery: the customer has already paid (or authorized funds), the restaurant accepted the order, and a delivery partner may already be driving to the restaurant—then the kitchen runs out of a key ingredient or experiences an equipment failure and cancels.

Because payment, dispatch, tracking, and notifications span independent services, recovery uses an orchestrated [[Saga Pattern]][^ms-saga]:

1. **Serialize and enter `COMPENSATING`:** The Order Orchestrator executes the conditional SQL update moving the order from `RESTAURANT_ACCEPTED`, `PREPARING`, or `DRIVER_ASSIGNED` into `COMPENSATING`.
   - **Critical race guard:** If the courier already swiped `PICKED_UP`, the conditional update fails—automated post-accept cancellation is disallowed after handoff and escalates to live support.
2. **Void or refund payment:**
   - If the platform uses manual capture (authorize on checkout, capture upon `PICKED_UP` or `DELIVERED`), Payment Service calls the PSP to **void the authorization**, releasing the hold immediately.[^stripe-hold]
   - If funds were already captured, Payment Service initiates a full refund using deterministic idempotency key `refund:<order_id>` so retries never double-refund.[^stripe-idem]
3. **Unassign courier cleanly:** If `driver_id` is present, Dispatch Service receives a `CancelAssignment(order_id, driver_id)` command, frees the courier back to `AVAILABLE`, and credits a distance-based cancellation payout if the courier already traveled toward the restaurant.
4. **Tear down live tracking and notify everyone:** Location Tracking revokes the active `order_id -> driver_id` mapping so courier coordinates stop streaming to the customer. [[System_Design - HLD/Notification Service|Notification Service]] alerts the customer (with refund confirmation and optional re-order prompt) and notifies the courier app to stop navigation.
5. **Finalize or escalate:** Each compensation step is retriable with exponential backoff via durable saga state (or a retry queue). Once both payment reversal and driver unassignment acknowledge completion, the orchestrator transitions the order to `CANCELLED_REFUNDED`. If a step exhausts retries (for example, PSP API outage), the order enters `MANUAL_REVIEW` and fires an operational alert.

```mermaid
sequenceDiagram
    participant R as Restaurant App
    participant O as Order Orchestrator
    participant DB as Order DB (PostgreSQL)
    participant P as Payment Service and PSP
    participant D as Dispatch Service
    participant T as Tracking Service
    participant N as Notification Service

    R->>O: POST /orders/{id}/cancel (transition_id)
    O->>DB: Conditional UPDATE status=COMPENSATING (version check)
    DB-->>O: Committed (version+1, driver_id=D42)

    par Reverse Payment
        O->>P: Void auth or Refund (key=refund:order_id)
        P-->>O: Voided or Refunded
    and Unassign Delivery Partner
        O->>D: Unassign courier D42 (idempotent)
        D-->>O: Courier D42 AVAILABLE (payout logged)
    and Revoke Live Tracking
        O->>T: Close tracking session for order_id
        T-->>O: Subscription revoked
    end

    O->>DB: UPDATE status=CANCELLED_REFUNDED + Outbox event
    O->>N: Notify customer (apology + refund) and courier D42
```

## Part 2: Live Delivery Partner Location Tracking

### Streaming Architecture

Live location updates flow along a high-throughput, decoupled streaming pipeline built around [[Kafka]][^kafka-design], Redis Geo[^redis-geo], and a stateful [[WebSockets]] gateway tier:

```mermaid
flowchart LR
    Courier["Courier App (GPS every 4s)"] --> Edge["Location Ingestion Gateway"]
    Edge --> LocSvc["Location Ingestion Service"]
    LocSvc --> Kafka["Kafka (topic: driver-locations, key: driver_id)"]
    Kafka --> GeoWorker["Live Geo Consumer"]
    Kafka --> DispatchWorker["ETA and Dispatch Consumer"]
    Kafka --> ArchiveWorker["Cold Trajectory Archiver"]
    GeoWorker --> RedisGeo[("Redis Geo and Latest State")]
    GeoWorker --> PubSub["Sharded Pub/Sub Bridge (Redis)"]
    PubSub --> WS["WebSocket API Gateway Fleet"]
    WS --> Customer["Customer App (Live Map)"]
    ArchiveWorker --> ColdStore[("Object Storage / Analytics")]
```

- **Kafka partitioning by `driver_id`:** Ensures all GPS pings for a given courier are processed in strict chronological order within a single partition ([[Kafka]]), preventing a delayed network packet from making the map pin jump backward.
- **Multi-order fan-out:** A courier may carry 2 batched orders simultaneously. The courier sends only one GPS stream; `GeoWorker` looks up active `order_ids` assigned to `driver_id` (cached in Redis and updated by Order Orchestrator events) and publishes location frames only for orders in `DRIVER_ASSIGNED` or `PICKED_UP`.
- **Cold trajectory archival:** Rather than writing every ping to PostgreSQL, `ArchiveWorker` buffers 30–60 seconds of breadcrumbs in memory and writes compressed trip segments to object storage (or a [[Time-Series Database]]) for ETA model training, driver payout distance verification, and support disputes.

### Why SQL for Orders and In-Memory Store for Ephemeral Coordinates

Using one database for both workloads causes severe operational problems ([[SQL vs NoSQL]]):

| Dimension | Order State Store (PostgreSQL) | Live Location Store (Redis Geo + TTL) |
|---|---|---|
| Write volume | Moderate ($\approx 2{,}400\text{ writes/s}$ peak) | Very high ($125{,}000\text{ writes/s}$ peak) |
| Write pattern | Append state transitions + strict row updates | Pure overwrite of latest `(lat, lng, heading, ts)` |
| Consistency need | Strong ACID, version guards, foreign keys | Eventual; losing 1 ping heals in 4 seconds |
| Retention | Multi-year financial and legal audit | Ephemeral (TTL of 30–60 seconds) |
| Spatial queries | Not required | Built-in `GEOADD` and `GEOSEARCH` radius lookups[^redis-geo] |
| Failure mode if combined | Writing 125K GPS pings/s into PostgreSQL causes WAL bloat, MVCC dead-tuple churn, and vacuum stalls that degrade checkout latency | Separating them lets Redis absorb high-churn volatile data in memory ($O(\log N)$ geo updates) while PostgreSQL stays fast and clean |

For nearby-courier matching during dispatch, `GEOADD drivers:city:<id> <lng> <lat> <driver_id>`[^redis-geo] maintains a geohash-backed sorted set in memory, letting Dispatch Service query available couriers within a 3 km radius of a restaurant in sub-millisecond time.

### WebSockets Protocol and API Gateway

Customer live-tracking needs low-latency server-to-client pushes:

- **Why [[WebSockets]] (RFC 6455)[^rfc6455]:** A single upgraded TCP connection stays open for the 30-minute delivery, eliminating repeated HTTP headers and TLS handshakes from short polling. WebSockets also support bidirectional heartbeats, acks, and in-app courier chat over the same socket. (Note: if a product needs *strictly* unidirectional server-to-client map pings without chat, Server-Sent Events (SSE) over HTTP/2 is a simpler alternative with native browser reconnect.)
- **Dedicated WebSocket API Gateway:** Keep long-lived WebSocket gateways in a separate autoscaling tier from short-lived REST API gateways. The WebSocket gateway terminates TLS, validates the customer's JWT and `order_id` ownership during the initial HTTP `Upgrade` handshake, maintains ping/pong liveness checks, and drains sockets gracefully during deployments.

### Routing Persistent Connections via Consistent Hashing and Pub/Sub

Because WebSocket connections are **stateful**, the gateway node holding Customer A's TCP socket (`WS-GW-07`) is generally not the same machine as the Kafka consumer processing Courier D42's GPS ping (`GeoWorker-03`).

```mermaid
flowchart LR
    C["Customer A (order_id=901)"] --> L4["L4 Load Balancer"]
    L4 --> GW2["WS-Gateway-02"]
    GW2 --> Ring["Consistent Hash Ring (Pub/Sub Shards)"]
    GW2 --> Reg[("Session Registry (order_id to gw_id)")]
    Worker["GeoWorker (receives D42 GPS)"] --> Lookup["Lookup driver D42 to order 901"]
    Lookup --> Ring
    Ring --> ShardB["Redis Pub/Sub Shard B (channel track:901)"]
    ShardB --> GW2
    GW2 --> C
```

Two coordinated mechanisms solve this cleanly at scale:

1. **Sharded Pub/Sub with [[System_Design - HLD/Consistent Hashing|Consistent Hashing]]:**
   - Rather than funneling all 500,000 order channels through one Redis Pub/Sub instance, deploy a ring of Pub/Sub broker nodes (or Redis Cluster sharded pub/sub) mapped via a consistent hash ring with virtual nodes keyed on `order_id`.
   - When Customer A connects to any healthy `WS-Gateway`, the gateway hashes `order_id` on the consistent hash ring to find the owning Pub/Sub shard and subscribes to channel `track:<order_id>`.[^redis-pubsub]
   - When `GeoWorker` processes a GPS update for `driver_id`, it resolves the active `order_id`, hashes `order_id` on the **exact same consistent hash ring**, and publishes the location payload to `track:<order_id>` on that shard. Only the `WS-Gateway` subscribed to `track:<order_id>` receives and forwards the frame to the customer.
   - **Why consistent hashing helps:** If a Pub/Sub shard is added or replaced, only roughly $1/K$ of active order channels remap instead of flushing the entire cluster.
2. **Optional Direct Gateway Routing (for extreme scale):**
   - If pub/sub fan-out memory becomes a bottleneck, replace the pub/sub hop with a lightweight `order_id -> ws_gateway_host` mapping in Redis (TTL refreshed by heartbeats) and push directly from `GeoWorker` to `ws_gateway_host` over persistent internal gRPC streams, using consistent hashing on the L4/L7 edge if sticky routing is desired.
   - On reconnect after a mobile network switch (Wi-Fi to 5G), the customer app immediately fetches the latest snapshot from Redis Geo via REST (or receives it automatically upon WebSocket re-subscription) so the map never waits for the next 4-second ping.

## Limitations & Common Pitfalls

- **Race between restaurant cancel and driver pickup:** Without row-level optimistic version checks on `orders`, a restaurant cancellation and a courier pickup confirmation can both succeed, leaving a paid customer refunded while food is already on the scooter.
- **Privacy leak on stale subscriptions:** Failing to unsubscribe or revoke `driver_id -> order_id` mappings immediately upon `DELIVERED` or `CANCELLED_REFUNDED` exposes a courier's movements after the order ends.
- **Thundering herd on gateway restart:** If a WebSocket gateway holding $50{,}000$ connections restarts, simultaneous client reconnects can overwhelm auth services. Clients must apply randomized exponential backoff ([[Delivery Semantics and Idempotency]]) and gateway deploys must drain connections gradually.
- **GPS noise, tunnels, and battery drain:** Raw mobile GPS drifts by 10–30 meters in dense cities. Filter impossible speed jumps server-side, snap pins to road segments on the client map, and lower ping frequency (e.g., every 20–30s) when a courier is idle or stationary.
- **Unbounded Kafka consumer lag:** If `GeoWorker` falls behind during a dinner spike ([[System_Design - HLD/Kafka Consumer Lag Debugging|Kafka Consumer Lag Debugging]]), processing 2-minute-old GPS pings wastes CPU and renders stale map locations. Discard pings whose event timestamp is older than a short freshness threshold (e.g., 15–30 seconds) on the live-map path while still allowing the cold archiver to record them.

## Related Notes

- [[Saga Pattern]] — orchestrated compensations used when a restaurant cancels after acceptance.
- [[Delivery Semantics and Idempotency]] — idempotent state transitions, transition deduplication, and the transactional outbox.
- [[Kafka]] — per-`driver_id` partitioned streaming of GPS updates and order lifecycle events.
- [[WebSockets]] — full-duplex persistent connections for low-latency live tracking.
- [[System_Design - HLD/Consistent Hashing|Consistent Hashing]] — deterministic shard routing for pub/sub channels and stateful gateway tiers.
- [[SQL vs NoSQL]] — why ACID relational storage owns orders while Redis Geo owns ephemeral coordinates.
- [[Database Indexing]] — indexing order tables and state histories for fast transitions and lookups.
- [[System_Design - HLD/Order Management System|Order Management System]] — general e-commerce OMS inventory holds, sharding, and reconciliation.
- [[System_Design - HLD/Notification Service|Notification Service]] — customer and courier push/SMS notifications on state changes and cancellations.
- [[System_Design - HLD/Kafka Consumer Lag Debugging|Kafka Consumer Lag Debugging]] — diagnosing and mitigating lag on high-throughput location streams.
- [[Time-Series Database]] — optional cold storage engine for historical courier GPS trajectories.

## References & Useful Links

[^ms-saga]: [Microservices.io: Pattern — Saga](https://microservices.io/patterns/data/saga.html) — Multi-service workflows using local transactions and compensating actions for post-acceptance cancellations.
[^ms-outbox]: [Microservices.io: Pattern — Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html) — Atomic database state updates paired with reliable event publishing.
[^stripe-idem]: [Stripe API: Idempotent requests](https://docs.stripe.com/api/idempotent_requests) — Preventing duplicate charges or duplicate refunds across retries using idempotency keys.
[^stripe-hold]: [Stripe: Place a hold on a payment method](https://docs.stripe.com/payments/capture-later) — Authorizing funds up front and voiding holds cleanly if fulfillment is cancelled before capture.
[^redis-geo]: [Redis Documentation: GEOADD](https://redis.io/commands/geoadd/) — Storing and indexing geospatial coordinates in memory for low-latency live tracking and proximity lookups.
[^redis-pubsub]: [Redis Documentation: PUBSUB](https://redis.io/commands/pubsub/) — Channel-based publish/subscribe fan-out bridging stream workers and WebSocket gateways.
[^rfc6455]: [IETF RFC 6455: The WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455) — Standard protocol for full-duplex persistent connections over HTTP upgrade.
[^kafka-design]: [Apache Kafka Documentation: Design](https://kafka.apache.org/documentation/#design) — Partitioned commit log semantics and ordering guarantees per partition key.
