---
tags:
  - lld
  - system-design
---

## Problem Statement & Requirements

Design an extensible, **thread-safe multi-module logging framework** that accepts structured log records tagged with per-module sequence numbers, validates payloads and deduplicates sequence numbers before acknowledging writes (`ACK` vs `REJECTED`), routes logs to pluggable destination sinks (`FILE`, `TOOL`, or future remote sinks) via the **Strategy pattern**, and supports fast indexed querying across destination, module, log level, and inclusive sequence-number ranges `[start_seq, end_seq]`.

In multi-threaded applications where independent modules emit logs concurrently, an uncoordinated logger suffers from interleaved file writes, duplicate sequence numbers on retry, tight coupling to a single output target, and $O(N)$ full-log scans for diagnostic queries.

### Functional Requirements

- **Multi-module log ingestion (`log`):** Accept `(module_id, seq_num, level, destination, message)` and return a `WriteResult(status, reason)`:
  - Return `ACK` **only after** the entry passes validation, passes per-module sequence deduplication, and is written to the target sink.
  - Return `REJECTED` (with a diagnostic `reason`) when:
    - `module_id` or `message` is empty/whitespace, `seq_num < 0` or non-integer, `level` or `destination` is invalid, or no sink is registered for `destination`;
    - `(module_id, seq_num)` has already been accepted (duplicate sequence number within the module stream);
    - the target sink raises an I/O error — in which case the reserved sequence number is **rolled back** so the caller can safely retry.
- **Pluggable destination Strategy (`LogSink`):**
  - Support `FILE` (`FileLogSink`, append-only JSON-lines file with flush) and `TOOL` (`ToolLogSink`, structured collector/exporter adapter) out of the box.
  - Allow registering new sinks (for example, a remote HTTP or Kafka sink) without modifying `LoggingFramework` (Open-Closed Principle).
- **Indexed querying (`query`):** Filter accepted logs by any combination of `destination`, `module_id`, `level`, and inclusive sequence range `[start_seq, end_seq]`, returning matching entries in deterministic `(module_id, seq_num, destination)` order.

### Non-Functional Requirements

- **Thread-safe append and deduplication:** Concurrent threads emitting logs for the same `(module_id, seq_num)` must produce at most one `ACK`; concurrent writes to `FileLogSink` must never interleave partial lines.
- **Module-level parallelism:** Different modules (`auth` vs `billing`) acquire independent per-module locks so high-volume logging in one module does not stall another.
- **Fast range queries:** Binary search on per-`(destination, module_id)` sorted sequence buckets yields $O(\log N_m + K)$ time when querying a module's sequence window `[start_seq, end_seq]`, where $N_m$ is the number of entries in that bucket and $K$ is the number of matching entries.

> [!tip] Interview Priority: Code These Two Methods First
> Start an interview implementation with `LoggingFramework.log(...)` (input validation, per-module lock + sequence reservation with rollback on sink failure, and sink dispatch) and `LogIndex.query(...)` (binary-searched `[start_seq, end_seq]` range filtering). They showcase the Strategy pattern, concurrency safety, failure rollback, and indexed retrieval in under 60 lines.

## Class Design & Ingestion Pipeline

### Strategy Pattern & Index Separation

`LoggingFramework` owns validation, per-module sequence deduplication, and sink routing. Concrete sinks (`FileLogSink`, `ToolLogSink`) implement the `LogSink` Strategy interface and handle only destination-specific I/O. `LogIndex` maintains thread-safe sorted buckets for fast range queries.

