---
tags:
  - system-design
  - hld
  - backend
  - distributed-systems
  - databases
---

## Interview Question

Design a scalable **E-Commerce Order Management System (OMS)** that takes a customer's shopping cart through inventory reservation, payment authorization and capture, fulfillment, cancellations, and refunds without overselling items or double-charging customers.

Common follow-up questions covered in this design:

1. How do you prevent overselling when thousands of buyers compete for the last few units of a popular item?
2. How do you keep order state, inventory reservations, and external payments consistent without distributed locks?
3. How should the relational schema be designed and sharded (`order_id` vs `user_id`)?
4. How do you handle partial cancellations, item-level refunds, and payment reconciliation?

## Requirements

**Functional**

- Convert a customer's cart into an order with frozen item prices, taxes, promotions, and currency.
- Reserve inventory atomically before attempting payment, and release holds automatically if checkout is abandoned or payment fails.
- Orchestrate payment authorization, capture, voids, and full or partial refunds via external Payment Service Providers (PSPs).
- Track order and line-item lifecycle states from creation through warehouse fulfillment, shipping, and delivery.
- Support customer order-history queries, order-detail lookups, cancellations, and full audit trails.

**Non-functional**

- **Strong consistency for inventory and payments:** Never sell more units than exist in stock, and never double-charge a customer on retries.
- **High availability for reads:** Order-history and status pages tolerate brief eventual consistency (hundreds of milliseconds to a few seconds).
- **Exactly-once user effect:** Duplicate client submissions or webhook retries must produce a single order and a single charge via idempotency.
- **Auditability:** Every state transition and monetary movement must be recorded in an immutable ledger for accounting and reconciliation.

## Capacity Estimation

**Assumptions:**

- 50 million daily active users (DAU) placing 2 million orders per day.
- Average 3 line items per order.
- Normal evening peak-to-average ratio of $5$, and flash-sale spikes up to $20\times$ average.
- Read-to-write ratio of $50:1$ on order-status and order-history endpoints.
- Average storage of $2\text{ KB}$ per order (order header, line items, and state-history rows before indexes and replicas).

**Step 1: Average order creation throughput.**

$$
\text{Orders}_{\text{avg}} = \frac{2{,}000{,}000}{86{,}400} \approx 23.1\text{ orders/s}
$$

**Step 2: Normal peak and flash-sale checkout throughput.**

$$
\text{Orders}_{\text{peak}} = 23.1 \times 5 \approx 116\text{ orders/s}
$$

$$
\text{Orders}_{\text{flash}} = 23.1 \times 20 \approx 463\text{ orders/s}
$$

**Step 3: Peak read throughput.**

$$
\text{Reads}_{\text{peak}} = 116 \times 50 \approx 5{,}800\text{ reads/s}
$$

**Step 4: Yearly primary order storage.**

$$
\text{Storage}_{\text{year}} = 2{,}000{,}000 \times 365 \times 2\text{ KB} = 1.46 \times 10^{12}\text{ bytes} \approx 1.46\text{ TB/year}
$$

Over 5 years, raw primary order data reaches roughly $7.3\text{ TB}$ (roughly $22\text{ TB}$ with 3x replication and B-tree indexes). Aggregate write throughput is modest for a sharded relational database; the real concurrency challenge is **hot-SKU contention** during flash sales, where hundreds of requests per second contend for the same inventory row, rather than global order QPS.

## High-Level Architecture

Each bounded context owns its own data store ([[Microservices]]) and communicates synchronously only on the critical checkout path, while asynchronous events flow through [[Kafka]] to decouple fulfillment, notifications, and analytics.

