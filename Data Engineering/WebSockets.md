---
tags:
  - system-design
  - backend
---

## Overview

Traditional HTTP follows a strict **request-response** cycle: the client speaks first, the server replies once, and the server cannot push a new message until the client asks again. **WebSockets** (standardized in RFC 6455) turn a single TCP connection into a persistent, **full-duplex** channel where both client and server can send frames independently at any moment with minimal framing overhead.[^rfc6455][^mdn-ws]

Think of standard HTTP requests as mailing postcards back and forth (each card needs a full address header), whereas a WebSocket is an open phone call: you dial once via an HTTP handshake, then both parties talk simultaneously until either side hangs up. This low-latency bidirectionality powers chat applications, live order tracking, multiplayer games, financial order books, and real-time collaborative editors.

## Protocol Mechanics

### 1. HTTP/1.1 Upgrade Handshake

Every WebSocket connection begins as a normal HTTP/1.1 `GET` request so it can pass through port 80/443 and existing TLS termination infrastructure.[^rfc6455] The client asks to switch protocols using `Upgrade: websocket` and a random 16-byte Base64 nonce (`Sec-WebSocket-Key`):

```http
GET /ws/orders/123 HTTP/1.1
Host: api.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

To prove the server genuinely understands WebSockets (and prevent naive HTTP caching proxies from replaying a stale response), the server concatenates `Sec-WebSocket-Key` with the fixed RFC 6455 GUID `258EAFA5-E914-47DA-95CA-C5AB0DC85B11`, hashes the result with SHA-1, Base64-encodes it, and replies with `101 Switching Protocols`:[^rfc6455]

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

Once `101` is received, HTTP framing ends permanently on that TCP socket. Both endpoints now exchange raw **WebSocket frames**.

### 2. Full-Duplex Framing and Heartbeats (Ping/Pong)

Instead of repeating hundreds of bytes of HTTP headers, cookies, and status lines on every message, a WebSocket data frame adds only **2 to 14 bytes** of header overhead (opcode, payload length, and a 4-byte masking key on client-to-server frames to prevent cache poisoning on misbehaving transparent proxies).[^rfc6455]

Key control and data opcodes defined by RFC 6455:
- **Text (`0x1`) & Binary (`0x2`):** Application payloads (UTF-8 strings or arbitrary binary such as Protocol Buffers).
- **Close (`0x8`):** Clean shutdown handshake with an optional status code (e.g., `1000` normal closure, `1001` going away).
- **Ping (`0x9`) & Pong (`0xA`):** Application-level heartbeat frames. When either peer sends a `Ping`, the receiver must reply with a `Pong` echoing the payload.[^rfc6455]

**Why Ping/Pong heartbeats are mandatory in production:**
1. **Detecting half-open connections:** If a mobile user enters a tunnel or a laptop sleeps, no TCP `FIN` or `RST` packet reaches the server. Without periodic heartbeats (e.g., every 25–30 seconds with a 10-second timeout), dead connections leak memory and file descriptors for hours.
2. **Keeping NATs and load balancers open:** Cloud load balancers and corporate firewalls typically drop idle TCP connections after 60–300 seconds of silence. Heartbeats reset those idle timers.

```mermaid
sequenceDiagram
    participant C as "Client (Browser / App)"
    participant S as "WebSocket Server"

    C->>S: "HTTP GET /ws (Upgrade: websocket, Sec-WebSocket-Key)"
    S-->>C: "HTTP 101 Switching Protocols (Sec-WebSocket-Accept)"
    Note over C,S: "TCP socket upgraded to full-duplex WebSocket frames"
    C->>S: "Frame (Text): subscribe order_123"
    S-->>C: "Frame (Text): status = PICKED_UP"
    S-->>C: "Frame (Text): driver_location = (12.97, 77.59)"
    C->>S: "Frame (Text): send_message to driver"
    S->>C: "Control Frame: Ping (heartbeat)"
    C-->>S: "Control Frame: Pong (alive)"
    C->>S: "Control Frame: Close (1000)"
    S-->>C: "Control Frame: Close (1000)"