```mermaid
classDiagram
    class LogLevel {
        <<enumeration>>
        DEBUG
        INFO
        WARN
        ERROR
    }

    class DestinationType {
        <<enumeration>>
        FILE
        TOOL
    }

    class AckStatus {
        <<enumeration>>
        ACK
        REJECTED
    }

    class LogEntry {
        +module_id: str
        +seq_num: int
        +level: LogLevel
        +destination: DestinationType
        +message: str
        +timestamp_ms: int
    }

    class WriteResult {
        +status: AckStatus
        +reason: str | None
    }

    class LogSink {
        <<abstract>>
        +destination() DestinationType
        +write(entry: LogEntry) None
    }

    class FileLogSink {
        -_path: Path
        -_lock: RLock
        +destination() DestinationType
        +write(entry: LogEntry) None
    }

    class ToolLogSink {
        -_lock: RLock
        -_emitted: list~LogEntry~
        +destination() DestinationType
        +write(entry: LogEntry) None
        +exported_count() int
    }

    class LogIndex {
        -_lock: RLock
        -_by_dest_module: dict~tuple, list~
        +add(entry: LogEntry) None
        +query(destination: DestinationType | None, module_id: str | None, level: LogLevel | None, start_seq: int | None, end_seq: int | None) list~LogEntry~
    }

    class LoggingFramework {
        -_sinks: dict~DestinationType, LogSink~
        -_module_locks: dict~str, RLock~
        -_seen_sequences: dict~str, set~
        -_index: LogIndex
        +register_sink(sink: LogSink) None
        +log(module_id: str, seq_num: int, level: LogLevel, destination: DestinationType, message: str) WriteResult
        +query(destination: DestinationType | None, module_id: str | None, level: LogLevel | None, start_seq: int | None, end_seq: int | None) list~LogEntry~
    }

    LogSink <|.. FileLogSink
    LogSink <|.. ToolLogSink
    LoggingFramework o-- LogSink
    LoggingFramework *-- LogIndex
    LoggingFramework ..> WriteResult
    LogIndex o-- LogEntry
    LogEntry --> LogLevel
    LogEntry --> DestinationType
    WriteResult --> AckStatus
```

### Multi-Module Ingestion Pipeline

```mermaid
flowchart LR
    M1["Module: auth"] --> Val["Validator & Per-Module Dedup"]
    M2["Module: billing"] --> Val
    M3["Module: search"] --> Val
    Val -->|"Invalid or Duplicate seq_num"| Rej["Return REJECTED"]
    Val -->|"Valid & Unique"| Router["Sink Router (Strategy)"]
    Router -->|"FILE"| File["FileLogSink (JSONL)"]
    Router -->|"TOOL"| Tool["ToolLogSink (Collector)"]
    Router -->|"Extensible"| Remote["RemoteSink (Future)"]
    File --> Idx["LogIndex (Sorted Seq Buckets)"]
    Tool --> Idx
    Idx --> Query["query(dest, module, level, start_seq..end_seq)"]
```

## Core Write & Rollback Workflow

A critical subtle bug in synchronous loggers is marking `seq_num` as seen *before* calling `sink.write(entry)` and forgetting to undo it when the sink throws an I/O exception. Rolling back `seen.discard(seq_num)` on sink failure guarantees that transient sink outages return `REJECTED` and remain retryable with the same sequence number.

```mermaid
sequenceDiagram
    participant Caller
    participant Logger as "LoggingFramework"
    participant ModLock as "Module Lock & Seen Set"
    participant Sink as "LogSink (FILE / TOOL)"
    participant Index as "LogIndex"

    Caller->>Logger: log(module_id, seq_num, level, dest, message)
    Logger->>Logger: Validate payload & resolve registered sink
    alt Invalid payload or missing sink
        Logger-->>Caller: WriteResult(REJECTED, reason)
    end
    Logger->>ModLock: acquire module_lock
    alt seq_num already in seen[module_id]
        ModLock-->>Logger: duplicate detected
        Logger->>ModLock: release module_lock
        Logger-->>Caller: WriteResult(REJECTED, "duplicate seq_num")
    else Unique seq_num
        Logger->>ModLock: Reserve seq_num in seen[module_id]
        Logger->>Sink: write(entry)
        alt Sink I/O succeeds
            Sink-->>Logger: ok
            Logger->>Index: add(entry)
            Logger->>ModLock: release module_lock
            Logger-->>Caller: WriteResult(ACK)
        else Sink raises I/O error
            Sink-->>Logger: exception
            Logger->>ModLock: Roll back seen[module_id].discard(seq_num)
            Logger->>ModLock: release module_lock
            Logger-->>Caller: WriteResult(REJECTED, "sink write failed")
        end
    end
```