```mermaid
flowchart LR
    Client["Web and Mobile Clients"] --> GW["API Gateway (Auth, Rate Limit)"]
    GW --> Cart["Cart Service"]
    GW --> Order["Order Service (Saga Orchestrator)"]
    Cart --> CartDB[("Cart Store (Redis)")]
    Order --> OrderDB[("Order DB (Sharded PostgreSQL)")]
    Order --> Inv["Inventory Service"]
    Order --> Pay["Payment Service"]
    Inv --> InvDB[("Inventory DB (PostgreSQL)")]
    Pay --> PayDB[("Payment Ledger DB")]
    Pay --> PSP["External Payment Provider (PSP)"]
    PSP --> Pay
    OrderDB --> Relay["Outbox Relay (CDC)"]
    Relay --> Bus["Event Bus (Kafka)"]
    Bus --> Fulfill["Fulfillment Service"]
    Bus --> Notify["Notification Service"]
    Bus --> ReadModel["Order History Read Replica"]
    Fulfill --> FulfillDB[("Fulfillment DB")]
```

- **API Gateway:** Terminates TLS, authenticates callers, enforces per-user rate limits ([[System_Design - HLD/Rate Limiter|Rate Limiter]]), and validates client `Idempotency-Key` headers.
- **Cart Service:** Stores ephemeral shopping carts in Redis; at checkout, the Order Service reads a snapshot of prices, discounts, and quantities so later catalog edits never change the amount charged.
- **Order Service:** Owns the order state machine, acts as the checkout [[Saga Pattern|Saga]] orchestrator, and writes both order mutations and outbox events atomically.
- **Inventory Service:** Source of truth for `available_qty` and `reserved_qty` per SKU and warehouse; enforces non-negative stock and timed holds.
- **Payment Service:** Wraps external PSPs, enforces idempotency keys, records a double-entry payment ledger, and ingests asynchronous PSP webhooks.
- **Fulfillment Service:** Consumes confirmed-order events from [[Kafka]], splits orders by warehouse, prints shipping labels, and publishes shipment milestones back to the Order Service.
- **Notification Service:** Consumes order and shipment events to deliver email, SMS, and push confirmations ([[System_Design - HLD/Notification Service|Notification Service]]).

## Order Lifecycle State Machine

Modeling an order as an explicit finite state machine prevents illegal jumps (such as shipping an unpaid order or refunding a cancelled order twice). Every transition is validated against an allowed-transitions table and logged in an append-only history table.

```mermaid
stateDiagram-v2
    [*] --> CREATED: checkout initiated
    CREATED --> INVENTORY_RESERVED: stock hold acquired
    CREATED --> INVENTORY_FAILED: insufficient stock
    INVENTORY_RESERVED --> PAYMENT_PENDING: payment attempt started
    INVENTORY_RESERVED --> EXPIRED: hold TTL elapsed
    PAYMENT_PENDING --> CONFIRMED: payment authorized or captured
    PAYMENT_PENDING --> PAYMENT_FAILED: payment declined
    PAYMENT_PENDING --> EXPIRED: timeout without confirmation
    CONFIRMED --> FULFILLING: sent to warehouse
    CONFIRMED --> CANCELLED: customer cancel before pack
    FULFILLING --> SHIPPED: carrier handoff
    SHIPPED --> DELIVERED: delivery confirmed
    DELIVERED --> PARTIALLY_REFUNDED: item-level return
    DELIVERED --> REFUNDED: full return
    CANCELLED --> REFUNDED: void or refund settled
    INVENTORY_FAILED --> [*]
    PAYMENT_FAILED --> [*]
    EXPIRED --> [*]
    REFUNDED --> [*]
```

- **State guard:** Each transition uses an optimistic version check (`WHERE order_id = $1 AND version = $2 AND status = $3`) so concurrent requests (for example, a user cancelling right as a payment webhook arrives) serialize deterministically.
- **Terminal vs reversible states:** `INVENTORY_FAILED`, `PAYMENT_FAILED`, `EXPIRED`, and `REFUNDED` are terminal. `CONFIRMED` can still be cancelled before warehouse packing begins; after `SHIPPED`, changes follow a return-and-refund workflow.

## Inventory Reservation and Preventing Overselling

A naive `SELECT available_qty` followed by `UPDATE available_qty = available_qty - qty` in application code creates a classic lost-update race condition: two concurrent transactions read the same remaining quantity and both commit, driving stock negative.

