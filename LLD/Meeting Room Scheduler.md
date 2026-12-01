---
tags:
  - system-design
  - lld
---

## Problem Statement & Requirements

Design an extensible, **thread-safe meeting room scheduler** that manages conference rooms, supports both single bookings and **atomic recurrent meetings**, enforces an **inclusive time-interval overlap rule**, and answers availability and listing queries efficiently under concurrent booking traffic.

A naive calendar that checks each occurrence of a recurring series one by one and commits them incrementally will leave partial, orphaned bookings whenever a later occurrence (for example, occurrence 17 of 20) collides with an existing meeting. Similarly, using half-open interval logic when the domain contract treats boundary timestamps as inclusive allows double-booking rooms at shared endpoints.

### Functional Requirements

- **Room registry:** Register rooms with unique `room_id` and seating `capacity`.
- **Inclusive interval overlap rule:** Treat every booking as a closed interval $[s, e]$ with $0 \le s \le e$. Two intervals $[a_{\text{start}}, a_{\text{end}}]$ and $[b_{\text{start}}, b_{\text{end}}]$ **clash** if and only if:

$$
a_{\text{start}} \le b_{\text{end}} \quad \land \quad b_{\text{start}} \le a_{\text{end}}
$$

  Under this rule, $[10, 20]$ and $[20, 30]$ **clash** at timestamp $20$, whereas $[10, 20]$ and $[21, 30]$ do not.
- **Availability search:** `get_free_rooms(start_time, end_time, min_capacity=1)` returns all rooms meeting `min_capacity` that have no active overlapping booking, sorted deterministically by `room_id`.
- **Single booking and cancellation:**
  - `book_room(room_id, employee_id, start_time, end_time) -> Booking` creates an active booking if the room is free; otherwise raises `BookingConflictError`.
  - `cancel_booking(booking_id) -> bool` idempotently cancels a single booking and immediately frees its slot.
- **Atomic recurrent booking and series cancellation:**
  - `book_recurrent_meeting(room_id, employee_id, start_time, end_time, repeat_interval, occurrences) -> RecurrentBooking` validates **all** $k$ occurrences (for example, $k = 20$) before committing any of them. If any single occurrence conflicts with an existing booking, zero bookings are created.
  - `cancel_recurrent_series(series_id) -> int` atomically cancels every still-active occurrence in the series and returns the number of bookings cancelled.
- **Chronological listing:**
  - `list_room_bookings(room_id, limit=20)` returns the first $n$ active bookings for a room, ordered by `(start_time, end_time, booking_id)`.
  - `list_employee_bookings(employee_id, limit=20)` returns the first $n$ active bookings for an employee, ordered chronologically.

### Non-Functional Requirements

- **Fast conflict checks:** $O(\log M)$ overlap detection per interval on a room with $M$ active bookings, and $O(k \log M)$ validation for a recurrent series of $k$ occurrences.
- **No double-booking under concurrency:** Concurrent threads attempting to book overlapping intervals on the same room must serialize cleanly so at most one succeeds.
- **Per-room parallelism:** Bookings on disjoint rooms (`R1` vs `R2`) must not block each other on a global write lock.
- **Deadlock freedom:** Enforce a strict global lock hierarchy (`room.lock` before `_index_lock`) across all operations.

> [!tip] Interview Priority: Code These Two Methods First
> When time-boxed in an interview, implement `RoomCalendar.has_conflict(interval)` (binary search + inclusive overlap predicate) and `MeetingRoomScheduler.book_recurrent_meeting(...)` (two-phase validate-all-then-commit under the per-room lock) first. Together they demonstrate interval geometry, $O(\log M)$ lookup, atomic multi-slot booking, and concurrency control; single booking, cancellation, and listing follow directly from the same structures.

## Class Design & Component Boundaries

Separate per-room interval state (`RoomCalendar`) from cross-room coordination and secondary indexes (`MeetingRoomScheduler`). Each `RoomCalendar` owns its own `RLock` and sorted list of active `(start, end, booking_id)` tuples, so mutations to different rooms execute in parallel.