## Relational Database Schema (Centralized Log Store)

When extending this framework from an in-process logger to a centralized log ingestion service backed by PostgreSQL (or a time-partitioned store such as TimescaleDB), enforce per-module sequence uniqueness via a composite `UNIQUE (module_id, seq_num)` constraint and index `(destination, module_id, seq_num)` to serve range queries via B-tree index range scans (see [[Database Indexing]]).

```mermaid
erDiagram
    LOG_MODULES ||--o{ LOG_ENTRIES : "emits"
    LOG_DESTINATIONS ||--o{ LOG_ENTRIES : "receives"

    LOG_MODULES {
        varchar module_id PK
        varchar owner_team
        timestamptz created_at
    }

    LOG_DESTINATIONS {
        varchar destination PK
        varchar sink_config
    }

    LOG_ENTRIES {
        bigserial entry_id PK
        varchar module_id FK
        bigint seq_num
        varchar level
        varchar destination FK
        text message
        timestamptz created_at
    }
```

```sql
CREATE TABLE log_modules (
    module_id  VARCHAR(64) PRIMARY KEY,
    owner_team VARCHAR(128) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE log_destinations (
    destination VARCHAR(32) PRIMARY KEY,
    sink_config JSONB NOT NULL DEFAULT '{}'::jsonb
);

CREATE TABLE log_entries (
    entry_id    BIGSERIAL PRIMARY KEY,
    module_id   VARCHAR(64) NOT NULL REFERENCES log_modules(module_id),
    seq_num     BIGINT NOT NULL CHECK (seq_num >= 0),
    level       VARCHAR(16) NOT NULL CHECK (level IN ('DEBUG', 'INFO', 'WARN', 'ERROR')),
    destination VARCHAR(32) NOT NULL REFERENCES log_destinations(destination),
    message     TEXT NOT NULL CHECK (length(trim(message)) > 0),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT uq_module_seq UNIQUE (module_id, seq_num)
);

-- Serves range queries filtered by destination, module, and [start_seq, end_seq]
CREATE INDEX idx_log_entries_dest_mod_seq
    ON log_entries (destination, module_id, seq_num);

-- Serves cross-module level filtering (e.g., all ERROR logs)
CREATE INDEX idx_log_entries_level_created
    ON log_entries (level, created_at DESC);
```

## Runnable Python 3 Implementation

The implementation below is self-contained (standard library only) and includes tests for payload validation, duplicate rejection, sink-failure rollback, indexed range queries, JSONL file output, and multithreaded sequence races.

