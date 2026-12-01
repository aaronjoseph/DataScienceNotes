---
tags:
  - system-design
  - data-engineering
  - backend
  - distributed-systems
---

## Overview

When two backend services communicate asynchronously, they often need a broker that can route messages flexibly, balance variable-duration tasks across competing workers, retry failures cleanly, and discard each message once a worker finishes processing it. **RabbitMQ** is an open-source, general-purpose message broker implementing the **AMQP 0-9-1** (Advanced Message Queuing Protocol) model[^amqp-concepts].

Unlike [[Kafka]]—which acts as a durable append-only commit log where consumers pull at their own pace and track offsets themselves ("dumb broker, smart consumer")—RabbitMQ follows a **"smart broker, dumb consumer"** architecture. The broker handles routing rules, tracks per-message delivery and acknowledgement state, actively **pushes** messages to subscribed consumers, and deletes a message from its queue once acknowledged.

## Broker Architecture: AMQP 0-9-1 Model

In AMQP 0-9-1, a producer never publishes directly to a queue. Instead, every message passes through a routing layer inside the broker:[^amqp-concepts]

- **Connection & Channel:** Clients open a long-lived TCP **connection** to the broker and multiplex lightweight virtual **channels** inside that single TCP socket. Each thread or goroutine should use its own channel rather than opening a fresh TCP connection per message.
- **Producer (Publisher):** Publishes a message containing a payload, properties/headers, and a **routing key** to an exchange.
- **Exchange:** A stateless routing agent that receives messages from producers and copies them into zero or more queues according to its exchange type and binding rules.
- **Binding:** A rule connecting an exchange to a queue (or to another exchange), optionally carrying a **binding key** or header match arguments.
- **Queue:** A stateful FIFO buffer (subject to redelivery and priority rules) that stores messages on disk/memory until consumers acknowledge them.
- **Consumer:** Subscribes to a queue and processes delivered messages. Multiple consumers on the same queue form a **competing-consumers** pool where each message goes to only one consumer.
- **Virtual Host (vhost):** A logical namespace isolating exchanges, queues, users, and permissions inside a shared RabbitMQ cluster.

```mermaid
flowchart LR
    P["Producer"] -->|"Publish (routing key + headers)"| EX["Exchange"]
    EX -->|"Binding A"| Q1["Queue: billing"]
    EX -->|"Binding B"| Q2["Queue: notifications"]
    Q1 -->|"Push (basic.consume)"| C1["Worker 1"]
    Q1 -->|"Push (basic.consume)"| C2["Worker 2"]
    Q2 -->|"Push (basic.consume)"| C3["Email Worker"]
    Q1 -.->|"nack (requeue=false) or TTL"| DLX["Dead Letter Exchange (DLX)"]
    DLX --> DLQ["Dead Letter Queue (DLQ)"]
```

## Exchange Types and Routing Mechanics

Exchanges decouple producers from knowing which downstream services care about an event. RabbitMQ provides four core AMQP 0-9-1 exchange types:[^amqp-concepts]

| Exchange Type | Matching Rule | Ignores Routing Key? | Typical Use Case |
|---|---|---|---|
| **Direct** | Exact string match between `routing_key` and `binding_key` | No | Point-to-point task routing, severity-based queues (`error`, `warn`), default nameless exchange (`""`) |
| **Topic** | Dot-delimited wildcard match (`*` = exactly 1 word, `#` = 0 or more words) | No | Selective pub/sub across multi-dimensional event keys (`region.domain.event`) |
| **Fanout** | Copies message to **every** bound queue unconditionally | Yes | Broadcast events (cache invalidation, audit + analytics + notifications) |
| **Headers** | Matches AMQP message header key-value pairs using `x-match: all` or `x-match: any` | Yes | Multi-attribute routing where dot-delimited keys are awkward (format, priority, tenant tier) |

> [!note] The Default Exchange (`""`)
> Every RabbitMQ virtual host has a pre-declared nameless **direct** exchange (`""`). Every newly created queue is automatically bound to it with a binding key equal to the queue's name—which is why tutorials that publish with `exchange=""` and `routing_key="emails"` appear to publish straight to a queue.

### Topic and Multi-Exchange Routing Example

Suppose an e-commerce checkout service publishes order events to a `topic` exchange named `orders.topic` using dot-separated keys of the form `<region>.<entity>.<priority>`:

```mermaid
flowchart LR
    PUB["Checkout Service"] -->|"Key: eu.order.high"| EX["Topic Exchange: orders.topic"]
    EX -->|"eu.order.*"| Q_EU["Queue: eu_fulfillment (MATCH)"]
    EX -->|"#.high"| Q_PRI["Queue: priority_sla (MATCH)"]
    EX -->|"us.#"| Q_US["Queue: us_fulfillment (no match)"]
    EX -->|"*.payment.*"| Q_PAY["Queue: payment_audit (no match)"]
```

- `eu.order.*` matches `eu.order.high` because `*` matches exactly one word (`high`), but would **not** match `eu.order` (missing third word) or `eu.order.high.vip` (too many words).
- `#.high` matches `eu.order.high` (and even `high` alone) because `#` matches zero or more dot-delimited words.
- `us.#` and `*.payment.*` do not match and receive nothing.

For a **headers** exchange, the routing key is ignored and bindings specify arguments such as `{"x-match": "all", "format": "pdf", "region": "eu"}` (all headers must match) or `{"x-match": "any", "tier": "enterprise", "urgent": true}` (at least one header must match).

## Consumption Model: Push vs Pull and Backpressure

### Broker-Driven Push (`basic.consume`) with Prefetch (`basic.qos`)

By default, RabbitMQ uses a **broker-driven push** model over AMQP 0-9-1: a consumer sends `basic.consume` over a persistent TCP channel, and the broker immediately pushes messages as they arrive without waiting for the consumer to poll.

Without flow control, a fast broker will flood a slow consumer's memory buffer until the consumer crashes with an Out-Of-Memory (OOM) error, or starve newly added workers by dumping the entire backlog onto the first worker that connected.

RabbitMQ solves this with **Consumer Prefetch** via `basic.qos(prefetch_count)`:[^consumer-prefetch]

- **How it works:** Setting `prefetch_count = N` tells the broker to keep **at most $N$ unacknowledged messages in flight** to that consumer at any instant. Once the consumer holds $N$ unacked messages, the broker stops pushing to it and routes subsequent messages to idle peers until the consumer sends an `ack` or `nack`.
- **Per-consumer vs channel-wide scope:** Although the raw AMQP 0-9-1 specification defines `basic.qos` at the channel level, RabbitMQ applies `basic.qos(prefetch_count, global=false)` **per consumer** by default (`global=true` applies across the whole channel, which is less efficient in clustered deployments)[^consumer-prefetch].
- **Danger of `prefetch_count = 0`:** Zero means **unlimited**—never leave prefetch unlimited in production when using manual acknowledgements.

### Explicit Pull (`basic.get`)

RabbitMQ also supports an explicit synchronous **pull** method (`basic.get`) that fetches a single message per round-trip. Because every message requires a dedicated request/response network round-trip and cannot pipeline batches, RabbitMQ's documentation explicitly discourages `basic.get` for steady-state consumption; reserve it only for ad-hoc inspection scripts or cron jobs that drain one item at a time.

### Contrast with Kafka's Pull Model

In [[Kafka]], consumers always **pull** batches (`poll()`) at their own pace and track offsets themselves. RabbitMQ's push model achieves lower idle-to-delivery latency and simpler dynamic load balancing across heterogeneous workers (fast workers ack sooner and receive more work), while Kafka's pull model enables aggressive client-side batching, zero-copy streaming, and independent replay across consumer groups.

```mermaid
sequenceDiagram
    participant Q as RabbitMQ Queue
    participant C as Consumer (prefetch=2)
    participant DLX as Dead Letter Exchange

    C->>Q: basic.qos(prefetch_count=2)
    C->>Q: basic.consume(auto_ack=false)
    Q->>C: Push Msg 1 (in-flight: 1)
    Q->>C: Push Msg 2 (in-flight: 2 -> limit reached)
    Note over Q: Msg 3 waits in queue (backpressure active)
    C->>C: Process Msg 1 (succeeds)
    C->>Q: basic.ack(Msg 1)
    Note over Q: Delete Msg 1, in-flight drops to 1
    Q->>C: Push Msg 3 (in-flight: 2)
    C->>C: Process Msg 2 (malformed payload)
    C->>Q: basic.nack(Msg 2, requeue=false)
    Q->>DLX: Route Msg 2 to DLX -> DLQ
```

## Reliability, Acknowledgements, and Queue Types

Because TCP connections can drop mid-flight and brokers can crash, end-to-end at-least-once delivery requires coordinating safety on **both** the publisher and consumer sides:[^confirms]

### 1. Publisher Reliability