```mermaid
classDiagram
    class BookingStatus {
        <<enumeration>>
        ACTIVE
        CANCELLED
    }

    class TimeInterval {
        +start: int
        +end: int
        +overlaps_inclusive(other: TimeInterval) bool
    }

    class Booking {
        +booking_id: str
        +room_id: str
        +employee_id: str
        +interval: TimeInterval
        +series_id: str | None
        +status: BookingStatus
    }

    class RecurrentBooking {
        +series_id: str
        +room_id: str
        +employee_id: str
        +repeat_interval: int
        +bookings: list~Booking~
    }

    class RoomCalendar {
        +room_id: str
        +capacity: int
        +lock: RLock
        -_slots: list~tuple~
        -_bookings: dict~str, Booking~
        +has_conflict(interval: TimeInterval) bool
        +add_booking_unlocked(booking: Booking) None
        +remove_booking_unlocked(booking_id: str) Booking | None
        +list_active(limit: int) list~Booking~
    }

    class MeetingRoomScheduler {
        -_rooms: dict~str, RoomCalendar~
        -_registry_lock: RLock
        -_index_lock: RLock
        -_booking_to_room: dict~str, str~
        -_series_to_bookings: dict~str, tuple~
        -_employee_slots: dict~str, list~
        +register_room(room_id: str, capacity: int) None
        +get_free_rooms(start_time: int, end_time: int, min_capacity: int) list~str~
        +book_room(room_id: str, employee_id: str, start_time: int, end_time: int) Booking
        +book_recurrent_meeting(room_id: str, employee_id: str, start_time: int, end_time: int, repeat_interval: int, occurrences: int) RecurrentBooking
        +cancel_booking(booking_id: str) bool
        +cancel_recurrent_series(series_id: str) int
        +list_room_bookings(room_id: str, limit: int) list~Booking~
        +list_employee_bookings(employee_id: str, limit: int) list~Booking~
    }

    MeetingRoomScheduler *-- RoomCalendar
    RoomCalendar *-- Booking
    Booking *-- TimeInterval
    Booking --> BookingStatus
    RecurrentBooking o-- Booking
```

### Why Checking Only Immediate Neighbours Works

Because `RoomCalendar` rejects every overlapping booking on insertion, all active intervals in `_slots` are pairwise disjoint and strictly ordered by both `start` and `end`. When checking a candidate interval $[s, e]$, `bisect_left` finds the first slot with `start >= s`:

- **Predecessor (`idx - 1`):** Has the largest `start < s`, and therefore the largest `end` among all slots starting before $s$. If it does not overlap $[s, e]$, no earlier slot can reach $s$.
- **Successor (`idx`):** Has the smallest `start >= s`. If it does not overlap $[s, e]$, no later slot can start at or before $e$.

Checking at most two neighbours gives $O(\log M)$ conflict detection without scanning the entire calendar.

### Self-Overlap Guard for Recurrent Meetings

For a recurrent series of $k$ occurrences with base interval $[s, e]$ and stride $\Delta = \text{repeat\_interval}$, occurrence $i \in \{0, 1, \dots, k - 1\}$ spans:

$$
I_i = [s + i \cdot \Delta,\; e + i \cdot \Delta]
$$

Adjacent occurrences $I_i$ and $I_{i+1}$ clash under inclusive overlap whenever:

$$
e + i \cdot \Delta \ge s + (i + 1) \cdot \Delta \iff \Delta \le e - s
$$

Therefore, when $k > 1$, the scheduler must enforce $\Delta > e - s$ before checking the room calendar; otherwise the series would collide with itself even in an empty room.

## Core Workflows & Concurrency

### Atomic Recurrent Booking Flow

Acquiring the room's `RLock` once around both validation and insertion prevents a classic TOCTOU (Time-of-Check to Time-of-Use) race where another thread books occurrence 15 between validation and commit.

```mermaid
sequenceDiagram
    participant Client
    participant Scheduler as "MeetingRoomScheduler"
    participant Room as "RoomCalendar (RLock)"
    participant Index as "Employee & Series Index"

    Client->>Scheduler: book_recurrent_meeting(R2, emp-1, 100, 120, 100, 20)
    Scheduler->>Scheduler: Generate k=20 closed intervals & check repeat_interval > duration
    Scheduler->>Room: acquire room.lock
    loop i = 0 .. k-1
        Scheduler->>Room: has_conflict(interval_i)
        alt Conflict on occurrence i
            Room-->>Scheduler: True (clash found)
            Scheduler->>Room: release room.lock
            Scheduler-->>Client: raise BookingConflictError (0 committed)
        end
    end
    loop i = 0 .. k-1
        Scheduler->>Room: add_booking_unlocked(booking_i)
    end
    Scheduler->>Index: acquire _index_lock, index all k bookings & series_id, release
    Scheduler->>Room: release room.lock
    Scheduler-->>Client: return RecurrentBooking(series_id, bookings)
```