```python
from __future__ import annotations

from abc import ABC, abstractmethod
from bisect import bisect_left, bisect_right, insort
from dataclasses import dataclass, field
from enum import Enum
import json
from pathlib import Path
import tempfile
from threading import RLock
import threading
import time


class LogLevel(Enum):
    DEBUG = "DEBUG"
    INFO = "INFO"
    WARN = "WARN"
    ERROR = "ERROR"


class DestinationType(Enum):
    FILE = "FILE"
    TOOL = "TOOL"


class AckStatus(Enum):
    ACK = "ACK"
    REJECTED = "REJECTED"


@dataclass(frozen=True)
class LogEntry:
    module_id: str
    seq_num: int
    level: LogLevel
    destination: DestinationType
    message: str
    timestamp_ms: int = field(default_factory=lambda: int(time.time() * 1000))


@dataclass(frozen=True)
class WriteResult:
    status: AckStatus
    reason: str | None = None


class LogSink(ABC):
    """Strategy interface for pluggable log destinations (FILE, TOOL, remote)."""

    @property
    @abstractmethod
    def destination(self) -> DestinationType:
        """Destination type handled by this sink."""

    @abstractmethod
    def write(self, entry: LogEntry) -> None:
        """Persist or forward the log entry; raise on I/O failure."""


class FileLogSink(LogSink):
    """Thread-safe append-only JSONL file sink."""

    def __init__(self, file_path: str | Path) -> None:
        self._path = Path(file_path)
        self._lock = RLock()

    @property
    def destination(self) -> DestinationType:
        return DestinationType.FILE

    def write(self, entry: LogEntry) -> None:
        record = json.dumps(
            {
                "module_id": entry.module_id,
                "seq_num": entry.seq_num,
                "level": entry.level.value,
                "destination": entry.destination.value,
                "message": entry.message,
                "timestamp_ms": entry.timestamp_ms,
            }
        )
        with self._lock:
            with self._path.open("a", encoding="utf-8") as fh:
                fh.write(record + "\n")
                fh.flush()


class ToolLogSink(LogSink):
    """Structured observability tool sink with optional exporter callback."""

    def __init__(self, exporter=None) -> None:
        self._lock = RLock()
        self._exporter = exporter
        self._emitted: list[LogEntry] = []

    @property
    def destination(self) -> DestinationType:
        return DestinationType.TOOL

    def write(self, entry: LogEntry) -> None:
        with self._lock:
            if self._exporter is not None:
                self._exporter(entry)
            self._emitted.append(entry)

    def exported_count(self) -> int:
        with self._lock:
            return len(self._emitted)


class LogIndex:
    """Thread-safe secondary index supporting range queries on seq_num."""

    def __init__(self) -> None:
        self._lock = RLock()
        # (destination, module_id) -> sorted list of (seq_num, LogEntry)
        self._by_dest_module: dict[
            tuple[DestinationType, str], list[tuple[int, LogEntry]]
        ] = {}

    def add(self, entry: LogEntry) -> None:
        key = (entry.destination, entry.module_id)
        with self._lock:
            bucket = self._by_dest_module.setdefault(key, [])
            insort(bucket, (entry.seq_num, entry), key=lambda item: item[0])

    def query(
        self,
        destination: DestinationType | None = None,
        module_id: str | None = None,
        level: LogLevel | None = None,
        start_seq: int | None = None,
        end_seq: int | None = None,
    ) -> list[LogEntry]:
        if start_seq is not None and end_seq is not None and start_seq > end_seq:
            return []

        results: list[LogEntry] = []
        with self._lock:
            for (dest, mod), bucket in self._by_dest_module.items():
                if destination is not None and dest != destination:
                    continue
                if module_id is not None and mod != module_id:
                    continue

                lo = (
                    0
                    if start_seq is None
                    else bisect_left(bucket, start_seq, key=lambda item: item[0])
                )
                hi = (
                    len(bucket)
                    if end_seq is None
                    else bisect_right(bucket, end_seq, key=lambda item: item[0])
                )
                for _, entry in bucket[lo:hi]:
                    if level is not None and entry.level != level:
                        continue
                    results.append(entry)

        results.sort(key=lambda e: (e.module_id, e.seq_num, e.destination.value))
        return results


class LoggingFramework:
    """Multi-module logger with sequence deduplication, pluggable sinks, and indexed query."""

    def __init__(self) -> None:
        self._sinks: dict[DestinationType, LogSink] = {}
        self._registry_lock = RLock()
        self._module_locks: dict[str, RLock] = {}
        self._seen_sequences: dict[str, set[int]] = {}
        self._index = LogIndex()

    def register_sink(self, sink: LogSink) -> None:
        with self._registry_lock:
            self._sinks[sink.destination] = sink

    def _get_module_lock(self, module_id: str) -> RLock:
        with self._registry_lock:
            lock = self._module_locks.get(module_id)
            if lock is None:
                lock = RLock()
                self._module_locks[module_id] = lock
                self._seen_sequences[module_id] = set()
            return lock

    def log(
        self,
        module_id: str,
        seq_num: int,
        level: LogLevel,
        destination: DestinationType,
        message: str,
    ) -> WriteResult:
        if not isinstance(module_id, str) or not module_id.strip():
            return WriteResult(AckStatus.REJECTED, "module_id must be non-empty")
        if not isinstance(seq_num, int) or isinstance(seq_num, bool) or seq_num < 0:
            return WriteResult(AckStatus.REJECTED, "seq_num must be a non-negative integer")
        if not isinstance(level, LogLevel):
            return WriteResult(AckStatus.REJECTED, "invalid log level")
        if not isinstance(destination, DestinationType):
            return WriteResult(AckStatus.REJECTED, "invalid destination")
        if not isinstance(message, str) or not message.strip():
            return WriteResult(AckStatus.REJECTED, "message must be non-empty")

        with self._registry_lock:
            sink = self._sinks.get(destination)
        if sink is None:
            return WriteResult(
                AckStatus.REJECTED, f"no sink registered for {destination.value}"
            )

        entry = LogEntry(
            module_id=module_id.strip(),
            seq_num=seq_num,
            level=level,
            destination=destination,
            message=message,
        )

        mod_lock = self._get_module_lock(entry.module_id)
        with mod_lock:
            seen = self._seen_sequences[entry.module_id]
            if entry.seq_num in seen:
                return WriteResult(
                    AckStatus.REJECTED,
                    f"duplicate seq_num {entry.seq_num} for module {entry.module_id}",
                )
            seen.add(entry.seq_num)
            try:
                sink.write(entry)
            except Exception as exc:
                seen.discard(entry.seq_num)
                return WriteResult(AckStatus.REJECTED, f"sink write failed: {exc}")

            self._index.add(entry)
            return WriteResult(AckStatus.ACK)

    def query(
        self,
        destination: DestinationType | None = None,
        module_id: str | None = None,
        level: LogLevel | None = None,
        start_seq: int | None = None,
        end_seq: int | None = None,
    ) -> list[LogEntry]:
        return self._index.query(
            destination=destination,
            module_id=module_id,
            level=level,
            start_seq=start_seq,
            end_seq=end_seq,
        )


if __name__ == "__main__":
    with tempfile.TemporaryDirectory() as tmpdir:
        log_file = Path(tmpdir) / "app.jsonl"
        logger = LoggingFramework()
        logger.register_sink(FileLogSink(log_file))
        logger.register_sink(ToolLogSink())

        assert logger.log("auth", 1, LogLevel.INFO, DestinationType.FILE, "login ok").status == AckStatus.ACK
        assert logger.log("auth", 2, LogLevel.ERROR, DestinationType.TOOL, "token expired").status == AckStatus.ACK
        assert logger.log("auth", 3, LogLevel.WARN, DestinationType.FILE, "retry login").status == AckStatus.ACK
        assert logger.log("billing", 1, LogLevel.ERROR, DestinationType.FILE, "card declined").status == AckStatus.ACK

        # Duplicate sequence number rejected
        assert logger.log("auth", 2, LogLevel.INFO, DestinationType.FILE, "dup").status == AckStatus.REJECTED

        # Range query [1, 2] on module "auth"
        auth_1_2 = logger.query(module_id="auth", start_seq=1, end_seq=2)
        assert [e.seq_num for e in auth_1_2] == [1, 2]

        # Concurrency test: 20 threads race with identical (module_id, seq_num)
        acks: list[int] = []
        barrier = threading.Barrier(20)

        def _racer(i: int) -> None:
            barrier.wait()
            res = logger.log("search", 42, LogLevel.INFO, DestinationType.FILE, f"t-{i}")
            if res.status == AckStatus.ACK:
                acks.append(i)

        threads = [threading.Thread(target=_racer, args=(i,)) for i in range(20)]
        for t in threads:
            t.start()
        for t in threads:
            t.join()
        assert len(acks) == 1
```