### Two-Phase Stock Holds

Instead of deducting final inventory only after payment succeeds, split each SKU's warehouse balance into `available_qty` and `reserved_qty` and enforce a database check constraint (`available_qty >= 0`):

1. **Reserve before payment:** Move `qty` from `available_qty` to `reserved_qty` and insert a row in `inventory_reservations` with `status = 'HELD'` and `expires_at = now() + 10 minutes`.
2. **Confirm on payment success:** Mark the reservation `COMMITTED` and decrement `reserved_qty` (the stock is now permanently allocated to the order).
3. **Release on failure or timeout:** If payment is declined, release immediately by moving `qty` back from `reserved_qty` to `available_qty`. If the user abandons checkout, a periodic sweeper ([[System_Design - HLD/Distributed Job Scheduler|Distributed Job Scheduler]]) finds `HELD` rows past `expires_at` and restores `available_qty`.

### Concurrency Control Options

| Mechanism | How It Works | Pros | Cons |
|---|---|---|---|
| Conditional atomic `UPDATE` | `UPDATE ... SET available_qty = available_qty - $qty WHERE sku_id = $id AND available_qty >= $qty` | Single round-trip, no application read-modify-write window, database enforces invariant | High contention on one hot SKU still queues row-level locks |
| Pessimistic row lock (`SELECT ... FOR UPDATE`)[^pg-lock] | Locks the SKU row for the transaction duration, verifies stock, then updates | Simple when checking multiple conditions or multi-warehouse splits | Serializes all checkouts touching the same SKU; deadlock risk on multi-SKU carts unless SKUs are locked in sorted order |
| Optimistic locking (`version` column) | Reads `available_qty` and `version`, updates `WHERE version = $v` and retries on 0 rows updated | No long-held locks under low contention | High retry storm and wasted CPU on flash-sale hot SKUs |

> [!tip] Always sort SKU IDs in multi-item reservations
> When a cart reserves multiple SKUs in one database transaction, acquire locks in deterministic ascending `sku_id` order to eliminate circular wait deadlocks.

Illustrative PostgreSQL conditional update (not executed here):

```sql
UPDATE inventory
SET available_qty = available_qty - $2,
    reserved_qty  = reserved_qty  + $2,
    updated_at    = now()
WHERE sku_id = $1
  AND warehouse_id = $3
  AND available_qty >= $2
RETURNING available_qty, reserved_qty;
```

If the statement returns zero rows, the SKU is out of stock and the reservation fails atomically. Distributed locks in Redis can throttle bots at the edge, but as in [[System_Design - HLD/Accommodation Booking System|Accommodation Booking System]], the database constraint remains the final source of truth.

### Worked Example: Concurrent Buyers on the Last 2 Units

**Inputs:** SKU `S-101` has `available_qty = 2`, `reserved_qty = 0`. Buyer A requests $2$ units and Buyer B requests $1$ unit at the exact same millisecond.

**Step 1: Database serializes row updates on `S-101`.**

PostgreSQL grants the row-level update lock to Transaction A first; Transaction B waits until Transaction A commits or rolls back.[^pg-lock]

**Step 2: Transaction A checks `available_qty >= 2` and updates.**

$$
\text{available\_qty}_{\text{after A}} = 2 - 2 = 0, \qquad \text{reserved\_qty}_{\text{after A}} = 0 + 2 = 2
$$

**Step 3: Transaction B re-evaluates the `WHERE` predicate against the committed row.**

$$
\text{available\_qty} = 0 < 1 \Rightarrow 0\text{ rows updated (reservation rejected)}
$$

Buyer A receives a 10-minute hold and proceeds to payment, while Buyer B immediately receives an out-of-stock response without overselling. If Buyer A's payment fails, `available_qty` returns to $2$ and becomes purchasable again.

## Payment and Order Consistency

### Why Saga Instead of Two-Phase Commit