### Booking Lifecycle

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: book_room / book_recurrent_meeting
    ACTIVE --> CANCELLED: cancel_booking / cancel_recurrent_series
    CANCELLED --> CANCELLED: cancel_booking (idempotent no-op)
    CANCELLED --> [*]
```

### Lock Ordering and Deadlock Prevention

Operations touch at most two locks: a single room's `RLock` and `_index_lock` (which protects `_booking_to_room`, `_series_to_bookings`, and `_employee_slots`). Every write path follows one strict hierarchy:

1. Look up `room_id` (briefly reading `_index_lock` and releasing it before locking the room, when cancelling by ID).
2. Acquire `room.lock`.
3. Acquire `_index_lock` inside `room.lock` to update secondary indexes.
4. Release `_index_lock`, then release `room.lock`.

Because no thread ever acquires `room.lock` while holding `_index_lock`, circular wait is impossible.

## Relational Database Schema (PostgreSQL)

When persisting bookings in PostgreSQL, enforce the inclusive non-overlap invariant directly at the database layer using the `btree_gist` extension and a partial **GiST exclusion constraint** on `int4range(start_time, end_time, '[]')`. The third argument `'[]'` tells PostgreSQL to construct a **closed** range so `[10, 20]` and `[20, 30]` overlap under the `&&` operator (note that PostgreSQL canonicalizes discrete `int4range(10, 20, '[]')` internally to `[10, 21)`, which preserves exact closed-interval semantics).

```mermaid
erDiagram
    ROOMS ||--o{ BOOKINGS : "hosts"
    ROOMS ||--o{ RECURRENCE_SERIES : "scheduled_for"
    RECURRENCE_SERIES ||--o{ BOOKINGS : "groups"

    ROOMS {
        varchar room_id PK
        varchar name
        int capacity
        timestamptz created_at
    }

    RECURRENCE_SERIES {
        uuid series_id PK
        varchar room_id FK
        varchar employee_id
        int base_start_time
        int base_end_time
        int repeat_interval
        int occurrences
        timestamptz created_at
    }

    BOOKINGS {
        uuid booking_id PK
        varchar room_id FK
        uuid series_id FK
        varchar employee_id
        int start_time
        int end_time
        varchar status
        timestamptz created_at
    }
```

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE rooms (
    room_id    VARCHAR(64) PRIMARY KEY,
    name       VARCHAR(128) NOT NULL,
    capacity   INT NOT NULL CHECK (capacity > 0),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE recurrence_series (
    series_id       UUID PRIMARY KEY,
    room_id         VARCHAR(64) NOT NULL REFERENCES rooms(room_id),
    employee_id     VARCHAR(64) NOT NULL,
    base_start_time INT NOT NULL CHECK (base_start_time >= 0),
    base_end_time   INT NOT NULL CHECK (base_end_time >= base_start_time),
    repeat_interval INT NOT NULL CHECK (repeat_interval > 0),
    occurrences     INT NOT NULL CHECK (occurrences >= 1),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CHECK (occurrences = 1 OR repeat_interval > (base_end_time - base_start_time))
);

CREATE TABLE bookings (
    booking_id  UUID PRIMARY KEY,
    room_id     VARCHAR(64) NOT NULL REFERENCES rooms(room_id),
    series_id   UUID REFERENCES recurrence_series(series_id),
    employee_id VARCHAR(64) NOT NULL,
    start_time  INT NOT NULL CHECK (start_time >= 0),
    end_time    INT NOT NULL CHECK (end_time >= start_time),
    status      VARCHAR(16) NOT NULL DEFAULT 'ACTIVE'
                CHECK (status IN ('ACTIVE', 'CANCELLED')),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- Enforces inclusive interval non-overlap atomically across concurrent transactions
    CONSTRAINT no_overlapping_active_bookings
        EXCLUDE USING gist (
            room_id WITH =,
            int4range(start_time, end_time, '[]') WITH &&
        )
        WHERE (status = 'ACTIVE')
);

-- Supports list_room_bookings(room_id, limit)
CREATE INDEX idx_bookings_room_active_start
    ON bookings (room_id, start_time, end_time, booking_id)
    WHERE status = 'ACTIVE';

-- Supports list_employee_bookings(employee_id, limit)
CREATE INDEX idx_bookings_employee_active_start
    ON bookings (employee_id, start_time, end_time, booking_id)
    WHERE status = 'ACTIVE';

-- Supports cancel_recurrent_series(series_id)
CREATE INDEX idx_bookings_series_active
    ON bookings (series_id)
    WHERE status = 'ACTIVE' AND series_id IS NOT NULL;
```

In PostgreSQL, inserting all $k$ rows of a recurrent series inside a single `BEGIN ... COMMIT` block makes the entire series atomic: if the $k$-th row violates `no_overlapping_active_bookings`, PostgreSQL raises SQLSTATE `23P01` (`exclusion_violation`) and rolls back the entire transaction (see [[Transaction Boundaries]]).

## Runnable Python 3 Implementation

The implementation below is self-contained (standard library only) and includes unit and multithreaded concurrency tests.

```python
from __future__ import annotations

from bisect import bisect_left, insort
from dataclasses import dataclass
from enum import Enum
from threading import RLock
import threading
import uuid


class BookingStatus(Enum):
    ACTIVE = "ACTIVE"
    CANCELLED = "CANCELLED"


class SchedulerError(Exception):
    """Base error for meeting room scheduling failures."""


class RoomNotFoundError(SchedulerError):
    pass


class InvalidIntervalError(SchedulerError):
    pass


class BookingConflictError(SchedulerError):
    pass


@dataclass(frozen=True, order=True)
class TimeInterval:
    start: int
    end: int

    def __post_init__(self) -> None:
        if self.start < 0 or self.start > self.end:
            raise InvalidIntervalError(
                f"Expected 0 <= start <= end, got [{self.start}, {self.end}]"
            )

    def overlaps_inclusive(self, other: TimeInterval) -> bool:
        """Closed-interval overlap: [10, 20] and [20, 30] clash at 20."""
        return self.start <= other.end and other.start <= self.end


@dataclass
class Booking:
    booking_id: str
    room_id: str
    employee_id: str
    interval: TimeInterval
    series_id: str | None = None
    status: BookingStatus = BookingStatus.ACTIVE


@dataclass
class RecurrentBooking:
    series_id: str
    room_id: str
    employee_id: str
    repeat_interval: int
    bookings: list[Booking]


class RoomCalendar:
    """Thread-safe calendar for a single room using sorted intervals."""

    def __init__(self, room_id: str, capacity: int) -> None:
        if capacity <= 0:
            raise ValueError("capacity must be positive")
        self.room_id = room_id
        self.capacity = capacity
        self.lock = RLock()
        # Sorted list of (start, end, booking_id) for ACTIVE bookings
        self._slots: list[tuple[int, int, str]] = []
        self._bookings: dict[str, Booking] = {}

    def has_conflict(self, interval: TimeInterval) -> bool:
        """O(log M) inclusive overlap check using binary search."""
        with self.lock:
            idx = bisect_left(self._slots, (interval.start, -1, ""))
            if idx > 0:
                prev_start, prev_end, _ = self._slots[idx - 1]
                if TimeInterval(prev_start, prev_end).overlaps_inclusive(interval):
                    return True
            if idx < len(self._slots):
                next_start, next_end, _ = self._slots[idx]
                if TimeInterval(next_start, next_end).overlaps_inclusive(interval):
                    return True
            return False

    def add_booking_unlocked(self, booking: Booking) -> None:
        """Caller must hold self.lock and have verified no conflict."""
        slot = (booking.interval.start, booking.interval.end, booking.booking_id)
        insort(self._slots, slot)
        self._bookings[booking.booking_id] = booking

    def remove_booking_unlocked(self, booking_id: str) -> Booking | None:
        """Caller must hold self.lock."""
        booking = self._bookings.get(booking_id)
        if booking is None or booking.status != BookingStatus.ACTIVE:
            return None
        slot = (booking.interval.start, booking.interval.end, booking.booking_id)
        idx = bisect_left(self._slots, slot)
        if idx < len(self._slots) and self._slots[idx] == slot:
            self._slots.pop(idx)
        booking.status = BookingStatus.CANCELLED
        return booking

    def list_active(self, limit: int) -> list[Booking]:
        with self.lock:
            return [self._bookings[bid] for _, _, bid in self._slots[:limit]]


class MeetingRoomScheduler:
    """Thread-safe scheduler supporting single and atomic recurrent bookings."""

    def __init__(self) -> None:
        self._rooms: dict[str, RoomCalendar] = {}
        self._registry_lock = RLock()
        # Lock hierarchy: always acquire room.lock BEFORE _index_lock
        self._index_lock = RLock()
        self._booking_to_room: dict[str, str] = {}
        self._series_to_bookings: dict[str, tuple[str, list[str]]] = {}
        self._employee_slots: dict[str, list[tuple[int, int, str]]] = {}
        self._all_bookings: dict[str, Booking] = {}

    def register_room(self, room_id: str, capacity: int = 4) -> None:
        with self._registry_lock:
            if room_id in self._rooms:
                raise SchedulerError(f"Room {room_id} already registered")
            self._rooms[room_id] = RoomCalendar(room_id, capacity)

    def _get_room(self, room_id: str) -> RoomCalendar:
        with self._registry_lock:
            room = self._rooms.get(room_id)
        if room is None:
            raise RoomNotFoundError(f"Unknown room: {room_id}")
        return room

    def get_free_rooms(
        self, start_time: int, end_time: int, min_capacity: int = 1
    ) -> list[str]:
        interval = TimeInterval(start_time, end_time)
        with self._registry_lock:
            candidates = sorted(self._rooms.values(), key=lambda r: r.room_id)
        return [
            room.room_id
            for room in candidates
            if room.capacity >= min_capacity and not room.has_conflict(interval)
        ]

    def book_room(
        self, room_id: str, employee_id: str, start_time: int, end_time: int
    ) -> Booking:
        interval = TimeInterval(start_time, end_time)
        room = self._get_room(room_id)
        with room.lock:
            if room.has_conflict(interval):
                raise BookingConflictError(
                    f"Room {room_id} is busy during [{start_time}, {end_time}]"
                )
            booking = Booking(
                booking_id=str(uuid.uuid4()),
                room_id=room_id,
                employee_id=employee_id,
                interval=interval,
            )
            room.add_booking_unlocked(booking)
            with self._index_lock:
                self._index_booking_unlocked(booking)
            return booking

    def book_recurrent_meeting(
        self,
        room_id: str,
        employee_id: str,
        start_time: int,
        end_time: int,
        repeat_interval: int,
        occurrences: int,
    ) -> RecurrentBooking:
        if occurrences <= 0:
            raise InvalidIntervalError("occurrences must be >= 1")
        base = TimeInterval(start_time, end_time)
        duration = base.end - base.start
        if occurrences > 1 and repeat_interval <= duration:
            raise InvalidIntervalError(
                "repeat_interval must exceed meeting duration under inclusive overlap"
            )

        intervals = [
            TimeInterval(
                start_time + i * repeat_interval,
                end_time + i * repeat_interval,
            )
            for i in range(occurrences)
        ]

        room = self._get_room(room_id)
        with room.lock:
            # Phase 1: Validate ALL k occurrences before mutating any state
            for idx, interval in enumerate(intervals):
                if room.has_conflict(interval):
                    raise BookingConflictError(
                        f"Recurrent conflict at occurrence {idx + 1} "
                        f"[{interval.start}, {interval.end}] in room {room_id}"
                    )

            # Phase 2: Commit all k bookings atomically under room.lock
            series_id = str(uuid.uuid4())
            created: list[Booking] = []
            for interval in intervals:
                booking = Booking(
                    booking_id=str(uuid.uuid4()),
                    room_id=room_id,
                    employee_id=employee_id,
                    interval=interval,
                    series_id=series_id,
                )
                room.add_booking_unlocked(booking)
                created.append(booking)

            with self._index_lock:
                for b in created:
                    self._index_booking_unlocked(b)
                self._series_to_bookings[series_id] = (
                    room_id,
                    [b.booking_id for b in created],
                )

            return RecurrentBooking(
                series_id=series_id,
                room_id=room_id,
                employee_id=employee_id,
                repeat_interval=repeat_interval,
                bookings=created,
            )

    def cancel_booking(self, booking_id: str) -> bool:
        with self._index_lock:
            room_id = self._booking_to_room.get(booking_id)
        if room_id is None:
            return False
        room = self._get_room(room_id)
        with room.lock:
            removed = room.remove_booking_unlocked(booking_id)
            if removed is None:
                return False
            with self._index_lock:
                self._deindex_booking_unlocked(removed)
            return True

    def cancel_recurrent_series(self, series_id: str) -> int:
        with self._index_lock:
            entry = self._series_to_bookings.get(series_id)
        if entry is None:
            return 0
        room_id, booking_ids = entry
        room = self._get_room(room_id)
        cancelled = 0
        with room.lock:
            with self._index_lock:
                for bid in booking_ids:
                    removed = room.remove_booking_unlocked(bid)
                    if removed is not None:
                        self._deindex_booking_unlocked(removed)
                        cancelled += 1
        return cancelled

    def list_room_bookings(self, room_id: str, limit: int = 20) -> list[Booking]:
        return self._get_room(room_id).list_active(limit)

    def list_employee_bookings(
        self, employee_id: str, limit: int = 20
    ) -> list[Booking]:
        with self._index_lock:
            slots = self._employee_slots.get(employee_id, [])[:limit]
            return [self._all_bookings[bid] for _, _, bid in slots]

    def _index_booking_unlocked(self, booking: Booking) -> None:
        self._booking_to_room[booking.booking_id] = booking.room_id
        self._all_bookings[booking.booking_id] = booking
        emp_slots = self._employee_slots.setdefault(booking.employee_id, [])
        insort(
            emp_slots,
            (booking.interval.start, booking.interval.end, booking.booking_id),
        )

    def _deindex_booking_unlocked(self, booking: Booking) -> None:
        emp_slots = self._employee_slots.get(booking.employee_id)
        if emp_slots:
            slot = (booking.interval.start, booking.interval.end, booking.booking_id)
            idx = bisect_left(emp_slots, slot)
            if idx < len(emp_slots) and emp_slots[idx] == slot:
                emp_slots.pop(idx)


if __name__ == "__main__":
    sched = MeetingRoomScheduler()
    sched.register_room("R1", capacity=6)
    sched.register_room("R2", capacity=10)

    # Inclusive boundary test: [10, 20] clashes with [20, 30]
    sched.book_room("R1", "emp-1", 10, 20)
    assert sched.get_free_rooms(20, 30) == ["R2"]

    # Atomic recurrent failure: existing [1000, 1030] blocks 10th occurrence [1000, 1020]
    sched.book_room("R2", "emp-3", 1000, 1030)
    try:
        sched.book_recurrent_meeting("R2", "emp-1", 100, 120, repeat_interval=100, occurrences=20)
        raise AssertionError("Expected BookingConflictError")
    except BookingConflictError:
        pass
    assert len(sched.list_room_bookings("R2", limit=50)) == 1

    # Successful 20-occurrence series + partial single cancel + series cancel
    series = sched.book_recurrent_meeting("R2", "emp-1", 10, 20, repeat_interval=50, occurrences=20)
    assert len(series.bookings) == 20
    assert sched.cancel_booking(series.bookings[0].booking_id) is True
    assert sched.cancel_recurrent_series(series.series_id) == 19

    # Concurrency race: 20 threads compete for one slot
    sched.register_room("R3", capacity=4)
    winners: list[str] = []
    barrier = threading.Barrier(20)

    def _worker(i: int) -> None:
        barrier.wait()
        try:
            winners.append(sched.book_room("R3", f"emp-{i}", 50, 60).booking_id)
        except BookingConflictError:
            pass

    threads = [threading.Thread(target=_worker, args=(i,)) for i in range(20)]
    for t in threads:
        t.start()
    for t in threads:
        t.join()
    assert len(winners) == 1
```

## Complexity Analysis

Let $R$ be the number of rooms, $M$ be the number of active bookings in a room, and $k$ be the number of occurrences in a recurrent series.

| Operation | Time Complexity | Space Complexity | Notes |
| --- | --- | --- | --- |
| `get_free_rooms` | $O(R \log M)$ | $O(R)$ | Binary searches each room's sorted slots |
| `book_room` | $O(M)$ worst-case | $O(1)$ | $O(\log M)$ check + `list.insort` shift; $O(\log M)$ with a balanced BST |
| `book_recurrent_meeting` | $O(k M)$ worst-case | $O(k)$ | $O(k \log M)$ validation + $k$ inserts; $O(k \log M)$ with a balanced BST |
| `cancel_booking` | $O(M)$ worst-case | $O(1)$ | $O(\log M)$ locate + `list.pop` shift |
| `cancel_recurrent_series` | $O(k M)$ worst-case | $O(1)$ | Cancels all remaining active occurrences atomically |
| `list_room_bookings(limit=n)` | $O(n)$ | $O(n)$ | Direct slice of pre-sorted `_slots[:n]` |
| `list_employee_bookings(limit=n)` | $O(n)$ | $O(n)$ | Direct slice of pre-sorted `_employee_slots[:n]` |

## Worked Example

**Setup:** Room `R2` already has one active booking `[1000, 1030]` by `emp-3`. Employee `emp-1` requests a recurrent booking on `R2` starting at `[100, 120]` with `repeat_interval = 100` and $k = 20$ occurrences.

1. **Self-overlap check:** Compute the meeting duration:

$$
\text{duration} = 120 - 100 = 20
$$

   Since $\text{repeat\_interval} = 100 > 20$, the series does not self-overlap.

2. **Occurrence generation:** Occurrence $i \in \{0, 1, \dots, 19\}$ is computed as:

$$
I_i = [100 + 100 i,\; 120 + 100 i]
$$

   In particular, for $i = 9$ (the 10th occurrence):

$$
I_9 = [1000,\; 1020]
$$

3. **Phase 1 validation under `R2.lock`:** Occurrences $I_0 = [100, 120]$ through $I_8 = [900, 920]$ pass `has_conflict`. At $i = 9$, `has_conflict([1000, 1020])` inspects `[1000, 1030]` and evaluates:

$$
1000 \le 1030 \quad \land \quad 1000 \le 1020 \implies \text{True}
$$

4. **Outcome:** `book_recurrent_meeting` raises `BookingConflictError` and releases `R2.lock` without entering Phase 2. `R2` still contains only the original `[1000, 1030]` booking, preserving all-or-nothing atomicity.

## Limitations & Common Pitfalls

- **In-memory `list.insort` vs balanced BST:** Python's `bisect.insort` shifts elements in $O(M)$ time. For a room with tens of thousands of historical bookings, either prune past bookings on a retention schedule or replace `_slots` with a balanced binary search tree (such as `sortedcontainers.SortedList` or a Red-Black tree) for true $O(\log M)$ inserts and deletes.
- **Calendar-aware recurrence (DST and month lengths):** Fixed-stride integer intervals (`i * repeat_interval`) model uniform epochs cleanly, but real-world "every Monday at 09:00 local time" or "1st of every month" rules require storing a timezone-aware RRULE (RFC 5545) and materializing UTC instants across Daylight Saving Time transitions.
- **Cross-room fallback for recurrent series:** This design pins a recurrent series to a single room. If a domain allows each occurrence to fall back to a different room when the preferred room is busy, the scheduler must acquire locks across candidate rooms in canonical `room_id` order to avoid deadlocks.
- **Stale `get_free_rooms` snapshots:** A room returned by `get_free_rooms` can be booked by another thread before the caller invokes `book_room`. Always treat `get_free_rooms` as a hint and rely on `book_room`'s conflict check as the source of truth.

## Related Notes

- [[Transaction Boundaries]] — Atomic all-or-nothing commit semantics for multi-row inserts in PostgreSQL.
- [[Database Indexing]] — B-tree composite indexes vs GiST range indexes for interval overlap queries.
- [[LLD/Train Search and Booking System|Train Search and Booking System]] — Related interval/segment availability and seat-locking LLD.
- [[System_Design - HLD/Distributed Job Scheduler|Distributed Job Scheduler (HLD)]] — Scaling scheduled and recurring execution across distributed workers.

## References & Useful Links

- [Design a Meeting Room Scheduler (List Bookings)](https://codezym.com/question/44-design-meeting-room-scheduler-list-bookings) — Single booking, inclusive interval overlap, and chronological listing by room and employee.
- [Design a Meeting Room Scheduler (Recurrent Meetings)](https://codezym.com/question/45-design-meeting-room-scheduler-recurrent-meetings) — Atomic multi-occurrence recurrent booking and series cancellation requirements.
- [PostgreSQL Range Types & Exclusion Constraints](https://www.postgresql.org/docs/current/rangetypes.html) — Official documentation for `int4range(..., '[]')` closed bounds and `EXCLUDE USING gist`.