- **Durable topology + persistent messages:** Declare exchanges and queues with `durable=true` and publish messages with `delivery_mode=2` (persistent) so messages survive a broker restart.
- **Publisher Confirms:** AMQP transactions (`tx.select` / `tx.commit`) are synchronous and cut throughput dramatically. Instead, enable **Publisher Confirms** (`confirm.select`): the broker sends an asynchronous `basic.ack` back to the publisher once a message is safely routed and persisted (on a quorum of nodes for quorum queues)[^confirms].
- **Handling unroutable messages:** If an exchange has no matching binding, RabbitMQ silently drops the message by default. Set `mandatory=true` (so the broker invokes `basic.return`) or configure an **Alternate Exchange (AE)** to capture unroutable messages for alerting.

### 2. Consumer Acknowledgements

- **`basic.ack`:** Confirms processing succeeded; the broker permanently deletes the message.
- **`basic.nack`:** Negative acknowledgement; supports rejecting multiple messages (`multiple=true`) and choosing `requeue=true` (put back in queue) or `requeue=false` (discard or dead-letter).
- **`basic.reject`:** Like `basic.nack`, but only for a single message (`multiple` not supported).
- **Avoid `auto_ack=true` for critical work:** Auto-ack deletes the message the moment the broker writes it to the socket—if the consumer crashes mid-processing, the message is permanently lost (at-most-once semantics). Always ack *after* durable work completes, and keep handlers idempotent (see [[Delivery Semantics and Idempotency]]).

### 3. Dead Letter Exchanges (DLX)

A queue can be configured with `x-dead-letter-exchange` (and optional `x-dead-letter-routing-key`) so failed messages are routed to a dedicated **Dead Letter Exchange** instead of being silently dropped[^dlx]. A message is dead-lettered when any of three conditions occur:

1. A consumer sends `basic.nack` or `basic.reject` with `requeue=false`.
2. The message's per-message or per-queue **TTL (Time-To-Live)** expires.
3. The queue exceeds its configured `x-max-length` or `x-max-length-bytes` limit (with overflow mode `drop-head`).

> [!tip] Delayed Retries Without Blocking Workers
> RabbitMQ does not ship native per-message retry delays in base AMQP, so teams commonly publish failed transient messages to a short-lived **wait queue** with a TTL (e.g., 30 seconds) whose DLX points back to the main work exchange—while enforcing a retry cap (via `x-death` header count or quorum queue `x-delivery-limit`) before parking poison pills in a final DLQ.

### 4. Quorum Queues vs Classic Queues

| Dimension | Classic Queues | Quorum Queues |
|---|---|---|
| **Replication & HA** | Single-node by default (legacy classic mirrored queues are deprecated/removed in modern RabbitMQ) | Replicated across an odd cluster size (3 or 5 nodes) using the **Raft** consensus algorithm[^quorum-queues] |
| **Durability** | Optional (transient or durable) | Always durable; publisher confirm returns only after a majority (quorum) writes to disk |
| **Failover** | Single node failure makes queue unavailable until node recovers | Automatic leader election among surviving replicas with zero acknowledged data loss |
| **Poison-Pill Protection** | Manual inspection of headers / custom retry logic | Built-in `x-delivery-limit` automatically dead-letters or drops messages after $N$ failed redeliveries |
| **Best Fit** | Ephemeral, transient, low-latency non-critical queues (e.g., RPC reply queues) | Production workloads requiring high availability and strict data safety (default choice for durable queues) |

## RabbitMQ vs Kafka Comparison

| Dimension | RabbitMQ | Apache Kafka |
|---|---|---|
| **Core Abstraction** | Smart message broker (Exchanges $\rightarrow$ Queues) | Distributed append-only commit log (Topics $\rightarrow$ Partitions) |
| **Message Retention** | Deleted immediately upon consumer `ack` | Retained on disk for a configured time/size window (hours, days, or compacted forever) regardless of reads |
| **Consumption Model** | Broker-driven **push** (`basic.consume` + `basic.qos` prefetch); optional slow pull (`basic.get`) | Consumer-driven **pull** (`poll()` batches) with client-managed offsets |
| **Ordering Guarantees** | FIFO within a single queue *only with a single active consumer* (redeliveries or multiple competing consumers break strict order) | Strict total order within a partition even across consumer restarts; keyed hashing preserves per-entity order |
| **Replayability** | Not supported natively on standard queues (once acked, gone; RabbitMQ Streams is a separate log-like type) | First-class: any consumer group can rewind offsets to reprocess historical events |
| **Routing Flexibility** | Very high (`direct`, `topic` wildcards, `fanout`, `headers`, exchange-to-exchange) | Minimal (topic name + partition key); complex routing lives in consumer/stream-processing code |
| **Throughput & Scale** | Tens of thousands of msgs/s per queue; scales via more queues and federated/sharded topologies | Millions of msgs/s via sequential disk I/O, OS PageCache, zero-copy `sendfile`, and partition parallelism |
| **Consumer Scaling** | Add competing workers freely to one queue (no partition ceiling) | Capped by partition count $P$ per consumer group |
| **When to Choose** | Background job/task queues, complex routing rules, per-message ack/nack/TTL/priority, heterogeneous worker speeds | High-throughput event streaming, event sourcing, audit/replay, analytics pipelines, multiple independent consumers reading the same stream |

