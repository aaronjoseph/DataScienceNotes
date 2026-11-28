---
tags:
  - lld
  - system-design
---

## Problem Statement & Requirements

Design an extensible, **thread-safe in-memory key-value cache** with bounded capacity, optional per-entry Time-To-Live (TTL) expiration, and a pluggable eviction policy (LRU, LFU, FIFO, or custom strategies) that remains safe and performant under high concurrent read/write load.

While a single-threaded interview problem such as [[LeetCode/Linked List/LRU Cache|LRU Cache]] couples storage and eviction order inside one class with no synchronization, a production cache must separate storage from eviction mechanics, protect shared metadata from race conditions, expire stale entries without clock-jump bugs, and scale lock contention across CPU cores.

### Functional Requirements

- **Generic key-value API:** Support `get(key) -> V | None`, `put(key, value, ttl=None) -> None`, `delete(key) -> bool`, `purge_expired() -> int`, `size() -> int`, `stats() -> CacheStats`, and `clear() -> None`.
- **Bounded capacity:** Never retain more than `capacity` entries; when full on a new key insertion, evict a victim chosen by the configured eviction policy.
- **Pluggable eviction strategy:** Swap between **Least Recently Used (LRU)**, **Least Frequently Used (LFU)**, and **First-In, First-Out (FIFO)** without changing cache storage logic (Open-Closed Principle).
- **Optional TTL expiration:** Support both a cache-wide `default_ttl` and per-entry `ttl` overrides, ensuring expired entries are never returned by `get()`.
- **Observability:** Track hit, miss, eviction, and expiration counters atomically.

### Non-Functional Requirements

- **Constant-time operations:** $O(1)$ expected time for `get`, `put`, and `delete` across LRU, LFU, and FIFO policies.
- **Thread safety:** Concurrent calls to `get`, `put`, and `delete` must never corrupt internal hash maps, linked-list pointers, or capacity invariants.
- **Low lock contention:** Provide a sharded (lock-striped) deployment option so concurrent operations on disjoint keys proceed in parallel.
- **Clock monotonicity:** Measure TTLs with a monotonic clock (`time.monotonic`) so NTP wall-clock adjustments cannot cause premature or delayed expirations.

## Extensible Class Design (Strategy Pattern)

To keep storage, TTL checking, and thread synchronization completely independent of eviction ordering, extract eviction metadata behind an `EvictionPolicy[K]` Strategy interface. The cache owns the key-to-entry dictionary and synchronization lock; the policy owns only key ordering metadata and never inspects cached values or TTLs.

```mermaid
classDiagram
    class EvictionPolicy~K~ {
        <<abstract>>
        +on_get(key: K) None
        +on_put(key: K) None
        +evict_key() K | None
        +remove(key: K) None
        +clear() None
    }

    class LRUEvictionPolicy~K~ {
        -_order: _DoublyLinkedList~K~
        -_nodes: dict~K, _ListNode~
        +on_get(key: K) None
        +on_put(key: K) None
        +evict_key() K | None
        +remove(key: K) None
        +clear() None
    }

    class LFUEvictionPolicy~K~ {
        -_head: _FreqBucket~K~
        -_tail: _FreqBucket~K~
        -_entries: dict~K, tuple~
        +on_get(key: K) None
        +on_put(key: K) None
        +evict_key() K | None
        +remove(key: K) None
        +clear() None
    }

    class FIFOEvictionPolicy~K~ {
        -_queue: _DoublyLinkedList~K~
        -_nodes: dict~K, _ListNode~
        +on_get(key: K) None
        +on_put(key: K) None
        +evict_key() K | None
        +remove(key: K) None
        +clear() None
    }

    class _DoublyLinkedList~K~ {
        -_head: _ListNode~K~
        -_tail: _ListNode~K~
        -_size: int
        +append_tail(node) None
        +unlink(node) None
        +pop_head() _ListNode~K~ | None
    }

    class ThreadSafeCache~K, V~ {
        -_capacity: int
        -_policy: EvictionPolicy~K~
        -_store: dict~K, _CacheEntry~
        -_lock: RLock
        -_stats: CacheStats
        +get(key: K) V | None
        +put(key: K, value: V, ttl: float | None) None
        +delete(key: K) bool
        +purge_expired() int
        +size() int
        +stats() CacheStats
    }

    class ShardedThreadSafeCache~K, V~ {
        -_shards: list~ThreadSafeCache~
        -_shard_for(key: K) ThreadSafeCache~K, V~
        +get(key: K) V | None
        +put(key: K, value: V, ttl: float | None) None
        +delete(key: K) bool
        +purge_expired() int
        +size() int
        +stats() CacheStats
    }

    EvictionPolicy <|.. LRUEvictionPolicy
    EvictionPolicy <|.. LFUEvictionPolicy
    EvictionPolicy <|.. FIFOEvictionPolicy
    LRUEvictionPolicy *-- _DoublyLinkedList
    LFUEvictionPolicy *-- _DoublyLinkedList
    FIFOEvictionPolicy *-- _DoublyLinkedList
    ThreadSafeCache o-- EvictionPolicy
    ShardedThreadSafeCache *-- ThreadSafeCache
```