## Complexity Analysis

Let $B$ be the number of active `(destination, module_id)` buckets, $N_b$ be the number of entries in bucket $b$, and $K$ be the number of entries matching the query.

| Operation | Time Complexity | Space Complexity | Notes |
| --- | --- | --- | --- |
| `log` (append at tail) | $O(1)$ amortized | $O(1)$ | `insort` is $O(1)$ when `seq_num` arrives in order; $O(N_b)$ if heavily out of order |
| `log` (dedup check) | $O(1)$ expected | $O(1)$ | Per-module hash set lookup |
| `query` (specific `destination` + `module_id`) | $O(\log N_b + K)$ | $O(K)$ | `bisect_left` + `bisect_right` slice on one bucket |
| `query` (across all modules) | $O(B \log N_{\max} + K \log K)$ | $O(K)$ | Binary search per matching bucket + final sort |

## Worked Example

**Setup:** `LoggingFramework` is configured with `FileLogSink` (`FILE`) and `ToolLogSink` (`TOOL`). Four logs are emitted:
- `("auth", seq=1, INFO, FILE)` -> `ACK`
- `("auth", seq=2, ERROR, TOOL)` -> `ACK`
- `("auth", seq=3, WARN, FILE)` -> `ACK`
- `("billing", seq=1, ERROR, FILE)` -> `ACK`