Across Order Service, Inventory Service, and an external PSP, [[Two-Phase Commit]] (2PC) is impractical:

- External payment gateways expose HTTP APIs and do not participate in XA prepare/commit protocols.
- Even between internal services, 2PC holds database locks across network round-trips and blocks indefinitely if the coordinator crashes during the commit phase.

Instead, checkout uses an orchestrated [[Saga Pattern]][^ms-saga]: each service executes a local ACID transaction and exposes an explicit compensating action (`release_reservation`, `void_authorization`, or `refund_capture`) if a downstream step fails.

### Authorize First, Capture Later

Where payment rails support it, separate **authorization** (placing a temporary hold on the card) from **capture** (settling funds).[^stripe-hold] If order confirmation fails after authorization, compensating only requires cancelling the authorization hold rather than issuing a slower refund and paying non-refundable processing fees. Funds are captured once the order is confirmed (or at shipment for physical goods, staying within typical ~7-day card authorization windows[^stripe-hold]).

### Failure and Compensation Sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant O as Order Service
    participant I as Inventory Service
    participant P as Payment Service
    participant PSP as External PSP
    participant K as Kafka

    C->>O: POST /orders (Idempotency-Key)
    O->>O: Create order CREATED (dedup key)
    O->>I: Reserve SKU holds (TTL 10m)
    I-->>O: Reservation HELD
    O->>O: Update INVENTORY_RESERVED
    O->>P: Authorize payment (order_id key)
    P->>PSP: Authorize (Idempotency-Key)

    alt Payment Declined
        PSP-->>P: Declined
        P-->>O: PAYMENT_FAILED
        O->>I: Compensate release_reservation
        I-->>O: Stock restored
        O->>O: Mark PAYMENT_FAILED
        O-->>C: 402 Payment Declined
    else PSP Authorized but Order Service Crashes Before Ack
        PSP-->>P: Authorized (hold_id)
        P-->>O: Timeout or Crash
        PSP->>P: Async Webhook payment.authorized
        P->>K: Publish PaymentAuthorized
        K->>O: Consume PaymentAuthorized
        O->>O: Confirm if hold valid else void
    end