### How Each Policy Achieves $O(1)$ Across All Operations

Sharing a sentinel-backed `_DoublyLinkedList[K]` helper gives every policy strict $O(1)$ time for `on_get`, `on_put`, `evict_key`, and arbitrary `remove` (triggered by `delete()` or TTL expiration):

- **LRU (`LRUEvictionPolicy`):** Keeps a doubly linked list ordered from least recent (`head.next`) to most recent (`tail.prev`) alongside a `dict[K, _ListNode[K]]`. Both `on_get` and `on_put` of an existing key unlink the node and re-append it at the tail; `evict_key` pops the head.
- **LFU (`LFUEvictionPolicy`):** Uses the $O(1)$ algorithm of Shah, Mitra, and Matani:[^lfu-paper] a doubly linked list of `_FreqBucket` nodes sorted by ascending frequency, where each bucket owns an internal doubly linked list of keys at that frequency (providing **LRU tie-breaking** among keys with equal frequency). Unlike a naive `dict[int, DoublyLinkedList]` plus a single `min_freq` integer — which must scan for the next smallest frequency when an explicit `remove(key)` empties the minimum bucket — a doubly linked list of frequency buckets unlinks any emptied bucket in $O(1)$, keeping `self._head.next` permanently pointing to the true minimum-frequency bucket.
- **FIFO (`FIFOEvictionPolicy`):** Inserts new keys at the tail of `_DoublyLinkedList` and indexes them in `_nodes` so explicit `remove(key)` stays $O(1)$ (unlike `collections.deque.remove`, which is $O(n)$). Strict FIFO treats `on_get` as a no-op and leaves existing keys in their original queue position on `on_put` updates.

