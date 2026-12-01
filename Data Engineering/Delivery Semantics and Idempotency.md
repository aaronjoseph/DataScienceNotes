---
tags:
  - system-design
  - backend
  - distributed-systems
---

## Overview

In a single process, calling a function either happens or it does not. Over a network, a third outcome exists: **unknown**. Suppose a checkout service sends `POST /charge $50` to a payment API and the request times out after 5 seconds. Did the packet drop before reaching the payment server, or did the server charge the card and drop the HTTP `200 OK` response on the way back?

Because no network protocol can distinguish a lost request from a lost response in finite time (the essence of the **Two Generals' Problem**), distributed systems must choose how they handle uncertainty:

- **Do not retry** $\rightarrow$ you risk losing operations (**at-most-once**).
- **Retry until acknowledged** $\rightarrow$ you risk executing operations more than once (**at-least-once**).

To give users the illusion of **exactly-once** outcomes (no missed notifications, no double charges, no duplicate orders), production systems do not rely on magical networks. Instead, they build **effectively-once processing** from two composable primitives:

$$
\text{Effectively-Once Processing} = \text{At-Least-Once Delivery} + \text{Idempotent Consumer}
$$

This note covers the delivery semantics spectrum, idempotency keys and deduplication tables, the transactional outbox pattern for eliminating dual writes, and safe retry pipelines with exponential backoff, jitter, and dead-letter queues.

## Delivery Semantics Compared

It helps to distinguish **message delivery** (how many times a broker or client transmits a message) from **message processing** (how many times the side effect is visibly applied).

| Semantic | Guarantee | Failure Mode | Typical Implementation | Best Fit |
|---|---|---|---|---|
| **At-most-once** | Delivered $0$ or $1$ time | Messages can be silently lost | Fire-and-forget; commit consumer offset *before* processing; no retries | High-volume metrics, ephemeral telemetry, live typing indicators |
| **At-least-once** | Delivered $1$ or more times | Duplicate deliveries occur on timeouts or crashes | Retries on timeout; commit offset *after* processing completes | Payments, orders, webhooks, [[System_Design - HLD/Notification Service\|Notification Service]] |
| **Effectively-once** (often called **exactly-once**) | Delivered $\ge 1$ times, *effect* applied once | Highest engineering complexity; requires state | At-least-once delivery + idempotent handler (or closed-loop broker transactions) | Financial ledgers, inventory decrements, billing, [[Saga Pattern]] steps |

> [!warning] "Exactly-once delivery" is a misnomer across independent systems
> Across arbitrary network boundaries (for example, your service calling an external email provider or payment gateway), pure **exactly-once delivery** is impossible. Even [[Kafka]]'s "exactly-once semantics" (EOS) only guarantees atomic read-process-write *inside* Kafka topics via idempotent producers and Kafka transactions; the moment a consumer writes to an external database or HTTP API, end-to-end correctness still depends on idempotency.

## Idempotency Keys and Deduplication Tables

An operation $f$ is **idempotent** if applying it multiple times produces the same final state as applying it once:

$$
f(f(x)) = f(x)
$$

Some operations are **naturally idempotent** (`SET order_status = 'CANCELLED'`, `DELETE FROM cart WHERE item_id = 7`, or `PUT` replacing a full resource). Others are **non-idempotent** (`CREATE payment`, `stock = stock - 1`, `SEND email`). To make non-idempotent operations safe under retries, use an **idempotency key**.

### How an Idempotency Key Works

1. **Key generation:** The caller generates a unique key per logical intent—either a random UUIDv4 attached in a header (such as Stripe's `Idempotency-Key`[^stripe-idem]) or a deterministic business key (such as `order_9042:capture_attempt_1` or `webhook_evt_8831`).
2. **Atomic check-and-apply:** Inside **one local ACID database transaction**, the receiver inserts the idempotency key into a deduplication table (`UNIQUE` primary key) *and* applies the business state mutation.
3. **Replay on duplicate:** If a retry arrives with the same key, the unique constraint rejects the duplicate insert (or a lookup finds the completed record), and the receiver returns the **saved original response** without re-executing the side effect.

### Deduplication Table Pattern (SQL Sketch)

Sketch in PostgreSQL dialect, not executed here:

```sql
CREATE TABLE idempotency_keys (
    idempotency_key  text PRIMARY KEY,
    request_hash     text NOT NULL,       -- SHA-256 of payload to detect key misuse
    status           text NOT NULL,       -- IN_PROGRESS, COMPLETED, FAILED
    response_code    int,
    response_body    jsonb,
    created_at       timestamptz NOT NULL DEFAULT now(),
    expires_at       timestamptz NOT NULL
);

-- Atomic consumer processing inside ONE transaction:
BEGIN;
INSERT INTO idempotency_keys (idempotency_key, request_hash, status, expires_at)
VALUES ('evt_8831', 'sha256_abc...', 'COMPLETED', now() + interval '7 days')
ON CONFLICT (idempotency_key) DO NOTHING;

-- Check rows_affected:
-- If 0 -> duplicate! Read saved response_body (and verify request_hash matches) and COMMIT/return.
-- If 1 -> apply the business mutation in this SAME transaction:
UPDATE orders SET status = 'PAID' WHERE order_id = 9042;
COMMIT;
```

### Critical Edge Cases in Idempotency Design

- **Concurrent retries (in-flight requests):** If Request 1 is still calling a slow downstream API when Retry 2 arrives with the same key, inserting an `IN_PROGRESS` row first (using the unique key as a lock) prevents both from running simultaneously. Return `409 Conflict` (or `425 Too Early`) to tell Retry 2 to back off briefly.
- **Payload mismatch detection:** Store a `request_hash`. If a buggy client reuses key `K1` first for `$50` and then for `$500`, reject the second request with `422 Unprocessable Entity` instead of silently returning the `$50` receipt.
- **Key retention / TTL:** Deduplication tables grow forever if unpruned. Set a retention window (for example, 24 hours to 30 days depending on retry/webhook SLAs) and partition the table by time so old partitions can be dropped cheaply; see [[Database Indexing]].
- **Non-transactional external side effects:** If the handler sends an SMS or charges a card, you cannot roll back the external call if your DB commit fails. Pass your own idempotency key *downstream* to the provider and persist an intent record (`INITIATED`) before calling out, as shown in [[System_Design - HLD/Accommodation Booking System|Accommodation Booking System]].

## The Dual-Write Problem and the Transactional Outbox Pattern

Suppose your Order Service needs to do two things when a customer checks out:

1. Insert the order into PostgreSQL.
2. Publish an `OrderCreated` event to [[Kafka]].

Writing to both systems directly in application code creates a **dual-write bug**:

- If you write to PostgreSQL first and crash before `kafka.send()`, the order exists in the database, but no downstream service ever hears about it.
- If you publish to Kafka first and PostgreSQL rolls back (for example, due to a constraint violation), downstream services process an order that never existed.

You cannot wrap PostgreSQL and Kafka in a single ACID transaction without [[Two-Phase Commit]], which Kafka does not participate in with external SQL databases. The standard solution is the **Transactional Outbox Pattern**[^microservices-outbox].

```mermaid
flowchart LR
    App["Order Service"] -->|"Single local ACID tx"| DB[("Orders DB")]
    subgraph DBGroup["Same Local Database"]
        Orders["orders table"]
        Outbox["outbox table"]
    end
    DB --- Orders
    DB --- Outbox
    Outbox -->|"Read committed rows (CDC or Poller)"| Relay["Message Relay (e.g. Debezium)"]
    Relay -->|"Publish (at-least-once)"| Broker["Message Broker (Kafka)"]
    Broker -->|"Deliver (at-least-once)"| Consumer["Downstream Consumer + Dedup Table"]
```

### How It Works

1. In the **same local database transaction** that inserts/updates the business row (`orders`), the service inserts the event payload into an `outbox` table (`event_id`, `aggregate_id`, `event_type`, `payload`, `created_at`).
2. Because both writes share one local ACID transaction, either **both commit** or **neither commits**—eliminating dual writes completely.
3. A separate **Message Relay** reads newly committed outbox rows and publishes them to the broker.

### Relay Options: Polling Publisher vs Log-Tailing CDC

- **Polling Publisher:** A background worker periodically runs `SELECT ... FROM outbox WHERE published = false ORDER BY id LIMIT 100`, publishes to the broker, and marks rows published (or deletes them). Simple to build in any SQL database, but adds polling load and latency (hundreds of milliseconds to seconds).
- **Transaction Log Tailing (Change Data Capture / CDC):** A connector such as Debezium tails the database's Write-Ahead Log (PostgreSQL logical replication / MySQL binlog) and streams `outbox` inserts directly to Kafka with low latency and minimal query load on the primary database.[^debezium-outbox]

> [!tip] Outbox guarantees **at-least-once** publishing, not exactly-once
> If the Message Relay publishes `event_id = 42` to Kafka and crashes before updating its checkpoint (or marking the row published), it will publish `event_id = 42` again on restart. That is why the **Transactional Outbox** on the producer side is always paired with an **idempotent consumer** on the receiver side.

## Retries, Exponential Backoff with Jitter, and Dead-Letter Queues

When a delivery fails due to a transient error (network timeout, HTTP `429`, `502`, `503`, or broker hiccup), the sender retries. Naive retry loops, however, turn minor blips into full outages.

### Why Jitter Matters

If 10,000 clients hit a degraded service at $t = 0$ and all use deterministic exponential backoff (retry at $1\text{ s}, 2\text{ s}, 4\text{ s}, 8\text{ s}$), all 10,000 clients slam the recovering server **at the exact same instants**—a **thundering herd** (or retry storm).

Marc Brooker's AWS Architecture analysis[^aws-backoff] showed that adding randomness (**jitter**) spreads retries evenly across time and dramatically reduces contention. Let $b$ be the base delay, $c$ be the maximum cap, and $k \in \{0, 1, 2, \dots\}$ be the retry attempt index:

**Deterministic exponential backoff (vulnerable to synchronised waves):**

$$
\text{sleep}_{\text{exp}}(k) = \min\left(c,\; b \cdot 2^{k}\right)
$$

**Full Jitter (recommended default):** draws uniformly between $0$ and the exponential ceiling:

$$
\text{sleep}_{\text{full}}(k) = \text{Uniform}\left(0,\; \min\left(c,\; b \cdot 2^{k}\right)\right)
$$

**Equal Jitter:** keeps half the delay deterministic and randomises the other half (prevents very short retries at the cost of slightly higher contention than Full Jitter):

$$
\text{sleep}_{\text{equal}}(k) = \frac{\min\left(c,\; b \cdot 2^{k}\right)}{2} + \text{Uniform}\left(0,\; \frac{\min\left(c,\; b \cdot 2^{k}\right)}{2}\right)
$$

**Decorrelated Jitter:** bases the next sleep on the previous sleep $s_{k-1}$ rather than $2^k$:

$$
\text{sleep}_{\text{decorr}}(k) = \min\left(c,\; \text{Uniform}\left(b,\; 3 \cdot s_{k-1}\right)\right)
$$

### Retry Hygiene and Dead-Letter Queues (DLQ)

- **Classify retryable vs permanent errors:** Retry `5xx`, `429 Too Many Requests` (respecting `Retry-After`), and timeouts. Do **not** retry `400 Bad Request`, `401 Unauthorized`, or schema validation failures—those will fail forever.
- **Bound retries and enforce a retry budget:** Cap both per-message attempts (for example, 5 retries) and aggregate retry ratio (for example, retries may not exceed 10% of normal traffic) to prevent cascading retry amplification across call chains.
- **Dead-Letter Queue (DLQ):** When a message exhausts its retry budget or fails deserialisation (a **poison pill**), move it off the main queue/topic into a **DLQ** along with metadata (original topic, error stack trace, attempt count, timestamp). This unblocks healthy messages behind it (especially critical in ordered [[Kafka]] partitions) while preserving the failed message for inspection, bug fixes, and controlled replay.

```mermaid
flowchart TD
    Msg["Incoming Message"] --> Process["Process Handler (Idempotent)"]
    Process -->|"Success"| Ack["Commit Offset / Ack"]
    Process -->|"Permanent 4xx / Poison Pill"| DLQ["Dead-Letter Queue + Alert"]
    Process -->|"Transient 5xx / Timeout"| Check{"Attempts < Max?"}
    Check -->|"Yes"| Wait["Exponential Backoff + Full Jitter"]
    Wait --> Process
    Check -->|"No"| DLQ
```

## Worked Example: Duplicate Payment Webhook and Notification Delivery

Consider a payment gateway sending an `invoice.paid` webhook (`event_id = "evt_991"`) to your Billing Service, which must mark invoice `INV-500` as `PAID` and trigger a single email receipt via [[System_Design - HLD/Notification Service|Notification Service]].

```mermaid
sequenceDiagram
    participant PSP as Payment Gateway
    participant Bill as Billing Service
    participant DB as Billing DB (Orders + Dedup + Outbox)
    participant Relay as CDC Relay
    participant Notify as Notification Service

    PSP->>Bill: POST /webhook (evt_991) [Attempt 1]
    Bill->>DB: BEGIN: insert dedup(evt_991) + update INV-500=PAID + insert outbox(ReceiptReady)
    DB-->>Bill: COMMIT OK
    Note over Bill,PSP: Network glitch drops HTTP 200 response!
    Note over PSP: Timeout! Wait with exponential backoff + jitter
    PSP->>Bill: POST /webhook (evt_991) [Attempt 2]
    Bill->>DB: Check dedup(evt_991) -> ALREADY EXISTS
    Bill-->>PSP: 200 OK (idempotent replay, no second outbox row)
    Relay->>DB: Tail WAL for outbox(ReceiptReady, key=rcpt_INV500)
    Relay->>Notify: Publish ReceiptReady (key=rcpt_INV500)
    Notify->>Notify: Dedup on rcpt_INV500 -> send email once
```

### Backoff Delay Calculation for Attempt 1 $\to$ Attempt 4

**Inputs:** Base delay $b = 1\text{ s}$, maximum cap $c = 30\text{ s}$, using **Full Jitter**.

**Step 1: Attempt $k = 0$ (after first failure).**

$$
\text{ceiling}_0 = \min(30,\; 1 \cdot 2^{0}) = 1\text{ s} \implies \text{sleep}_0 \sim \text{Uniform}(0, 1\text{ s})
$$

**Step 2: Attempt $k = 1$ (after second failure).**

$$
\text{ceiling}_1 = \min(30,\; 1 \cdot 2^{1}) = 2\text{ s} \implies \text{sleep}_1 \sim \text{Uniform}(0, 2\text{ s})
$$

**Step 3: Attempt $k = 2$ (after third failure).**

$$
\text{ceiling}_2 = \min(30,\; 1 \cdot 2^{2}) = 4\text{ s} \implies \text{sleep}_2 \sim \text{Uniform}(0, 4\text{ s})
$$

**Step 4: Attempt $k = 5$ (cap engages).**

$$
\text{ceiling}_5 = \min(30,\; 1 \cdot 2^{5}) = \min(30, 32) = 30\text{ s} \implies \text{sleep}_5 \sim \text{Uniform}(0, 30\text{ s})
$$

**Interpretation:** Even though `evt_991` arrived twice at the Billing Service, the single local transaction combining `idempotency_keys`, `invoices`, and `outbox` guaranteed that `INV-500` was marked `PAID` once and only one `ReceiptReady` event was created. Downstream, the Notification Service still deduplicates on `rcpt_INV500` in case the CDC relay itself restarts and publishes `ReceiptReady` twice. Meanwhile, Full Jitter prevents thousands of timed-out webhooks from re-striking the Billing Service in synchronised spikes.

## Limitations & Common Pitfalls

- **Non-atomic check-then-act:** Checking `SELECT * FROM dedup WHERE key = ?` in memory, executing business logic, and *then* inserting the key leaves a race window where two concurrent duplicates both pass the `SELECT` and execute twice. Enforce uniqueness inside the database transaction.
- **Unscoped idempotency keys:** Using only `user_id` or `order_id` without the action type (for example, colliding `order_9042` between "create" and "refund") causes legitimate subsequent operations to be dropped as duplicates.
- **Treating the DLQ as a trash can:** Routing poison pills to a DLQ without monitoring DLQ depth, alerting, and a tested replay tool silently loses customer data.
- **Multi-hop retry amplification:** If Service A retries 3 times, Service B retries 3 times, and Service C retries 3 times, one failure at C generates $3^3 = 27$ requests—turning a brief brownout into a prolonged outage. Retry primarily at one well-chosen boundary and propagate deadlines.
- **Clock skew in TTL expiry:** Expiring deduplication keys too aggressively (for example, 5 minutes) when an upstream retry queue or partner webhook retries for 24 hours re-opens duplicate execution.

## Revision Exercise

> [!example] Exercise: Spotting Two Subtle Bugs in an Event Worker
> An engineer writes a Kafka consumer that credits loyalty points when an `OrderCompleted` event arrives:
> 1. Read message from Kafka and immediately commit the Kafka offset.
> 2. Check Redis cache: `if redis.exists(event_id): return`.
> 3. Run `UPDATE loyalty SET points = points + 100 WHERE user_id = ?` in PostgreSQL.
> 4. Set `redis.set(event_id, "1", ex=3600)`.
>
> Identify the delivery semantic bug in Step 1 and the two race/durability bugs across Steps 2–4, and propose a clean fix.

> [!example]- Solution
> - **Step 1 bug (at-most-once loss):** Committing the Kafka offset *before* processing means if the worker crashes between Step 1 and Step 3, Kafka will never redeliver the message and the customer permanently loses their points. **Fix:** Commit offsets only *after* the PostgreSQL transaction commits.
> - **Steps 2–4 race condition & split-store bug:**
>   1. Two concurrent workers (or a rebalance redelivery) can both see `redis.exists(event_id) == false` and both add 100 points.
>   2. If the worker crashes between Step 3 (Postgres commit) and Step 4 (Redis set), or if Redis evicts the key under memory pressure or after 1 hour, a redelivery adds 100 points a second time.
> - **Clean fix:** Store `event_id` in a `processed_events` table inside the **same PostgreSQL database** as `loyalty`. In one ACID transaction, run `INSERT INTO processed_events (event_id) VALUES (...) ON CONFLICT DO NOTHING`; only execute the `UPDATE loyalty` if 1 row was inserted, commit PostgreSQL, and then commit the Kafka offset.

## Related Notes

- [[Saga Pattern]] — Relies directly on transactional outbox and idempotent compensations.
- [[Two-Phase Commit]] — Why atomic cross-system commits are avoided in favour of outbox + idempotency.
- [[Kafka]] — Producer idempotency, consumer offset commits, and at-least-once streaming pipelines.
- [[System_Design - HLD/Notification Service|Notification Service]] — High-volume fan-out requiring deduplication, backoff, and DLQs.
- [[System_Design - HLD/Distributed Job Scheduler|Distributed Job Scheduler]] — Leases, retries, and idempotent job execution.
- [[System_Design - HLD/Order Management System|Order Management System]] — Idempotency keys across checkout, payment, and inventory services.
- [[System_Design - HLD/Accommodation Booking System|Accommodation Booking System]] — Practical payment idempotency and reconciliation workflow.

## References & Useful Links

[^stripe-idem]: [Stripe API Documentation: Idempotent Requests](https://docs.stripe.com/api/idempotent_requests) — Industry-standard design of client-supplied `Idempotency-Key` headers, saved response replay, and payload mismatch protection.
[^microservices-outbox]: [Microservices.io: Pattern — Transactional Outbox (Chris Richardson)](https://microservices.io/patterns/data/transactional-outbox.html) — Eliminating dual writes between a local relational database and a message broker using an outbox table and message relay.
[^debezium-outbox]: [Debezium Documentation: Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html) — Log-tailing Change Data Capture (CDC) transformation for streaming database outbox rows into event topics.
[^aws-backoff]: [Marc Brooker (2015), *Exponential Backoff And Jitter*, AWS Architecture Blog](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) — Analytical and simulation comparison of No Jitter, Full Jitter, Equal Jitter, and Decorrelated Jitter under contention.