```

## Head-to-Head: WebSockets vs SSE vs Long Polling vs Short Polling

Not every real-time feature needs WebSockets. Choosing the simplest protocol that fits your directionality and latency needs avoids unnecessary stateful infrastructure.

| Dimension | Short Polling | Long Polling | Server-Sent Events (SSE) | WebSockets |
|---|---|---|---|---|
| **Directionality** | Client-initiated request/response | Client-initiated request/response | Unidirectional (Server to Client)[^mdn-sse] | Full-duplex (Bidirectional)[^rfc6455] |
| **Underlying Protocol** | Standard HTTP | Standard HTTP | Standard HTTP/1.1 or HTTP/2 (`text/event-stream`)[^mdn-sse] | Custom framing over TCP after HTTP Upgrade |
| **Data Format** | Text or Binary | Text or Binary | UTF-8 Text only[^mdn-sse] | UTF-8 Text and Binary |
| **Header Overhead** | High (full HTTP headers every tick) | Moderate (headers per event/timeout) | Low after initial `GET` | Very low (2–14 bytes per frame) |
| **Auto-Reconnect & Resume** | App-managed | App-managed | Built into browser `EventSource` with `Last-Event-ID`[^mdn-sse] | Must implement manually (backoff + cursor sync) |
| **HTTP/2 Multiplexing** | Yes | Yes | Yes (avoids HTTP/1.1 6-connection-per-origin browser limit) | No (dedicated TCP socket; RFC 8441 adds H2 bootstrap) |
| **Proxy / Firewall Friendliness** | Excellent | Good | Good (watch response buffering on proxies) | Moderate (some corporate proxies strip `Upgrade`) |
| **Best Fit** | Low-frequency status checks | Legacy fallback when push is blocked | Live feeds, stock tickers, LLM token streaming, order status updates | Chat, multiplayer games, collaborative editing, bidirectional telemetry |

```mermaid
sequenceDiagram
    participant C as "Client"
    participant S as "Server"

    Note over C,S: "1. Short Polling (wasteful empty responses)"
    C->>S: "GET /updates"
    S-->>C: "200 OK (empty)"
    C->>S: "GET /updates (5s later)"
    S-->>C: "200 OK (event 1)"

    Note over C,S: "2. Long Polling (hold request until event or timeout)"
    C->>S: "GET /updates"
    Note right of S: "Server holds request open..."
    S-->>C: "200 OK (event 1)"
    C->>S: "GET /updates (immediately re-issue)"

    Note over C,S: "3. Server-Sent Events (one-way HTTP stream)"
    C->>S: "GET /stream (Accept: text/event-stream)"
    S-->>C: "200 OK (keep-alive stream)"
    S-->>C: "data: event 1"
    S-->>C: "data: event 2"

    Note over C,S: "4. WebSocket (full-duplex persistent socket)"
    C->>S: "HTTP Upgrade: websocket"
    S-->>C: "101 Switching Protocols"
    C->>S: "Client frame (edit / message)"
    S-->>C: "Server frame (push update)"
```

## Scaling Stateful WebSocket Connections

Unlike stateless [[REST]] APIs where any server behind a round-robin load balancer can handle any request, WebSockets are **stateful**: a specific TCP connection lives inside the memory of one specific server process for minutes or hours. Scaling from 10,000 to millions of concurrent connections introduces four distinct engineering challenges.

### 1. Memory and File Descriptor Limits

Every open WebSocket consumes:
- One OS **file descriptor (FD)** (Linux defaults to 1,024 per process; production gateways raise `ulimit -n` and kernel `fs.file-max` / `net.core.somaxconn` to hundreds of thousands or millions).
- Kernel TCP send/receive buffers (tunable down to ~4–16 KB per direction for idle sockets).
- Application-layer memory (TLS session state, user session metadata, read/write buffers, language runtime goroutine/event-loop state).

Event-driven runtimes (Go goroutines, Rust Tokio, Node.js, Netty/epoll) are strongly preferred over thread-per-connection models because spawning 100,000 OS threads exhausts RAM on thread stacks alone.

### 2. Sticky Sessions and Connection Draining

During the HTTP Upgrade handshake (and if a protocol fallback like Socket.IO long-polling is used), requests from the same client must land on the same backend instance (**sticky sessions** via cookie or IP hash). More importantly, **deployments** become delicate: restarting a WebSocket node drops tens of thousands of live clients simultaneously.

- **Graceful draining:** Stop accepting new handshakes on the retiring node, send WebSocket `Close` frames in staggered batches over 30–120 seconds, and require clients to reconnect using **exponential backoff with random jitter** so you do not trigger a thundering herd against auth services and remaining nodes.

### 3. API Gateway Termination vs Direct Fleet

Modern architectures often separate **connection management** from **business logic**:
- A dedicated **WebSocket Gateway tier** (or managed cloud WebSocket API Gateway) terminates TLS, validates JWTs during handshake, maintains the open TCP sockets, runs Ping/Pong heartbeats, and stores `connection_id -> gateway_node` mappings.
- Stateless backend microservices handle domain logic via standard RPC/HTTP or event streams without ever holding open client sockets.

### 4. Cross-Node Routing: Consistent Hashing and Pub/Sub Fan-Out

When User A is connected to **WS Server 1** and sends a message to User B connected to **WS Server 2**, Server 1 does not hold User B's socket. Two complementary patterns solve cross-node delivery:

1. **Pub/Sub Backplane (Fan-out):** Every WS server subscribes to a low-latency broker (Redis Pub/Sub, NATS, or partitioned [[Kafka]] topics) for the rooms, channels, or user IDs currently connected to it. When an event occurs for `order_123`, the backend publishes to channel `order:123`; only the WS servers hosting subscribers to `order:123` receive the message and push frames down their local sockets.
2. **Consistent Hashing + Connection Registry:** For stateful rooms (e.g., a collaborative document or game lobby), route all participants for `doc_42` to the same WS shard using [[System_Design - HLD/Consistent Hashing|Consistent Hashing]], keeping room-level fan-out local in memory while storing a lightweight `user_id -> server_id` registry in Redis for direct user notifications.

```mermaid
flowchart LR
    UA["Client A (User 1)"]
    UB["Client B (User 2)"]
    LB["L4/L7 Load Balancer (TLS Termination)"]
    WS1["WS Gateway Node 1 (holds User 1 socket)"]
    WS2["WS Gateway Node 2 (holds User 2 socket)"]
    Reg[("Connection Registry (Redis: user_id to node)")]
    PubSub["Pub/Sub Backplane (Redis Pub/Sub / NATS / Kafka)"]
    Svc["Stateless Domain Service (Chat / Tracking / Editor)"]

    UA <--> LB
    UB <--> LB
    LB <--> WS1
    LB <--> WS2
    WS1 -->|"Inbound message"| Svc
    WS1 -.->|"Register / heartbeat"| Reg
    WS2 -.->|"Register / heartbeat"| Reg
    Svc -->|"Publish to channel:user_2"| PubSub
    PubSub -->|"Deliver to subscribed node"| WS2
    WS2 -->|"Push WS frame"| UB
