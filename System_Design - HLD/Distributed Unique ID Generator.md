---
tags:
  - system-design
  - hld
  - backend
  - distributed-systems
---

A distributed unique ID generator produces globally unique, compact, roughly time-ordered numeric identifiers across many independent servers without a central bottleneck.

Back to [[Action-Plan Kanban#HLD|HLD]].

## Understand the Problem & Design Scope

Why can't we just use a relational database's `AUTO_INCREMENT` primary key? On a single database server, `AUTO_INCREMENT` works well. Once your system is sharded across dozens of database instances and multiple datacenters, a single database cannot generate IDs fast enough, becomes a single point of failure (SPOF), and forces cross-network round-trips on every write.

**Target requirements:**

- **Globally unique:** No two generated IDs ever collide across any server or datacenter.
- **Numeric only:** IDs contain only digits (`0–9`), not alphanumeric strings.
- **Fits in 64 bits:** Compact enough for `BIGINT` / `int64` database primary keys and indexes.
- **Roughly ordered by time:** IDs generated later are larger than earlier IDs (enabling chronological sorting and append-friendly B+ Tree inserts).
- **High throughput & availability:** At least $10{,}000$ IDs/sec with low latency and no single point of failure.

## High-Level Design Options & Tradeoffs

Four classic architectures exist for distributed ID generation:

![[Excalidraw/Unique ID Generator - Approach Comparison.excalidraw|700]]

### 1. Multi-Master Replication

Use $k$ database servers (where $k$ is the number of active database masters) and set each server's auto-increment step to $k$:

- Server 1 generates: `1, 1 + k, 1 + 2k, ...`
- Server 2 generates: `2, 2 + k, 2 + 2k, ...`

**Why it falls short:**
- Hard to scale cleanly across multiple datacenters.
- **Not globally time-ordered:** Server 1 might emit `1001` at 12:00:05 while slower Server 2 emits `100` at 12:00:06.
- Adding or removing database servers breaks the stride invariant and risks collisions or messy renumbering.

### 2. UUID (128-Bit)

A **UUID** (Universally Unique Identifier) is a 128-bit number (commonly rendered as a 36-character hex string) that each application server generates locally with virtually zero chance of collision.

**Pros:**
- **Zero coordination:** Any server generates IDs independently with zero network calls.
- **Trivial horizontal scaling:** Adding servers adds instant capacity.

**Why it fails our exact requirements:**
- **Too large:** 128 bits violates the **64-bit** requirement (doubling index/foreign-key storage size).
- **Not numeric-only:** Standard UUID strings include hex letters and hyphens (though raw 128-bit integers exist, they still exceed 64 bits).
- **Not time-ordered (UUIDv4):** Random UUIDv4 inserts land at random leaf pages in B+ Tree primary-key indexes (see [[Database Indexing]]), causing frequent page splits and cache churn. *(Note: modern **UUIDv7** standardized in RFC 9562 embeds a 48-bit millisecond timestamp to fix B+ Tree ordering without coordination, though it remains 128 bits wide.)*[^rfc9562]

### 3. Ticket Server

Dedicate a centralized database (`TicketServer`) with `REPLACE INTO` / `AUTO_INCREMENT` solely to hand out unique numbers (or ranges of numbers) to application servers.

- **Pros:** Produces clean numeric IDs, simple to build for small-to-medium systems.
- **Cons:** A single ticket server is a **single point of failure**. Adding multiple ticket servers requires cross-server synchronization or pre-allocated ranges, reintroducing multi-master complexity.

### 4. Snowflake 64-Bit ID Approach (Selected)

Instead of asking a central database for the next number, divide a **64-bit integer** into fixed bit fields so every node generates globally unique, time-sortable 64-bit integers **locally in memory** with zero inter-node coordination per request.[^snowflake]

| Approach | 64-bit | Numeric Only | Time-Ordered | No SPOF | Cross-DC Scale |
|---|---|---|---|---|---|
| Multi-Master (`+k`) | Yes | Yes | No | Partial | Poor |
| UUIDv4 (128-bit) | **No** (128-bit) | String/128-bit | No | Yes | Excellent |
| Ticket Server | Yes | Yes | Mostly | **No** (SPOF) | Poor |
| **Snowflake (64-bit)** | **Yes** | **Yes** | **Yes** | **Yes** | **Excellent** |

## Design Deep Dive: Snowflake 64-Bit Bit Layout

Every Snowflake ID packs five fields from most significant bit (MSB, bit `63`) to least significant bit (LSB, bit `0`):[^snowflake]

![[Excalidraw/Unique ID Generator - Snowflake 64-Bit Layout.excalidraw|700]]

### Field Capacities & Math

1. **Sign bit (1 bit, bit `63`):** Always `0` so the value is always a positive signed 64-bit integer (`BIGINT` / `int64`).
2. **Timestamp (41 bits, bits `62..22`):** Milliseconds elapsed since a chosen **custom epoch** (for example, `2020-01-01T00:00:00Z` instead of Unix 1970, so none of your 69 years are wasted on the past).

$$
2^{41} - 1\text{ ms} = 2{,}199{,}023{,}255{,}551\text{ ms} \approx 69.7\text{ years}
$$

3. **Datacenter ID (5 bits, bits `21..17`):**

$$
2^5 = 32\text{ datacenters}
$$

4. **Machine ID (5 bits, bits `16..12`):**

$$
2^5 = 32\text{ machines per datacenter} \quad (32 \times 32 = 1{,}024\text{ total generators})
$$

5. **Sequence number (12 bits, bits `11..0`):** Counter incremented for IDs generated within the *same* millisecond on the *same* machine, and reset to `0` when the millisecond advances:

$$
2^{12} = 4{,}096\text{ IDs/ms per machine} = 4{,}096{,}000\text{ IDs/sec per machine}
$$

Far beyond the $10{,}000$ IDs/sec requirement — even a single generator can emit over 4 million IDs per second.

### Worked Example: Bit-Packing an ID

**Inputs:** `timestamp_ms = 1000` (1 second after custom epoch), `datacenter_id = 3`, `machine_id = 7`, `sequence = 12`.

Shift each field into its bit slot and bitwise-OR them together:

$$
\text{ID} = (\text{timestamp\_ms} \ll 22) \mid (\text{datacenter\_id} \ll 17) \mid (\text{machine\_id} \ll 12) \mid \text{sequence}
$$

1. **Timestamp contribution:**

$$
1000 \times 2^{22} = 1000 \times 4{,}194{,}304 = 4{,}194{,}304{,}000
$$

2. **Datacenter contribution:**

$$
3 \times 2^{17} = 3 \times 131{,}072 = 393{,}216
$$

3. **Machine contribution:**

$$
7 \times 2^{12} = 7 \times 4{,}096 = 28{,}672
$$

4. **Sequence contribution & final sum:**

$$
4{,}194{,}304{,}000 + 393{,}216 + 28{,}672 + 12 = 4{,}194{,}725{,}900
$$

Because the timestamp occupies the highest bits (`62..22`), sorting IDs numerically automatically sorts records chronologically.

### Core Generator Sketch (Python)

```python
import threading
import time

class SnowflakeGenerator:
    def __init__(self, datacenter_id: int, machine_id: int, epoch_ms: int = 1577836800000):
        assert 0 <= datacenter_id < 32
        assert 0 <= machine_id < 32
        self.datacenter_id = datacenter_id
        self.machine_id = machine_id
        self.epoch_ms = epoch_ms
        self.sequence = 0
        self.last_ts = -1
        self._lock = threading.Lock()

    def _now_ms(self) -> int:
        return int(time.time() * 1000)

    def next_id(self) -> int:
        with self._lock:
            ts = self._now_ms()
            if ts < self.last_ts:
                raise RuntimeError(f"Clock moved backwards by {self.last_ts - ts} ms")

            if ts == self.last_ts:
                self.sequence = (self.sequence + 1) & 0xFFF  # 12-bit mask (4095)
                if self.sequence == 0:
                    while ts <= self.last_ts:
                        ts = self._now_ms()
            else:
                self.sequence = 0

            self.last_ts = ts
            return (
                ((ts - self.epoch_ms) << 22)
                | (self.datacenter_id << 17)
                | (self.machine_id << 12)
                | self.sequence
            )
```

## Production Concerns & Wrap-Up

1. **Clock Synchronization & NTP Backward Jumps:**
   - Snowflake assumes physical clocks on each server never move backward. In practice, Network Time Protocol (NTP) adjustments can step a server's clock backward by milliseconds, risking duplicate IDs.
   - **Mitigations:**
     - For **tiny backward drift** (e.g., $\le 5\text{ ms}$), sleep briefly until `now_ms >= last_ts`.
     - For **larger backward jumps**, refuse ID generation on that node, raise an alert, and let the load balancer route traffic to healthy nodes.
     - Use a monotonic clock source after startup (`last_ts` anchored to wall clock at boot) or reserve a spare worker/epoch bit to increment on clock regression.
2. **Tuning Bit Allocation:**
   - The `41 + 10 + 12` split is not rigid. A low-concurrency app that wants IDs to last hundreds of years can shrink `sequence` (say from 12 to 8 bits) and give those 4 bits to `timestamp` (increasing lifespan $16\times$ to over $1{,}100$ years!).
3. **Assigning Unique `(datacenter_id, machine_id)` Pairs:**
   - If two nodes accidentally boot with the same `(datacenter_id, machine_id)`, they can emit identical IDs in the same millisecond.
   - Assign node IDs automatically at startup using a coordination service (ZooKeeper, etcd, or a database lease table) rather than hand-edited config files.
4. **High Availability:**
   - Because each generator is stateless during normal requests, deploy multiple generator instances behind a load balancer — or embed the generator directly inside application servers as a library.

## Revision Exercise

Your service will run in only **2 datacenters** with at most **16 machines per datacenter**, needs **at most 256 IDs/ms per machine**, and must last **more than 200 years**. How can you rebalance Snowflake's 63 non-sign bits?

> [!example]- Check your answer
> - Datacenter ID needs only $1\text{ bit}$ ($2^1 = 2$ DCs).
> - Machine ID needs $4\text{ bits}$ ($2^4 = 16$ machines/DC).
> - Sequence needs $8\text{ bits}$ ($2^8 = 256$ IDs/ms/machine).
> - That leaves $63 - (1 + 4 + 8) = 50\text{ bits}$ for the timestamp ($2^{50} - 1\text{ ms} \approx 35{,}700\text{ years}$), or you can keep 43 timestamp bits ($\approx 278\text{ years}$) and leave extra headroom in machine/sequence bits for future growth.

## Related Notes

- [[Database Indexing]] — Why monotonically increasing IDs prevent B+ Tree page-split fragmentation.
- [[Database Sharding]] — Using time-ordered IDs or shard-aware keys across partitions.
- [[Delivery Semantics and Idempotency]] — Using unique IDs as idempotency keys across retries.
- [[System_Design - HLD/Consistent Hashing|Consistent Hashing]] — Partitioning records evenly across storage nodes.
- [[System_Design - HLD/Distributed Job Scheduler|Distributed Job Scheduler]] — Another system relying on unique job/run IDs and clock awareness.

## References & Useful Links

[^snowflake]: [Twitter Engineering Blog — Announcing Snowflake (2010)](https://blog.x.com/engineering/en_us/a/2010/announcing-snowflake) — Original design of the 64-bit time + worker + sequence ID format for distributed sharded storage.
[^rfc9562]: [IETF RFC 9562 — Universally Unique IDentifiers (UUIDs)](https://www.rfc-editor.org/rfc/rfc9562) — Official specification defining 128-bit UUID layouts, including time-ordered UUIDv7.