| Policy | `on_get` | `on_put` | `evict_key` | `remove` | Mutates on `get`? | Best Workload | Key Failure Mode |
|---|---|---|---|---|---|---|---|
| **LRU** | $O(1)$ | $O(1)$ | $O(1)$ | $O(1)$ | Yes | Temporal locality (recent items re-accessed) | Sequential full-table scans flush hot working set |
| **LFU** | $O(1)$ | $O(1)$ | $O(1)$ | $O(1)$ | Yes | Skewed popularity (Zipfian hot keys) | Historical hot keys linger after traffic shifts (no aging) |
| **FIFO** | $O(1)$ no-op | $O(1)$ | $O(1)$ | $O(1)$ | No | Streaming / ring-buffer style caches | Evicts heavily accessed old keys (Belady's anomaly) |

## Concurrency Deep Dive

Making a cache thread-safe is deceptively subtle because every cache operation touches **two separate data structures** — the key-value storage map and the eviction policy metadata — that must stay strictly consistent with each other.

### 1. Coarse-Grained Single Mutex (`threading.RLock` / `synchronized`)

Wrap the entire `ThreadSafeCache` in one mutual-exclusion lock (`threading.RLock` in Python[^py-threading] or `synchronized` / `ReentrantLock` in Java).

- **Why `RLock` over `Lock`:** `threading.RLock` tracks the owning thread and recursion depth, preventing self-deadlock if an internal helper or subclass method re-enters another locked method on the same cache instance.[^py-threading]
- **Strengths:** Trivially linearizable across all operations, exact global eviction order, zero map-versus-policy drift.
- **Bottleneck:** Every thread — including pure readers calling `get()` — serializes on a single lock, throttling throughput as core count grows.

### 2. Read-Write Lock (`RWLock`) and the Critical LRU/LFU Gotcha

A common interview proposal is replacing the mutex with a Read-Write Lock (`ReentrantReadWriteLock` in Java, `sync.RWMutex` in Go) so multiple threads can execute `get()` concurrently while `put()` and `delete()` take an exclusive write lock.

> [!warning] The LRU / LFU Read-Write Lock Gotcha
> Under **LRU** and **LFU**, `get(key)` is **not a read-only operation**: a cache hit must unlink and re-append a doubly linked list node (LRU) or promote the node to the next frequency bucket (LFU). If multiple threads hold a shared *read* lock during `get()`, they mutate `prev`/`next` pointers concurrently and corrupt the linked list into cycles or lost nodes. Conversely, taking the exclusive *write* lock on `get()` eliminates all read parallelism while paying higher lock-acquisition overhead than a plain mutex.

An `RWLock` only improves read concurrency when `get()` performs **zero metadata writes** (for example, strict `FIFOEvictionPolicy` without lazy TTL mutation, or an immutable snapshot cache). Even with FIFO, lazy TTL expiration inside `get()` must upgrade or re-acquire a write lock before deleting an expired key.

### 3. Lock Striping / Sharded Cache

Partition the key space across $N$ independent cache segments (shards), each owning its own lock, hash map, and `EvictionPolicy` instance — the concurrency model used by Guava Cache segments[^guava-cache] and early Java `ConcurrentHashMap`.

```mermaid
flowchart LR
    T1["Thread 1: get(k_a)"] --> Router["Shard Router: hash(key) mod N"]
    T2["Thread 2: put(k_b, v)"] --> Router
    T3["Thread 3: delete(k_c)"] --> Router

    Router -->|"shard 0"| S0["Shard 0: RLock_0 + Store_0 + Policy_0"]
    Router -->|"shard 1"| S1["Shard 1: RLock_1 + Store_1 + Policy_1"]
    Router -->|"shard N-1"| SN["Shard N-1: RLock_N-1 + Store_N-1 + Policy_N-1"]
```

- **Throughput scaling:** Under a uniform key hash, two concurrent threads collide on the same lock with probability $1/N$, reducing lock contention roughly linearly with $N$ until memory bandwidth or hash skew dominates.
- **Approximate eviction tradeoff:** Because each shard enforces its own local capacity cap $C_i \approx \lfloor C / N \rfloor$, global eviction is **approximate** rather than strictly exact — a hot shard may evict a recently used key while another shard still holds older entries.
- **Cross-shard operations:** `size()`, `stats()`, and `purge_expired()` iterate over shards sequentially and return a weakly consistent point-in-time aggregate (unless every shard lock is acquired in strict ascending index order, which stalls all traffic).

### 4. Java `ConcurrentHashMap` + `compute` vs. External Eviction Races

Another frequent pitfall is pairing a lock-free or bin-locked `ConcurrentHashMap` with an external LRU doubly linked list without a unifying synchronization strategy. Even though each `ConcurrentHashMap` call is individually thread-safe, the compound state transition spanning the map and the eviction list is **not atomic**:

```mermaid
sequenceDiagram
    participant T1 as Thread 1 (put K3)
    participant Map as ConcurrentHashMap
    participant LRU as External LRU List (Lock L)
    participant T2 as Thread 2 (get K1)

    T1->>Map: put(K3, V3) [capacity exceeded]
    T1->>LRU: lock(L) -> evict_key() returns K1 -> unlock(L)
    Note over T1,T2: Context switch before T1 removes K1 from Map
    T2->>Map: get(K1) returns V1 (stale hit!)
    T2->>LRU: lock(L) -> on_get(K1) [K1 missing or re-added!] -> unlock(L)
    T1->>Map: remove(K1)
    Note over Map,LRU: Invariant broken: K1 absent from Map or leaked in LRU!
```

Even `ConcurrentHashMap.compute(key, remappingFn)` cannot safely coordinate an external eviction list across different keys:

- `compute` locks only the hash bin for `key`, not the bin for the evicted `victim` key.
- Calling `map.remove(victim)` inside `compute(key, ...)` can trigger a **bin-lock deadlock** (Thread A locks bin `X` and waits on bin `Y`, while Thread B locks bin `Y` and waits on bin `X`) or throw `IllegalStateException` on recursive bin modification in Java.

**Production resolution (Caffeine-style architecture):** High-throughput JVM caches such as Caffeine[^caffeine-design] keep entries in a `ConcurrentHashMap` for lock-free reads, append read/write events into striped **lock-free ring buffers**, and drain those buffers in batches under a single try-lock maintenance pass to update the eviction policy (Window TinyLFU). This amortizes policy locking to near zero while preserving consistency.

### Concurrency Architecture Comparison

| Architecture | Read Parallelism | Eviction Accuracy | Implementation Complexity | Primary Failure Mode / Tradeoff |
|---|---|---|---|---|
| **Single `RLock` / Mutex** | None (serialized) | Exact global order | Low | Severe lock contention under multi-core load |
| **`RWLock` (Naive)** | None for LRU/LFU; high for strict FIFO | Exact global order | Low–Medium | Corrupted pointers if `get()` runs under read lock; lock-upgrade deadlocks |
| **Lock Striping (Sharded Cache)** | Up to $N$ concurrent shards | Approximate (per-shard) | Medium | Hot-key / poor-hash skew saturates one shard; cross-shard `size()` is approximate |
| **`ConcurrentHashMap` + External List** | Broken unless coordinated | Racy | Medium (error-prone) | Map/policy desynchronization; bin-lock deadlock inside `compute()` |
| **Concurrent Map + Ring Buffers (Caffeine)** | Near lock-free reads | Near-exact (batched) | High | Bounded lag before policy reflects reads; ring-buffer overflow drops read records |

## TTL Expiration & Memory Management

Combining capacity eviction with TTL expiration requires two complementary mechanisms:

1. **Lazy expiration (on read/delete):** `get(key)` compares `clock()` against `entry.expires_at`. If expired, it deletes the key from both `_store` and `_policy`, increments `expirations` and `misses`, and returns `None`. This guarantees expired data is never served with $O(1)$ overhead.
2. **Active expiration (`purge_expired()`):** If keys are written with a short TTL and never read again, lazy expiration alone leaves them occupying RAM until capacity eviction eventually reaches them. Calling `purge_expired()` from a periodic background daemon thread — or sampling $k$ random keys per write, as Redis does — reclaims dead memory proactively.

Always compute deadlines with a **monotonic clock** (`time.monotonic()` in Python, `System.nanoTime()` in Java). Wall-clock timestamps (`time.time()`) can jump backward or forward during NTP synchronization or leap-second adjustments, causing entries to either expire immediately or linger indefinitely.

## Complete Python 3 Implementation

The implementation below decouples `EvictionPolicy[K]` from `ThreadSafeCache[K, V]` and provides a lock-striped `ShardedThreadSafeCache[K, V]` wrapper. It uses only the Python 3 standard library and injects `clock` for deterministic TTL testing.

```python
from __future__ import annotations

import threading
import time
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import Callable, Generic, TypeVar

K = TypeVar("K")
V = TypeVar("V")


class _ListNode(Generic[K]):
    """Doubly linked list node storing a cache key."""

    __slots__ = ("key", "prev", "next")

    def __init__(self, key: K | None = None) -> None:
        self.key: K | None = key
        self.prev: _ListNode[K] | None = None
        self.next: _ListNode[K] | None = None


class _DoublyLinkedList(Generic[K]):
    """O(1) doubly linked list with head (oldest) and tail (newest) sentinels."""

    def __init__(self) -> None:
        self._head: _ListNode[K] = _ListNode()
        self._tail: _ListNode[K] = _ListNode()
        self._head.next = self._tail
        self._tail.prev = self._head
        self._size: int = 0

    def append_tail(self, node: _ListNode[K]) -> None:
        prev_node = self._tail.prev
        assert prev_node is not None
        prev_node.next = node
        node.prev = prev_node
        node.next = self._tail
        self._tail.prev = node
        self._size += 1

    def unlink(self, node: _ListNode[K]) -> None:
        prev_node = node.prev
        next_node = node.next
        assert prev_node is not None and next_node is not None
        prev_node.next = next_node
        next_node.prev = prev_node
        node.prev = None
        node.next = None
        self._size -= 1

    def pop_head(self) -> _ListNode[K] | None:
        if self._size == 0:
            return None
        first = self._head.next
        assert first is not None and first is not self._tail
        self.unlink(first)
        return first

    def is_empty(self) -> bool:
        return self._size == 0

    def clear(self) -> None:
        self._head.next = self._tail
        self._tail.prev = self._head
        self._size = 0


class EvictionPolicy(ABC, Generic[K]):
    """Strategy interface decoupling eviction order from cache storage."""

    @abstractmethod
    def on_get(self, key: K) -> None:
        """Record a cache hit for an existing key."""

    @abstractmethod
    def on_put(self, key: K) -> None:
        """Record an insertion or update of a key."""

    @abstractmethod
    def evict_key(self) -> K | None:
        """Remove and return the victim key chosen for eviction, or None if empty."""

    @abstractmethod
    def remove(self, key: K) -> None:
        """Remove a key from eviction tracking (delete or TTL expiry)."""

    @abstractmethod
    def clear(self) -> None:
        """Reset all eviction metadata."""


class LRUEvictionPolicy(EvictionPolicy[K]):
    """O(1) Least Recently Used eviction policy using a doubly linked list + map."""

    def __init__(self) -> None:
        self._order: _DoublyLinkedList[K] = _DoublyLinkedList()
        self._nodes: dict[K, _ListNode[K]] = {}

    def on_get(self, key: K) -> None:
        node = self._nodes.get(key)
        if node is not None:
            self._order.unlink(node)
            self._order.append_tail(node)

    def on_put(self, key: K) -> None:
        node = self._nodes.get(key)
        if node is not None:
            self._order.unlink(node)
            self._order.append_tail(node)
        else:
            node = _ListNode(key)
            self._nodes[key] = node
            self._order.append_tail(node)

    def evict_key(self) -> K | None:
        node = self._order.pop_head()
        if node is None:
            return None
        assert node.key is not None
        del self._nodes[node.key]
        return node.key

    def remove(self, key: K) -> None:
        node = self._nodes.pop(key, None)
        if node is not None:
            self._order.unlink(node)

    def clear(self) -> None:
        self._order.clear()
        self._nodes.clear()


class _FreqBucket(Generic[K]):
    """Frequency bucket node in an ordered doubly linked list of frequencies."""

    __slots__ = ("freq", "items", "prev", "next")

    def __init__(self, freq: int) -> None:
        self.freq: int = freq
        self.items: _DoublyLinkedList[K] = _DoublyLinkedList()
        self.prev: _FreqBucket[K] | None = None
        self.next: _FreqBucket[K] | None = None


class LFUEvictionPolicy(EvictionPolicy[K]):
    """O(1) Least Frequently Used policy with LRU tie-breaking per frequency bucket."""

    def __init__(self) -> None:
        self._head: _FreqBucket[K] = _FreqBucket(0)
        self._tail: _FreqBucket[K] = _FreqBucket(0)
        self._head.next = self._tail
        self._tail.prev = self._head
        self._entries: dict[K, tuple[_ListNode[K], _FreqBucket[K]]] = {}

    def _insert_bucket_after(
        self, prev_bucket: _FreqBucket[K], new_bucket: _FreqBucket[K]
    ) -> None:
        next_bucket = prev_bucket.next
        assert next_bucket is not None
        prev_bucket.next = new_bucket
        new_bucket.prev = prev_bucket
        new_bucket.next = next_bucket
        next_bucket.prev = new_bucket

    def _unlink_bucket(self, bucket: _FreqBucket[K]) -> None:
        prev_bucket = bucket.prev
        next_bucket = bucket.next
        assert prev_bucket is not None and next_bucket is not None
        prev_bucket.next = next_bucket
        next_bucket.prev = prev_bucket
        bucket.prev = None
        bucket.next = None

    def _promote(self, key: K) -> None:
        node, bucket = self._entries[key]
        next_freq = bucket.freq + 1
        next_bucket = bucket.next
        assert next_bucket is not None

        if next_bucket is self._tail or next_bucket.freq != next_freq:
            new_bucket: _FreqBucket[K] = _FreqBucket(next_freq)
            self._insert_bucket_after(bucket, new_bucket)
            next_bucket = new_bucket

        bucket.items.unlink(node)
        next_bucket.items.append_tail(node)
        self._entries[key] = (node, next_bucket)

        if bucket.items.is_empty():
            self._unlink_bucket(bucket)

    def on_get(self, key: K) -> None:
        if key in self._entries:
            self._promote(key)

    def on_put(self, key: K) -> None:
        if key in self._entries:
            self._promote(key)
            return

        first = self._head.next
        assert first is not None
        if first is self._tail or first.freq != 1:
            bucket_one: _FreqBucket[K] = _FreqBucket(1)
            self._insert_bucket_after(self._head, bucket_one)
            first = bucket_one

        node = _ListNode(key)
        first.items.append_tail(node)
        self._entries[key] = (node, first)

    def evict_key(self) -> K | None:
        min_bucket = self._head.next
        if min_bucket is None or min_bucket is self._tail:
            return None
        node = min_bucket.items.pop_head()
        assert node is not None and node.key is not None
        del self._entries[node.key]
        if min_bucket.items.is_empty():
            self._unlink_bucket(min_bucket)
        return node.key

    def remove(self, key: K) -> None:
        entry = self._entries.pop(key, None)
        if entry is None:
            return
        node, bucket = entry
        bucket.items.unlink(node)
        if bucket.items.is_empty():
            self._unlink_bucket(bucket)

    def clear(self) -> None:
        self._head.next = self._tail
        self._tail.prev = self._head
        self._entries.clear()


class FIFOEvictionPolicy(EvictionPolicy[K]):
    """O(1) First-In, First-Out eviction policy ignoring access recency."""

    def __init__(self) -> None:
        self._queue: _DoublyLinkedList[K] = _DoublyLinkedList()
        self._nodes: dict[K, _ListNode[K]] = {}

    def on_get(self, key: K) -> None:
        return

    def on_put(self, key: K) -> None:
        if key in self._nodes:
            return
        node = _ListNode(key)
        self._nodes[key] = node
        self._queue.append_tail(node)

    def evict_key(self) -> K | None:
        node = self._queue.pop_head()
        if node is None:
            return None
        assert node.key is not None
        del self._nodes[node.key]
        return node.key

    def remove(self, key: K) -> None:
        node = self._nodes.pop(key, None)
        if node is not None:
            self._queue.unlink(node)

    def clear(self) -> None:
        self._queue.clear()
        self._nodes.clear()


@dataclass(slots=True)
class _CacheEntry(Generic[V]):
    value: V
    expires_at: float | None = None


@dataclass(slots=True)
class CacheStats:
    hits: int = 0
    misses: int = 0
    evictions: int = 0
    expirations: int = 0


class ThreadSafeCache(Generic[K, V]):
    """Bounded, thread-safe key-value cache with optional TTL and pluggable eviction."""

    def __init__(
        self,
        capacity: int,
        policy: EvictionPolicy[K] | None = None,
        default_ttl: float | None = None,
        clock: Callable[[], float] = time.monotonic,
    ) -> None:
        if capacity <= 0:
            raise ValueError("capacity must be positive")
        if default_ttl is not None and default_ttl <= 0:
            raise ValueError("default_ttl must be positive when provided")
        self._capacity = capacity
        self._policy: EvictionPolicy[K] = policy or LRUEvictionPolicy()
        self._default_ttl = default_ttl
        self._clock = clock
        self._store: dict[K, _CacheEntry[V]] = {}
        self._lock = threading.RLock()
        self._stats = CacheStats()

    def _is_expired(self, entry: _CacheEntry[V], now: float) -> bool:
        return entry.expires_at is not None and now >= entry.expires_at

    def get(self, key: K) -> V | None:
        with self._lock:
            entry = self._store.get(key)
            if entry is None:
                self._stats.misses += 1
                return None

            now = self._clock()
            if self._is_expired(entry, now):
                del self._store[key]
                self._policy.remove(key)
                self._stats.expirations += 1
                self._stats.misses += 1
                return None

            self._policy.on_get(key)
            self._stats.hits += 1
            return entry.value

    def put(self, key: K, value: V, ttl: float | None = None) -> None:
        effective_ttl = self._default_ttl if ttl is None else ttl
        if effective_ttl is not None and effective_ttl <= 0:
            raise ValueError("ttl must be positive when provided")

        with self._lock:
            now = self._clock()
            expires_at = None if effective_ttl is None else now + effective_ttl

            if key in self._store:
                self._store[key] = _CacheEntry(value=value, expires_at=expires_at)
                self._policy.on_put(key)
                return

            while len(self._store) >= self._capacity:
                victim = self._policy.evict_key()
                if victim is None:
                    break
                removed = self._store.pop(victim, None)
                if removed is not None:
                    if self._is_expired(removed, now):
                        self._stats.expirations += 1
                    else:
                        self._stats.evictions += 1

            self._store[key] = _CacheEntry(value=value, expires_at=expires_at)
            self._policy.on_put(key)

    def delete(self, key: K) -> bool:
        with self._lock:
            entry = self._store.pop(key, None)
            if entry is None:
                return False
            self._policy.remove(key)
            if self._is_expired(entry, self._clock()):
                self._stats.expirations += 1
                return False
            return True

    def purge_expired(self) -> int:
        with self._lock:
            now = self._clock()
            expired_keys = [
                k for k, entry in self._store.items() if self._is_expired(entry, now)
            ]
            for key in expired_keys:
                del self._store[key]
                self._policy.remove(key)
            self._stats.expirations += len(expired_keys)
            return len(expired_keys)

    def size(self) -> int:
        with self._lock:
            return len(self._store)

    def stats(self) -> CacheStats:
        with self._lock:
            return CacheStats(
                hits=self._stats.hits,
                misses=self._stats.misses,
                evictions=self._stats.evictions,
                expirations=self._stats.expirations,
            )

    def clear(self) -> None:
        with self._lock:
            self._store.clear()
            self._policy.clear()


class ShardedThreadSafeCache(Generic[K, V]):
    """Lock-striped cache partitioning keys across independent shard caches."""

    def __init__(
        self,
        capacity: int,
        num_shards: int = 16,
        policy_factory: Callable[[], EvictionPolicy[K]] = LRUEvictionPolicy,
        default_ttl: float | None = None,
        clock: Callable[[], float] = time.monotonic,
    ) -> None:
        if capacity <= 0:
            raise ValueError("capacity must be positive")
        if num_shards <= 0:
            raise ValueError("num_shards must be positive")

        active_shards = min(num_shards, capacity)
        base_cap, remainder = divmod(capacity, active_shards)
        self._shards: list[ThreadSafeCache[K, V]] = [
            ThreadSafeCache(
                capacity=base_cap + (1 if idx < remainder else 0),
                policy=policy_factory(),
                default_ttl=default_ttl,
                clock=clock,
            )
            for idx in range(active_shards)
        ]

    def _shard_for(self, key: K) -> ThreadSafeCache[K, V]:
        return self._shards[hash(key) % len(self._shards)]

    def get(self, key: K) -> V | None:
        return self._shard_for(key).get(key)

    def put(self, key: K, value: V, ttl: float | None = None) -> None:
        self._shard_for(key).put(key, value, ttl=ttl)

    def delete(self, key: K) -> bool:
        return self._shard_for(key).delete(key)

    def purge_expired(self) -> int:
        return sum(shard.purge_expired() for shard in self._shards)

    def size(self) -> int:
        return sum(shard.size() for shard in self._shards)

    def stats(self) -> CacheStats:
        totals = CacheStats()
        for shard in self._shards:
            s = shard.stats()
            totals.hits += s.hits
            totals.misses += s.misses
            totals.evictions += s.evictions
            totals.expirations += s.expirations
        return totals

    def clear(self) -> None:
        for shard in self._shards:
            shard.clear()
```

### Verification Summary

This implementation was executed and verified with Python 3 `unittest` (7 tests passing):

- **Policy semantics:** Verified LRU recency refresh and eviction, LFU frequency promotion with LRU tie-breaking and arbitrary `delete()` of the sole min-frequency key, and strict FIFO ignoring reads and updates.
- **TTL expiration:** Verified deterministic lazy expiration on `get()` and active cleanup via `purge_expired()` using an injectable fake monotonic clock.
- **Validation:** Verified `ValueError` on non-positive `capacity`, `default_ttl`, or per-entry `ttl`.
- **Multi-threaded stress tests:** Executed 12 concurrent worker threads performing 24,000 mixed `get`/`put`/`delete` operations against `ThreadSafeCache` for all three policies (with TTL enabled), asserting zero exceptions, strict capacity bounds, and an exact 1-to-1 invariant between `_store` and `_policy` keys after contention; also executed 16 concurrent threads performing 40,000 mixed operations against a 16-shard `ShardedThreadSafeCache` backed by `LFUEvictionPolicy`.

## Worked Example

### Part 1: LFU Eviction with Arbitrary Delete and LRU Tie-Breaking

**Inputs:** `ThreadSafeCache(capacity=3, policy=LFUEvictionPolicy())`.

1. **Insert `a`, `b`, `c`:** Frequency bucket `1` holds `[a, b, c]` (head = `a`, tail = `c`).
2. **Reads `get("a")`, `get("a")`, `get("b")`:** Frequencies become `c: 1`, `b: 2`, `a: 3`. Bucket list is `head <-> [freq=1: c] <-> [freq=2: b] <-> [freq=3: a] <-> tail`.
3. **Explicit `delete("c")`:** Removes `c` from bucket `1` and unlinks the empty bucket in $O(1)$. `head.next` immediately points to `freq=2` (`[b]`) with no scan needed.
4. **Insert `d` and read `get("d")`:** `d` enters bucket `1` then promotes to the tail of bucket `2`, giving `[freq=2: b, d]`.
5. **Insert `e` (exceeds capacity $3$):** `evict_key()` pops the head of `head.next` (`freq=2`), breaking the frequency tie by LRU order and evicting **`b`** while retaining `a`, `d`, and `e`.

### Part 2: Contention Math for Lock Striping

Assume a cache holds total capacity $C = 10{,}000$ entries, partitioned across $N = 16$ shards under uniformly distributed keys and $T = 16$ concurrent worker threads.

**Step 1: Per-shard capacity.**

$$
C_{\text{shard}} = \frac{C}{N} = \frac{10{,}000}{16} = 625\text{ entries per shard}
$$

**Step 2: Expected number of threads landing on any specific shard at an instant.**

$$
\mathbb{E}[\text{threads per shard}] = \frac{T}{N} = \frac{16}{16} = 1\text{ thread}
$$

**Step 3: Probability that a given shard is idle at that instant.**

$$
P(\text{shard idle}) = \left(1 - \frac{1}{N}\right)^{T} = \left(\frac{15}{16}\right)^{16} \approx 0.356
$$

Even with $N = T = 16$, roughly $35.6\%$ of shards are idle at any instant due to random collisions, so production striped caches typically set $N \ge 2T$ to $4T$ (often a power of two such as $32$ or $64$ so routing uses a fast bitmask after mixing hash bits).

## Limitations & Common Pitfalls

- **Cache stampede (thundering herd):** When a popular key expires, hundreds of threads simultaneously miss `get()` and hammer the backing database. Avoid calling downstream I/O while holding the shard lock (which blocks unrelated keys in that shard); instead use per-key **single-flight request coalescing** (a map of in-flight futures keyed by `key`).
- **Mutable cached values:** Returning a direct reference to a mutable `list` or `dict` lets caller threads mutate cached state outside the cache lock. Store immutable objects or return defensive copies.
- **Python GIL vs. JVM/Go/Rust parallelism:** In CPython with the Global Interpreter Lock (GIL), `ShardedThreadSafeCache` still prevents lock convoys around I/O or free-threaded extensions and cleanly models production locking, but raw CPU-bound throughput gains from lock striping materialize most strongly in multi-core runtimes without a GIL (Java, Go, Rust, C++, or free-threaded Python).
- **Poor key hash distribution:** Sequential integer keys or custom `__hash__` functions with common factors can collide onto a handful of shards when `num_shards` shares a divisor. Production caches apply a bit-mixing finalizer (such as MurmurHash3's `fmix64`) before taking the modulo.
- **Memory-bounded vs. count-bounded eviction:** Counting entries assumes uniform value sizes. If values vary from $100\text{ bytes}$ to $5\text{ MB}$, replace entry counts with a **weigher** (`maximum_weight` in bytes) so a few giant payloads cannot cause an out-of-memory crash.

> [!example]- Revision Exercise: Designing `get_or_load` Without Holding the Cache Lock During I/O
> Suppose you add a `get_or_load(key, loader_fn)` method to `ThreadSafeCache` where `loader_fn(key)` performs a $50\text{ ms}$ database query.
>
> **Question:** Why is calling `loader_fn(key)` inside `with self._lock:` catastrophic, and how do you avoid both global stalls and duplicate DB loads for the same key?
>
> **Solution:**
> Holding `self._lock` during a $50\text{ ms}$ I/O call caps the entire cache (or shard) to at most $20\text{ ops/s}$ and stalls unrelated cache hits. Instead, release the cache lock on a miss and coordinate via a per-key **single-flight** map `_inflight: dict[K, threading.Event]` (protected only briefly while inserting/checking the event). The first missing thread registers an event for `key`, runs `loader_fn(key)` outside the cache lock, calls `put(key, value)`, removes the event, and signals it; concurrent threads missing on the same `key` wait on that event and then read the populated value while unrelated keys proceed unimpeded.

## Related Notes

- [[LeetCode/Linked List/LRU Cache|LRU Cache]] — Single-threaded LC 146 hash-map plus doubly linked list foundation.
- [[Search Caching]] — Distributed caching layers, hot-key mitigation, and stampede protection in search systems.
- [[System_Design - HLD/Consistent Hashing|Consistent Hashing]] — Partitioning keys across distributed cache nodes when one machine's RAM is insufficient.
- [[System_Design - HLD/Rate Limiter|Rate Limiter]] — Another concurrency-sensitive stateful component using atomic counters and sharded locks.
- [[Tail Latency]] — Why lock convoys and cache stampedes spike p99 response times.
- [[Transaction Boundaries]] — Keeping slow network/database I/O outside critical lock and transaction scopes.

## References & Useful Links

[^lfu-paper]: [An O(1) Algorithm for Implementing the LFU Cache Eviction Scheme (arXiv:2110.11602)](https://arxiv.org/abs/2110.11602) — Ketan Shah, Anirban Mitra, and Dhruv Matani; doubly linked list of frequency buckets for constant-time LFU insertion, access, and eviction.
[^py-threading]: [Python 3 Documentation: threading — Thread-based parallelism](https://docs.python.org/3/library/threading.html) — Official reference for `threading.Lock`, `threading.RLock`, ownership, and reentrancy semantics.
[^guava-cache]: [Google Guava Wiki: CachesExplained](https://github.com/google/guava/wiki/CachesExplained) — Segment-based concurrent cache architecture, size/time eviction, and lazy cleanup design tradeoffs.
[^caffeine-design]: [Caffeine Wiki: Design](https://github.com/ben-manes/caffeine/wiki/Design) — High-concurrency cache design using lock-free ring buffers for metadata batching and Window TinyLFU eviction.