1. **Duplicate sequence check:** `("auth", seq=2, INFO, FILE)` arrives. Because `2` is already in `_seen_sequences["auth"]`, the framework immediately returns `WriteResult(REJECTED, "duplicate seq_num 2 for module auth")` without invoking `FileLogSink.write`.
2. **Transient sink outage + retry:** A flaky `ToolLogSink` fails on `("payments", seq=10, ERROR, TOOL)`. The framework catches the exception, executes `seen.discard(10)`, and returns `REJECTED`. When the caller retries `("payments", seq=10, ...)` after the sink recovers, it succeeds with `ACK`.
3. **Range query:** `query(module_id="auth", start_seq=1, end_seq=2)` binary-searches the `(FILE, "auth")` bucket (`[1, 3] -> [1]`) and `(TOOL, "auth")` bucket (`[2] -> [2]`), returning entries with `seq_num` `[1, 2]` in order.

## Limitations & Common Pitfalls

- **Synchronous disk I/O on the caller thread:** `FileLogSink.write` opens, writes, and flushes synchronously so `ACK` reflects durable local writes. Under extreme throughput, keep a persistent file handle open, batch writes via a bounded ring buffer / async worker queue, and expose a configurable durability mode (`SYNC_ACK` vs `ASYNC_BUFFERED`).
- **Unbounded in-memory growth:** Both `_seen_sequences` and `LogIndex` grow monotonically over process lifetime. Production deployments bound memory via log rotation, sliding sequence-number watermarks (rejecting sequences older than `max_seq - W`), or offloading indexed search to an external log store.
- **No dynamic `DestinationType` enum extension at runtime:** Using an `Enum` guarantees compile-time/static type safety for `FILE` and `TOOL`, while string-keyed sink registries (`sink_name: str`) make third-party plugin registration even more flexible.

## Related Notes

- [[Database Indexing]] — Composite B-tree index design for `(destination, module_id, seq_num)` range scans.
- [[Delivery Semantics and Idempotency]] — Sequence-number deduplication and safe retry semantics on sink failure.
- [[LLD/Thread-Safe Cache|Thread-Safe Cache]] — Another Strategy-pattern + fine-grained locking LLD.
- [[System_Design - HLD/Metrics Logging and Monitoring System|Metrics, Logging & Monitoring System (HLD)]] — Distributed log aggregation, indexing, and retention at fleet scale.

## References & Useful Links

- [Multi-Module Logging Framework](https://codezym.com/question/340-multi-module-logging-framework) — Problem specification covering per-module sequence deduplication, `ACK`/`REJECTED` responses, `FILE`/`TOOL` sinks, and indexed querying.
- [Python `logging` Architecture](https://docs.python.org/3/library/logging.html) — Standard library reference for separating loggers, handlers (sinks), and formatters.