## Worked Example: Prefetch Sizing and Routing Trace

### Part A: Routing Trace on a `topic` Exchange

Suppose `orders.topic` has four bindings:
- `Q1` bound with `eu.order.*`
- `Q2` bound with `#.priority`
- `Q3` bound with `eu.#`
- `Q4` bound with `*.order.standard`

A producer publishes a message with routing key `eu.order.priority`:
1. `Q1` (`eu.order.*`): **Matches** (`*` matches `priority`).
2. `Q2` (`#.priority`): **Matches** (`#` matches `eu.order`).
3. `Q3` (`eu.#`): **Matches** (`#` matches `order.priority`).
4. `Q4` (`*.order.standard`): **Does not match** (`priority` $\neq$ `standard`).

The broker enqueues independent message copies into `Q1`, `Q2`, and `Q3`. If `Q1` crashes or backs up, `Q2` and `Q3` are unaffected (unless broker-wide memory alarms trigger).

### Part B: Sizing `basic.qos` Prefetch Count

**Inputs:**
- Network round-trip time between broker and consumer: $T_{\text{rtt}} = 4\text{ ms}$
- Average consumer processing time per message: $T_{\text{proc}} = 20\text{ ms}$
- Consumer concurrency per channel: $1$ message processed sequentially at a time
- Goal: hide network round-trip latency without hoarding hundreds of messages in consumer RAM

**Step 1: Compute the minimum prefetch needed to saturate a single sequential consumer.**

While the consumer sends an `ack` and waits one $T_{\text{rtt}}$ for the next pushed message, it must have enough buffered work to avoid sitting idle:

$$
N_{\min} = 1 + \frac{T_{\text{rtt}}}{T_{\text{proc}}}
$$

Substituting the inputs:

$$
N_{\min} = 1 + \frac{4\text{ ms}}{20\text{ ms}} = 1.2
$$

**Step 2: Account for tail latency spikes and choose a practical prefetch value.**

Rounding up with a small buffer for network jitter ($2\times$ to $5\times$ safety factor when $T_{\text{proc}}$ is fast and uniform) yields:

$$
N_{\text{chosen}} \in [2, 10]
$$

**Step 3: Contrast with a heavy job worker where $T_{\text{proc}} = 5{,}000\text{ ms}$ (5 seconds).**

$$
N_{\min} = 1 + \frac{4\text{ ms}}{5{,}000\text{ ms}} = 1.0008
$$

**Interpretation:** For fast $20\text{ ms}$ handlers, a prefetch of `5`–`10` eliminates network stalls while keeping memory tiny. For heavy 5-second jobs (such as PDF rendering or ML inference), setting `prefetch_count = 1` prevents a slow worker from hoarding unstarted jobs while faster peers sit idle. Setting `prefetch_count = 500` on a 5-second worker would trap 499 messages in one worker's local buffer for 40 minutes!

## Common Pitfalls & PR Review Checklist

- [ ] **Manual acks enabled?** Verify `auto_ack=false` on every business-critical consumer; ack only *after* database commit or durable side effect completes.
- [ ] **Bounded prefetch set?** Reject `prefetch_count = 0` (unlimited) in production configs; check that `prefetch_count` matches job duration (`1` for slow tasks, `10`–`100` for fast I/O tasks).
- [ ] **No infinite `requeue=true` loops?** Calling `nack(..., requeue=true)` on a deterministic bug (poison pill) creates a tight hot loop burning 100% CPU. Route unrecoverable failures to a DLX (`requeue=false`) or enforce `x-delivery-limit` on a quorum queue.
- [ ] **Publisher confirms enabled for critical events?** Fire-and-forget `basic.publish` can silently drop messages if the broker restarts or TCP buffers reset before flush.
- [ ] **Quorum queues used for durable HA workloads?** Avoid single-node classic queues for financial or order workflows where broker failure cannot lose data.
- [ ] **Channels pooled, not TCP connections per request?** Opening a new AMQP TCP connection per HTTP request causes massive handshake overhead and exhausts broker file descriptors.
- [ ] **No false ordering assumptions?** If strict per-entity ordering is required across multiple workers, a single competing-consumer RabbitMQ queue will **not** preserve order during retries or concurrent processing—consider single-active-consumer queues, sharded queues by key, or [[Kafka]].
- [ ] **Idempotent consumers?** At-least-once delivery means broker failovers and dropped `ack` packets *will* redeliver messages; deduplicate in the consumer (see [[Delivery Semantics and Idempotency]]).