```

### Idempotency and the Transactional Outbox

Two distributed failure modes require explicit defenses ([[Delivery Semantics and Idempotency]]):

1. **Duplicate retries:** The client generates a UUID `Idempotency-Key` per checkout attempt. The Order Service enforces a `UNIQUE (user_id, idempotency_key)` constraint and returns the existing order on retry. The Payment Service passes a deterministic key (such as `auth:<order_id>:<attempt_no>`) to the PSP so network timeouts never trigger a second charge.[^stripe-idem]
2. **Dual-write loss:** Updating PostgreSQL and then publishing to [[Kafka]] in two separate operations fails if the process crashes between them. Using the **Transactional Outbox Pattern**[^ms-outbox], the Order Service inserts the `orders` mutation and an `outbox_events` row in the **same local database transaction**. A Change Data Capture (CDC) connector (such as Debezium) or polling relay publishes outbox rows to Kafka with at-least-once delivery, and downstream consumers deduplicate by `event_id`.

## Data Model and Sharding Strategy

### Relational Schema

Orders, inventory holds, and payment records require ACID transactions, foreign-key integrity, and auditable financial balances, making a relational database the right primary store ([[SQL vs NoSQL]]).

```mermaid
erDiagram
    ORDERS ||--|{ ORDER_ITEMS : "contains"
    ORDERS ||--o{ ORDER_STATE_HISTORY : "logs"
    ORDERS ||--o{ PAYMENT_ATTEMPTS : "has"
    ORDERS ||--o{ INVENTORY_RESERVATIONS : "holds"
    ORDERS ||--o{ OUTBOX_EVENTS : "emits"

    ORDERS {
        bigint order_id PK
        bigint user_id
        varchar idempotency_key UK
        varchar status
        bigint total_minor_units
        char currency_code
        int version
        timestamptz created_at
    }
    ORDER_ITEMS {
        bigint order_item_id PK
        bigint order_id FK
        bigint sku_id
        bigint warehouse_id
        int quantity
        bigint unit_price_minor_units
        varchar item_status
    }
    INVENTORY_RESERVATIONS {
        bigint reservation_id PK
        bigint order_id FK
        bigint sku_id
        bigint warehouse_id
        int quantity
        varchar status
        timestamptz expires_at
    }
    PAYMENT_ATTEMPTS {
        bigint attempt_id PK
        bigint order_id FK
        varchar psp_idempotency_key UK
        varchar action_type
        bigint amount_minor_units
        varchar status
        varchar psp_reference
    }
    ORDER_STATE_HISTORY {
        bigint event_id PK
        bigint order_id FK
        varchar from_status
        varchar to_status
        varchar actor
        timestamptz created_at
    }
    OUTBOX_EVENTS {
        uuid event_id PK
        bigint order_id FK
        varchar event_type
        jsonb payload
        timestamptz published_at
    }
```

Key indexing decisions ([[Database Indexing]]):

- Composite index on `orders(user_id, created_at DESC, order_id DESC)` to serve cursor-paginated order history without sorting.
- Partial index on `inventory_reservations(expires_at) WHERE status = 'HELD'` so the expiry sweeper scans only active holds.
- Monetary values are stored as 64-bit integer **minor units** (cents/paise) alongside an ISO `currency_code` to avoid floating-point rounding drift.

### Sharding: `order_id` vs `user_id`

As order volume grows into tens of terabytes, horizontal partitioning ([[Database Sharding]]) is required. Choosing the shard key trades off single-order lookups against user order-history queries:

| Shard Key | Get Order by `order_id` | List Orders by `user_id` | Hotspot Risk |
|---|---|---|---|
| `order_id` (hash) | Single shard (fast) | Scatter-gather across all shards (expensive) | Very low; writes spread evenly |
| `user_id` (hash) | Needs lookup index or scatter-gather | Single shard (fast) | Moderate if B2B/enterprise accounts place huge order volumes |
| `user_id` shard embedded in `order_id` | Single shard (extract shard bits from `order_id`) | Single shard (`hash(user_id)`) | Low for consumer retail; mitigate enterprise accounts via sub-sharding or dedicated shard |

**Recommended pattern:** Partition primary OLTP order tables by `shard_id = hash(user_id) mod N`, and encode those `shard_id` bits inside a 64-bit Snowflake-style `order_id`. That way:

- `GET /orders/{order_id}` decodes `shard_id` directly from the ID and hits exactly one shard.
- `GET /users/{user_id}/orders` hashes `user_id` and hits the exact same single shard.
- Merchant or warehouse views ("all pending orders for warehouse W") are served from an asynchronous read model populated via [[Kafka]] rather than cross-shard OLTP queries.

## Partial Cancellations, Refunds, and Reconciliation

Real e-commerce orders frequently ship from multiple warehouses: Item A may already be `SHIPPED` while Item B is still `CONFIRMED` or goes out of stock at packing time.

- **Item-level state machine:** Track `item_status` independently on `order_items`. The parent `orders.status` is derived (or transitioned cleanly) as an aggregate: e.g., `PARTIALLY_SHIPPED`, `PARTIALLY_CANCELLED`, or `PARTIALLY_REFUNDED`.
- **Ledger-backed partial refunds:** Store every financial event (`AUTHORIZE`, `CAPTURE`, `VOID`, `REFUND`) as an immutable row in `payment_attempts` (or a dedicated ledger table). Before issuing a partial refund for item $i$, compute the refundable balance in a transaction:

$$
\text{Refundable} = \sum \text{Captured} - \sum \text{Refunded}
$$

Enforce $\text{refund\_amount} \le \text{Refundable}$ (accounting for prorated coupons, taxes, and shipping rules) and attach a deterministic idempotency key such as `refund:<order_id>:<order_item_id>` so retries never over-refund.

- **Three-way reconciliation:** Networks drop webhooks, and edge-case bugs happen. Run an hourly and daily reconciliation job comparing three sources:
  1. OMS `orders` and `order_items` states.
  2. Internal `payment_attempts` ledger.
  3. External PSP settlement reports.
  Any discrepancy—such as a captured payment with an `EXPIRED` order, or a `CONFIRMED` order missing a settlement entry—is either auto-healed (voiding orphaned holds) or routed to a finance exception queue.

## Limitations & Common Pitfalls

- **Dual-write bug without outbox:** Publishing to Kafka directly after committing to PostgreSQL causes silent lost orders or phantom fulfillment events on crash. Always pair DB writes with a transactional outbox.
- **Inventory hoarding attacks:** Long reservation TTLs (e.g., 30–60 minutes) allow bots or abandoned carts to lock up scarce inventory. Keep holds short (5–10 minutes) or reserve inventory only when the user clicks "Place Order" for high-demand flash drops.
- **Treating payment timeouts as declines:** A network timeout from a PSP means the outcome is *unknown*, not failed. Releasing inventory immediately risks confirming a charge with no stock; query the PSP with the idempotency key or wait for webhook/reconciliation settlement.
- **Floating-point currency math:** Using `FLOAT` or `DOUBLE` causes cent-level discrepancies during prorated discounts and partial refunds; always store integer minor units.
- **Catalog price drift:** Never recompute prices from the live catalog after checkout begins; snapshot prices, tax rates, and discount allocations onto `order_items`.

## Related Notes

- [[Saga Pattern]] — local transactions, orchestration vs choreography, and compensating actions used in checkout.
- [[Two-Phase Commit]] — why distributed 2PC blocks across external PSPs and microservices.
- [[Delivery Semantics and Idempotency]] — idempotency keys, deduplication, and the transactional outbox pattern.
- [[Kafka]] — partitioned event log decoupling checkout from fulfillment, notifications, and read models.
- [[Database Sharding]] — partitioning order tables by `user_id` with shard-encoded `order_id`.
- [[Database Indexing]] — composite and partial indexes for order history and hold-expiry sweeps.
- [[SQL vs NoSQL]] — why orders and payment ledgers belong in ACID relational stores while carts use Redis.
- [[System_Design - HLD/Accommodation Booking System|Accommodation Booking System]] — related reservation-before-payment design using PostgreSQL exclusion constraints.
- [[System_Design - HLD/Order State Orchestration and Live Tracking|Order State Orchestration and Live Tracking]] — food-delivery state orchestration with post-acceptance restaurant cancellations.
- [[System_Design - HLD/Quick-Commerce Surge Architecture|Quick-Commerce Surge Architecture]] — handling 10x checkout and hot-SKU surges via Redis Lua stock holds and load leveling.
- [[System_Design - HLD/Notification Service|Notification Service]] — asynchronous delivery of order confirmations and shipping alerts.
- [[System_Design - HLD/Rate Limiter|Rate Limiter]] — protecting checkout APIs from abusive traffic and retry storms.

## References & Useful Links

[^ms-saga]: [Microservices.io: Pattern — Saga](https://microservices.io/patterns/data/saga.html) — Coordinating local transactions across services with compensating actions instead of distributed 2PC.
[^ms-outbox]: [Microservices.io: Pattern — Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html) — Storing domain changes and outgoing events in one local ACID transaction to prevent dual-write loss.
[^stripe-idem]: [Stripe API: Idempotent requests](https://docs.stripe.com/api/idempotent_requests) — Using `Idempotency-Key` headers so retried payment requests return the original outcome without charging twice.
[^stripe-hold]: [Stripe: Place a hold on a payment method](https://docs.stripe.com/payments/capture-later) — Separating payment authorization (`capture_method=manual`) from capture, cancelling holds, and typical card authorization windows.
[^pg-lock]: [PostgreSQL Documentation: Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html) — Row-level locks, `SELECT ... FOR UPDATE`, and concurrency semantics for competing updates.