```

## Worked Example: Sizing a WebSocket Fleet for 1 Million Concurrent Users

Suppose you are designing the live-tracking push tier for a platform with $C = 1{,}000{,}000$ concurrent connected mobile clients.

**Inputs:**
- Concurrent connections: $C = 1{,}000{,}000$
- Estimated memory per connection (kernel TCP buffers + TLS state + Go/Rust app state): $M_{\text{conn}} = 24\text{ KB}$
- Usable RAM budget per gateway instance (leaving headroom for OS, page cache, and burst buffers): $M_{\text{node}} = 16\text{ GB}$ (16,777,216 KB)
- Practical connection cap per node (for blast-radius isolation and fast deploys): $C_{\text{cap}} = 100{,}000$ connections/node
- Average outbound update rate: 1 message every 5 seconds per user, payload + frame size = 200 bytes

**Step 1: Total memory footprint across the fleet.**

$$
M_{\text{total}} = C \times M_{\text{conn}} = 1{,}000{,}000 \times 24\text{ KB} = 24{,}000{,}000\text{ KB} \approx 22.9\text{ GB}
$$

**Step 2: Minimum nodes by memory vs blast-radius cap (plus $N+2$ redundancy).**

$$
N_{\text{mem}} = \left\lceil \frac{22.9\text{ GB}}{16\text{ GB}} \right\rceil = 2\text{ nodes}
$$

$$
N_{\text{cap}} = \left\lceil \frac{1{,}000{,}000}{100{,}000} \right\rceil = 10\text{ nodes}
$$

**Step 3: Aggregate outbound message rate and bandwidth.**

$$
R_{\text{msg}} = \frac{1{,}000{,}000}{5\text{ s}} = 200{,}000\text{ messages/s}
$$

$$
B_{\text{out}} = 200{,}000 \times 200\text{ bytes/s} = 40{,}000{,}000\text{ bytes/s} \approx 320\text{ Mbps}
$$

Memory alone could fit 1 million connections on just 2 large machines, **but** putting 500,000 live sockets on one host creates an unacceptable blast radius: a single node crash triggers a 500,000-client reconnect storm. Running **12 nodes** (10 active at ~85k–100k connections each plus 2 headroom nodes for rolling deploys and failover) keeps CPU, NIC bandwidth (~32 Mbps/node), and reconnect storms safely bounded.

## Limitations & Common Pitfalls

- **No built-in message durability or delivery guarantees:** A WebSocket is just a transport pipe over TCP. If a client disconnects for 15 seconds while passing through an elevator, messages sent during that gap are lost unless your application assigns monotonically increasing sequence IDs and fetches missed events on reconnect (catch-up sync).
- **Authentication expiry on long-lived sockets:** Auth tokens (such as short-lived JWTs) are normally checked only during the initial HTTP Upgrade handshake. If a user's session is revoked or permissions change mid-connection, the server must either re-authenticate periodically over the socket or actively close the connection upon a revocation event.
- **Slow consumers and backpressure:** If a client is on a congested cellular network and stops reading frames, the server's outbound send buffer grows until the process runs out of memory (OOM). Always enforce bounded per-connection send queues and drop/disconnect slow consumers (letting them resync a fresh snapshot on reconnect).
- **Overusing WebSockets when SSE is better:** For unidirectional streams like live order status updates, notification banners, or streaming LLM responses, **Server-Sent Events** gives you standard HTTP/2 multiplexing, simpler load balancing, and automatic browser reconnection with `Last-Event-ID` for free.

## Revision Exercise

> [!example] Exercise: Choosing a Protocol and Handling Reconnect Storms
> You are building two features for a real-time logistics platform:
> 1. **Customer live map:** Customers watch a courier's GPS pin and order status updates (`PACKED`, `OUT_FOR_DELIVERY`, `ARRIVING`) on their phone. Customers do not stream high-frequency data back to the server.
> 2. **Dispatcher-to-courier live chat:** Dispatchers and couriers exchange instant messages, typing indicators, and read receipts simultaneously.
>
> **Questions:**
> 1. Which transport protocol would you pick for Feature 1 vs Feature 2, and why?
> 2. During a deployment of your WebSocket gateway fleet, one node holding 80,000 connections is terminated abruptly. Explain two failure modes that happen immediately afterward and how to prevent them.

> [!tip]- Solution
> 1. **Protocol choice:**
>    - **Feature 1 (Customer live map):** **Server-Sent Events (SSE)** over HTTP/2 is usually the cleanest choice because updates flow strictly server-to-client, `EventSource` natively reconnects with `Last-Event-ID`, and standard HTTP gateways/CDNs handle it easily. (WebSockets are also reasonable if you already run a WebSocket gateway for other bidirectional features on the same screen.)
>    - **Feature 2 (Live chat):** **WebSockets** are ideal because communication is truly full-duplex (both sides send frequent messages, typing indicators, and acknowledgments) and low per-frame overhead matters.
> 2. **Abrupt termination failure modes and mitigations:**
>    - **Reconnect thundering herd:** All 80,000 clients detect socket closure simultaneously and retry the HTTP Upgrade handshake + JWT/DB auth at the exact same millisecond, overwhelming the auth service and remaining gateway nodes. *Mitigation:* Graceful staggered `Close` draining during planned deploys, plus client-side **exponential backoff with random jitter** on disconnect.
>    - **Missed in-flight messages:** Messages published during the brief disconnect window are lost by the dead TCP pipe. *Mitigation:* Persist messages with monotonic sequence numbers/offsets and have the client send `last_seen_seq` upon reconnecting to replay missed events before resuming live frames.

## Related Notes

- [[System_Design - HLD/Order State Orchestration and Live Tracking|Order State Orchestration and Live Tracking]] — Real-world application of WebSockets vs SSE for live courier tracking and order state transitions.
- [[System_Design - HLD/Collaborative Document Editor|Collaborative Document Editor]] — Using WebSockets alongside [[OT vs CRDT]] to broadcast low-latency document edits.
- [[System_Design - HLD/Consistent Hashing|Consistent Hashing]] — Partitioning stateful WebSocket rooms or channels across gateway nodes with minimal churn.
- [[Kafka]] — Durable event log used behind WebSocket gateways to decouple producers and support catch-up replay.
- [[REST]] — Stateless HTTP request-response architecture that WebSockets complement rather than replace.
- [[Tail Latency]] — Why slow consumers, GC pauses, and reconnect bursts degrade p99 push latency.

## References & Useful Links

[^rfc6455]: [IETF RFC 6455: The WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455) — Official specification covering the HTTP Upgrade handshake, `Sec-WebSocket-Accept` computation, binary framing, masking, and Ping/Pong control frames.
[^mdn-ws]: [MDN Web Docs: The WebSocket API](https://developer.mozilla.org/docs/Web/API/WebSockets_API) — Browser client API, lifecycle states, and practical guidance for WebSocket applications.
[^mdn-sse]: [MDN Web Docs: Using Server-Sent Events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events) — `EventSource` interface, `text/event-stream` framing, automatic reconnection, and `Last-Event-ID` resumption.