## Revision Exercise

> [!example] Exercise: Debugging a RabbitMQ Worker Outage
> A billing team runs 10 worker instances consuming from a durable queue `invoice.generate`. Each invoice takes 2–8 seconds to render. During a Monday spike, the team notices two incidents:
>
> 1. Worker #1's memory spikes to 95% and OOM-kills, while Workers #2–#10 sit nearly idle despite 20,000 queued messages.
> 2. After restarting Worker #1, a single corrupted invoice JSON causes CPU on all workers to jump to 100%, with 50,000 log lines/minute repeating the exact same `JsonParseException`.
>
> Diagnose both root causes and specify the exact RabbitMQ configuration changes needed to fix them.

> [!example]- Solution
> 1. **Unbounded prefetch (`basic.qos` missing or `prefetch_count = 0`):** Worker #1 connected first and RabbitMQ eagerly pushed thousands of unacknowledged messages into its local buffer before Workers #2–#10 could claim them, exhausting RAM and starving peers. **Fix:** Set `basic.qos(prefetch_count=1)` (or `2`) per consumer so each slow rendering worker holds only 1–2 in-flight jobs at a time and work balances dynamically.
> 2. **Poison-pill requeue loop (`basic.nack` with `requeue=true`):** On `JsonParseException`, the consumer rejected the message back to the head of the queue without a retry limit, so RabbitMQ immediately redelivered it in an infinite tight loop. **Fix:** Use a **quorum queue** with `x-delivery-limit` (e.g., `3`) and configure a **Dead Letter Exchange (`x-dead-letter-exchange`)** routing to a DLQ. For permanent deserialization errors, immediately send `basic.nack(requeue=false)` so the poison pill moves straight to the DLQ for inspection.

## Related Notes

- [[Kafka]] — Pull-based, partitioned commit-log broker for high-throughput streaming and event replay.
- [[Delivery Semantics and Idempotency]] — At-least-once guarantees, idempotent consumers, transactional outbox, and DLQ design.
- [[Saga Pattern]] — Coordinating multi-service workflows over message brokers.
- [[Transaction Boundaries]] — Why you should not publish directly to RabbitMQ inside a database transaction without an outbox.
- [[System_Design - HLD/Notification Service|Notification Service]] — Queue-backed fan-out across email, SMS, and push workers.
- [[System_Design - HLD/Order Management System|Order Management System]] — Decoupling order creation from downstream fulfilment and billing.
- [[CAP Theorem]] — Quorum queues trade availability during minority partitions for Raft consistency and durability.

## References & Useful Links

[^amqp-concepts]: [RabbitMQ Documentation: AMQP 0-9-1 Model Explained](https://www.rabbitmq.com/docs/tutorials/amqp-concepts) — Official guide to producers, exchanges (`direct`, `topic`, `fanout`, `headers`), bindings, queues, and message routing.
[^consumer-prefetch]: [RabbitMQ Documentation: Consumer Prefetch](https://www.rabbitmq.com/docs/consumer-prefetch) — Details `basic.qos` prefetch limits, RabbitMQ's per-consumer vs AMQP channel-global semantics, and backpressure tuning.
[^confirms]: [RabbitMQ Documentation: Consumer Acknowledgements and Publisher Confirms](https://www.rabbitmq.com/docs/confirms) — Authoritative reference for `basic.ack`/`nack`/`reject`, publisher confirms, and data safety guarantees.
[^dlx]: [RabbitMQ Documentation: Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx) — Specification of dead-lettering triggers (`nack`/`reject` without requeue, TTL expiry, queue length overflow) and `x-death` headers.
[^quorum-queues]: [RabbitMQ Documentation: Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues) — Architecture of Raft-backed replicated queues, failover guarantees, and `x-delivery-limit` poison-pill handling.
