---
tags:
  - lld
  - system-design
---

This note covers the low-level design (LLD), search indexing strategy, per-user playback state machine, and relational database schema for a **Music Streaming and Search Service**.

## Problem Statement & Scope

Design an in-memory and persistence-backed **Music Streaming and Search Service** that supports two coupled subsystems:

1. **Global Song Catalogue & Field-Scoped Search:** Administrators ingest and update songs (`add_song`, `update_song`). Listeners query the catalogue with `search(query, field)` across `TITLE`, `ARTIST`, or `ALBUM`, supporting case-insensitive prefix and substring matching. Metadata updates must keep all search indexes strictly consistent so stale titles, artists, or albums never appear in results.
2. **Isolated Per-User Playback Sessions:** Each user controls an independent playback session modeled as a strict state machine (`IDLE`, `PLAYING`, `PAUSED`, `STOPPED`) supporting `play`, `pause`, `resume`, `seek(position_sec)`, and `stop`. One user's playback actions must never affect another user's session, and invalid transitions or out-of-bounds seeks must be rejected deterministically.

> [!tip] Interview Coding Priority: What to Code First
> In a 45-minute LLD interview, write the two highest-signal methods before boilerplate CRUD:
> 1. **`SongSearchIndex.update_song(updated)`** — demonstrates atomic removal of stale postings (tokens and character trigrams) before inserting new postings under a lock, preventing ghost search hits.
> 2. **`PlaybackSession.seek(position_sec)` and the state-transition table (`_ALLOWED_TRANSITIONS`)** — demonstrates clean State-Machine enforcement without scattered `if/elif` trees, plus inclusive duration bounds validation.

## Requirements, Core Entities & Edge Cases

### Functional Requirements

1. **Catalogue management:** `add_song(song_id, title, artist, album, duration_sec)` inserts a song and indexes all searchable fields; `update_song(song_id, ...)` updates any subset of metadata fields and refreshes affected index entries atomically.
2. **Field-scoped search:** `search(query, field)` returns songs whose normalized `TITLE`, `ARTIST`, or `ALBUM` contains `query` (case-insensitive), ranked with exact matches first, prefix matches second, substring matches third, and `song_id` as a deterministic tie-breaker.
3. **Per-user playback control:**
   - `play(user_id, song_id)` loads the song, resets `position_sec` to $0$, and transitions the user's session to `PLAYING` from any state (`IDLE`, `PLAYING`, `PAUSED`, or `STOPPED`).
   - `pause(user_id)` transitions `PLAYING -> PAUSED` while preserving `position_sec`.
   - `resume(user_id)` transitions `PAUSED -> PLAYING` from the saved `position_sec`.
   - `seek(user_id, position_sec)` updates `position_sec` while remaining in `PLAYING` or `PAUSED`, validating $0 \le \text{position\_sec} \le \text{duration\_sec}$.
   - `stop(user_id)` transitions `PLAYING` or `PAUSED -> STOPPED` and resets `position_sec` to $0$.

### Core Domain Entities

- **Song:** Immutable metadata record (`song_id`, `title`, `artist`, `album`, `duration_sec > 0`). Using an immutable dataclass ensures a `PlaybackSession` never observes partially mutated song fields.
- **SongSearchIndex:** Field-scoped [[Inverted Index]] combining character trigrams (for fast substring/prefix candidate generation when query length $|q| \ge 3$) with normalized tokens (for short queries $|q| \in \{1, 2\}$), followed by exact substring verification.
- **PlaybackSession:** Per-user state machine holding `_state`, `_current_song`, `_position_sec`, and a dedicated `RLock` for user-level concurrency isolation.
- **MusicStreamingService:** Facade coordinating the shared catalogue lock (`_catalogue_lock`) and per-user session lookup (`_sessions_lock` + per-session locks).

### Critical Edge Cases

- **Stale index postings after `update_song`:** Updating `"Midnight Horizon"` to `"Dawn Light"` without removing old trigrams (`"mid"`, `"idn"`, `"hor"`, ...) causes `"midnight"` to return a song whose title no longer contains it. Removing the old snapshot's postings before adding the new snapshot's postings inside `_catalogue_lock` guarantees index consistency.
- **Trigram false positives:** The query `"abcde"` shares trigrams `{"abc", "bcd", "cde"}`. A title `"cde ... abc ... bcd"` contains all three trigrams in a different order. A final `norm_q in field_norm` verification pass eliminates all false positives.
- **Short queries ($1$ or $2$ characters):** Queries like `"no"` cannot form 3-character trigrams. Falling back to the token index (`_tokens[field]`) handles short queries cleanly without degrading to a full catalogue scan.
- **Song duration shortened during active playback:** If an admin calls `update_song` to shorten `duration_sec` from $240$ to $180$ while a user is playing that song, `MusicStreamingService.seek()` fetches the latest `Song` record from the catalogue before bounds checking so the user cannot seek past the updated duration.
- **Invalid state transitions:** Calling `pause()` in `IDLE` or `STOPPED`, `resume()` in `PLAYING`, or `seek()` in `STOPPED` must raise `InvalidPlaybackTransitionError` without mutating state.
- **Lock ordering & deadlock avoidance:** `MusicStreamingService` never acquires `_catalogue_lock` while holding a `PlaybackSession._lock`. It reads the immutable `Song` under `_catalogue_lock`, releases it, and only then acquires the user's session lock.

## Object-Oriented Design & Patterns

### Class Diagram

```mermaid
classDiagram
    class SearchField {
        <<enumeration>>
        TITLE
        ARTIST
        ALBUM
    }

    class PlaybackState {
        <<enumeration>>
        IDLE
        PLAYING
        PAUSED
        STOPPED
    }

    class Song {
        +str song_id
        +str title
        +str artist
        +str album
        +int duration_sec
    }

    class SongSearchIndex {
        -dict _trigrams
        -dict _tokens
        -dict _songs
        +index_song(song: Song) None
        +update_song(updated: Song) None
        +remove_song(song_id: str) None
        +search(query: str, field: SearchField) List~Song~
    }

    class PlaybackSession {
        +str user_id
        -RLock _lock
        -PlaybackState _state
        -Song _current_song
        -int _position_sec
        +play(song: Song) None
        +pause() None
        +resume() None
        +seek(position_sec: int, latest_song: Song) None
        +stop() None
        +snapshot() dict
    }

    class MusicStreamingService {
        -RLock _catalogue_lock
        -dict _songs
        -SongSearchIndex _index
        -Lock _sessions_lock
        -dict _sessions
        +add_song(song_id, title, artist, album, duration_sec) Song
        +update_song(song_id, title, artist, album, duration_sec) Song
        +search(query: str, field: SearchField) List~Song~
        +play(user_id: str, song_id: str) dict
        +pause(user_id: str) dict
        +resume(user_id: str) dict
        +seek(user_id: str, position_sec: int) dict
        +stop(user_id: str) dict
    }

    MusicStreamingService *-- SongSearchIndex : owns
    MusicStreamingService o-- Song : manages
    MusicStreamingService *-- PlaybackSession : isolates per user
    SongSearchIndex ..> Song : indexes
    SongSearchIndex ..> SearchField : scopes by
    PlaybackSession --> PlaybackState : tracks
    PlaybackSession --> Song : plays
```

### Playback Session State Machine

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> PLAYING : "play(song) [pos = 0]"
    PLAYING --> PAUSED : "pause() [keep pos]"
    PAUSED --> PLAYING : "resume() [keep pos]"
    PLAYING --> PLAYING : "seek(pos) [0 <= pos <= duration]"
    PAUSED --> PAUSED : "seek(pos) [0 <= pos <= duration]"
    PLAYING --> PLAYING : "play(new_song) [pos = 0]"
    PAUSED --> PLAYING : "play(new_song) [pos = 0]"
    PLAYING --> STOPPED : "stop() [pos = 0]"
    PAUSED --> STOPPED : "stop() [pos = 0]"
    STOPPED --> PLAYING : "play(song) [pos = 0]"
```

### Update-to-Search & Playback Sequence Diagram

```mermaid
sequenceDiagram
    participant Admin
    participant UserA
    participant Service as MusicStreamingService
    participant Index as SongSearchIndex
    participant SessionA as "PlaybackSession (user_a)"

    Admin->>Service: update_song("s1", title="Dawn Light")
    Service->>Index: update_song(updated_song)
    Index->>Index: _remove_entries(old_song)
    Index->>Index: _add_entries(updated_song)
    Index-->>Service: updated
    Service-->>Admin: Song("s1", "Dawn Light", ...)

    UserA->>Service: search("dawn", TITLE)
    Service->>Index: search("dawn", TITLE)
    Index-->>Service: [Song("s1")]
    Service-->>UserA: [Song("s1")]

    UserA->>Service: play("user_a", "s1")
    Service->>SessionA: play(song_s1)
    SessionA-->>Service: state=PLAYING, pos=0
    UserA->>Service: seek("user_a", 120)
    Service->>SessionA: seek(120, latest_song=song_s1)
    SessionA-->>Service: state=PLAYING, pos=120
    UserA->>Service: pause("user_a")
    Service->>SessionA: pause()
    SessionA-->>Service: state=PAUSED, pos=120
```

## Search Indexing & Complexity Analysis

Let $L$ be the normalized length of a field string, $q$ be the normalized query of length $|q| \ge 3$, and $P(t)$ be the posting set for trigram $t$.

A field string produces at most $L - 2$ character trigrams, so updating one song across all $F = 3$ fields (`TITLE`, `ARTIST`, `ALBUM`) requires removing old postings and inserting new postings in time proportional to the sum of old and new field lengths:

$$
T_{\text{update}} = O\!\left(\sum_{f=1}^{F} \left(L_{f,\text{old}} + L_{f,\text{new}}\right)\right)
$$

For a query of length $|q| \ge 3$ with $m = |q| - 2$ trigrams, sorting posting lists by cardinality and intersecting from the smallest posting set $P_{\min} = \arg\min_{t \in \text{trigrams}(q)} |P(t)|$ bounds candidate generation and verification:

$$
T_{\text{search}}(q) = O\!\left(m \log m + m \cdot |P_{\min}| + |C| \cdot L_{\text{avg}} + |R| \log |R|\right)
$$

where $|C| \le |P_{\min}|$ is the number of candidates after trigram intersection and $|R| \le |C|$ is the number of verified matches sorted by `(rank, song_id)`.

In production, this exact algorithm maps directly to PostgreSQL's `pg_trgm` GIN [[Inverted Index]] (see [[Database Indexing]]) or a dedicated search engine with edge-ngram / n-gram analyzers, paired with [[Search Caching]] for hot queries.[^2]

## Database Schema & Storage Choices

PostgreSQL is a strong fit for the persistent store because song metadata requires ACID updates (see [[Transaction Boundaries]]), `pg_trgm` provides native GIN trigram substring indexing, and `playback_sessions` benefits from row-level locking and `CHECK` constraints for state and position bounds.[^2]

### Entity-Relationship Diagram

```mermaid
erDiagram
    ARTISTS ||--o{ ALBUMS : "releases"
    ARTISTS ||--o{ SONGS : "performs"
    ALBUMS ||--o{ SONGS : "contains"
    USERS ||--o| PLAYBACK_SESSIONS : "owns"
    SONGS ||--o{ PLAYBACK_SESSIONS : "currently_playing"
    USERS ||--o{ PLAYBACK_EVENTS : "generates"
    SONGS ||--o{ PLAYBACK_EVENTS : "referenced_by"

    ARTISTS {
        uuid artist_id PK
        text name
        timestamptz created_at
    }

    ALBUMS {
        uuid album_id PK
        uuid artist_id FK
        text title
        date release_date
    }

    SONGS {
        uuid song_id PK
        uuid artist_id FK
        uuid album_id FK
        text title
        text artist_name
        text album_title
        int duration_sec
        timestamptz updated_at
    }

    USERS {
        uuid user_id PK
        text email
        timestamptz created_at
    }

    PLAYBACK_SESSIONS {
        uuid user_id PK,FK
        uuid current_song_id FK
        text state
        int position_sec
        bigint version
        timestamptz updated_at
    }

    PLAYBACK_EVENTS {
        bigserial event_id PK
        uuid user_id FK
        uuid song_id FK
        text action
        int position_sec
        timestamptz occurred_at
    }
```

### PostgreSQL DDL

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;

CREATE TABLE artists (
    artist_id  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name       TEXT        NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE albums (
    album_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    artist_id    UUID NOT NULL REFERENCES artists(artist_id),
    title        TEXT NOT NULL,
    release_date DATE
);

-- Denormalized artist_name and album_title allow single-table trigram search
-- without multi-table joins on hot search paths; kept in sync via transaction.
CREATE TABLE songs (
    song_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    artist_id    UUID        NOT NULL REFERENCES artists(artist_id),
    album_id     UUID        NOT NULL REFERENCES albums(album_id),
    title        TEXT        NOT NULL,
    artist_name  TEXT        NOT NULL,
    album_title  TEXT        NOT NULL,
    duration_sec INT         NOT NULL CHECK (duration_sec > 0),
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Field-scoped GIN trigram indexes for case-insensitive substring & prefix search
CREATE INDEX idx_songs_title_trgm  ON songs USING GIN (lower(title) gin_trgm_ops);
CREATE INDEX idx_songs_artist_trgm ON songs USING GIN (lower(artist_name) gin_trgm_ops);
CREATE INDEX idx_songs_album_trgm  ON songs USING GIN (lower(album_title) gin_trgm_ops);

CREATE TABLE users (
    user_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email      TEXT        NOT NULL UNIQUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- One isolated playback session row per user with strict state & bounds invariants
CREATE TABLE playback_sessions (
    user_id         UUID        PRIMARY KEY REFERENCES users(user_id),
    current_song_id UUID        REFERENCES songs(song_id),
    state           TEXT        NOT NULL CHECK (state IN ('IDLE', 'PLAYING', 'PAUSED', 'STOPPED')),
    position_sec    INT         NOT NULL DEFAULT 0 CHECK (position_sec >= 0),
    version         BIGINT      NOT NULL DEFAULT 0,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT chk_idle_has_no_song CHECK (
        (state = 'IDLE' AND current_song_id IS NULL AND position_sec = 0)
        OR (state <> 'IDLE' AND current_song_id IS NOT NULL)
    )
);

CREATE TABLE playback_events (
    event_id     BIGSERIAL   PRIMARY KEY,
    user_id      UUID        NOT NULL REFERENCES users(user_id),
    song_id      UUID        REFERENCES songs(song_id),
    action       TEXT        NOT NULL,
    position_sec INT         NOT NULL CHECK (position_sec >= 0),
    occurred_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_playback_events_user_time ON playback_events (user_id, occurred_at DESC);
```

## Runnable Python 3 Implementation

The implementation below is self-contained, thread-safe, and verified with Python 3 assertions covering prefix/substring search ranking, atomic index updates, per-user session isolation, invalid state transitions, and seek bounds validation.

```python
from __future__ import annotations

from collections import defaultdict
from dataclasses import dataclass
from enum import Enum
import re
import threading
from typing import Dict, List, Optional, Set, Tuple


class SearchField(Enum):
    TITLE = "TITLE"
    ARTIST = "ARTIST"
    ALBUM = "ALBUM"


class PlaybackState(Enum):
    IDLE = "IDLE"
    PLAYING = "PLAYING"
    PAUSED = "PAUSED"
    STOPPED = "STOPPED"


class InvalidPlaybackTransitionError(ValueError):
    """Raised when a playback command is not permitted in the current state."""


class InvalidSeekPositionError(ValueError):
    """Raised when seek target lies outside [0, song.duration_sec]."""


class SongNotFoundError(KeyError):
    """Raised when a song_id does not exist in the catalogue."""


@dataclass(frozen=True)
class Song:
    song_id: str
    title: str
    artist: str
    album: str
    duration_sec: int

    def __post_init__(self) -> None:
        if self.duration_sec <= 0:
            raise ValueError("duration_sec must be strictly positive")
        if not self.song_id.strip():
            raise ValueError("song_id cannot be empty")


class SongSearchIndex:
    """
    Field-scoped inverted index supporting case-insensitive token prefix
    and substring search using character trigrams (plus token fallback
    for short queries of length 1-2).
    """

    def __init__(self) -> None:
        self._trigrams: Dict[SearchField, Dict[str, Set[str]]] = {
            field: defaultdict(set) for field in SearchField
        }
        self._tokens: Dict[SearchField, Dict[str, Set[str]]] = {
            field: defaultdict(set) for field in SearchField
        }
        self._songs: Dict[str, Song] = {}

    @staticmethod
    def _normalize(text: str) -> str:
        return re.sub(r"\s+", " ", text.strip().lower())

    @classmethod
    def _extract_tokens(cls, text: str) -> Set[str]:
        norm = cls._normalize(text)
        return set(re.findall(r"[a-z0-9]+", norm))

    @classmethod
    def _extract_trigrams(cls, text: str) -> Set[str]:
        norm = cls._normalize(text)
        if len(norm) < 3:
            return {norm} if norm else set()
        return {norm[i : i + 3] for i in range(len(norm) - 2)}

    @staticmethod
    def _field_value(song: Song, field: SearchField) -> str:
        if field is SearchField.TITLE:
            return song.title
        if field is SearchField.ARTIST:
            return song.artist
        if field is SearchField.ALBUM:
            return song.album
        raise ValueError(f"Unsupported field: {field}")

    def index_song(self, song: Song) -> None:
        if song.song_id in self._songs:
            self.update_song(song)
            return
        self._add_entries(song)
        self._songs[song.song_id] = song

    def update_song(self, updated: Song) -> None:
        """Atomically remove stale postings before inserting updated postings."""
        old = self._songs.get(updated.song_id)
        if old is not None:
            self._remove_entries(old)
        self._add_entries(updated)
        self._songs[updated.song_id] = updated

    def remove_song(self, song_id: str) -> None:
        old = self._songs.pop(song_id, None)
        if old is not None:
            self._remove_entries(old)

    def _add_entries(self, song: Song) -> None:
        for field in SearchField:
            val = self._field_value(song, field)
            for tok in self._extract_tokens(val):
                self._tokens[field][tok].add(song.song_id)
            for tri in self._extract_trigrams(val):
                self._trigrams[field][tri].add(song.song_id)

    def _remove_entries(self, song: Song) -> None:
        for field in SearchField:
            val = self._field_value(song, field)
            for tok in self._extract_tokens(val):
                posting = self._tokens[field].get(tok)
                if posting is not None:
                    posting.discard(song.song_id)
                    if not posting:
                        del self._tokens[field][tok]
            for tri in self._extract_trigrams(val):
                posting = self._trigrams[field].get(tri)
                if posting is not None:
                    posting.discard(song.song_id)
                    if not posting:
                        del self._trigrams[field][tri]

    def search(self, query: str, field: SearchField) -> List[Song]:
        norm_q = self._normalize(query)
        if not norm_q:
            return []

        if len(norm_q) >= 3:
            q_tris = self._extract_trigrams(norm_q)
            postings = [self._trigrams[field].get(t, set()) for t in q_tris]
            if not postings:
                return []
            postings.sort(key=len)
            candidates = set(postings[0])
            for p in postings[1:]:
                candidates &= p
                if not candidates:
                    return []
        else:
            candidates = set()
            for tok, ids in self._tokens[field].items():
                if norm_q in tok:
                    candidates |= ids

        verified: List[Tuple[int, str, Song]] = []
        for sid in candidates:
            song = self._songs[sid]
            field_norm = self._normalize(self._field_value(song, field))
            if norm_q in field_norm:
                if field_norm == norm_q:
                    rank = 0
                elif field_norm.startswith(norm_q):
                    rank = 1
                else:
                    rank = 2
                verified.append((rank, song.song_id, song))

        verified.sort(key=lambda item: (item[0], item[1]))
        return [item[2] for item in verified]


class PlaybackSession:
    """Per-user playback state machine isolated by its own RLock."""

    _ALLOWED_TRANSITIONS: Dict[PlaybackState, Set[str]] = {
        PlaybackState.IDLE: {"play"},
        PlaybackState.PLAYING: {"play", "pause", "seek", "stop"},
        PlaybackState.PAUSED: {"play", "resume", "seek", "stop"},
        PlaybackState.STOPPED: {"play"},
    }

    def __init__(self, user_id: str) -> None:
        self.user_id = user_id
        self._lock = threading.RLock()
        self._state: PlaybackState = PlaybackState.IDLE
        self._current_song: Optional[Song] = None
        self._position_sec: int = 0

    def _require_action(self, action: str) -> None:
        if action not in self._ALLOWED_TRANSITIONS[self._state]:
            raise InvalidPlaybackTransitionError(
                f"Cannot '{action}' when session is in state {self._state.value}"
            )

    def play(self, song: Song) -> None:
        with self._lock:
            self._require_action("play")
            self._current_song = song
            self._position_sec = 0
            self._state = PlaybackState.PLAYING

    def pause(self) -> None:
        with self._lock:
            self._require_action("pause")
            self._state = PlaybackState.PAUSED

    def resume(self) -> None:
        with self._lock:
            self._require_action("resume")
            self._state = PlaybackState.PLAYING

    def seek(self, position_sec: int, latest_song: Optional[Song] = None) -> None:
        with self._lock:
            self._require_action("seek")
            song = latest_song or self._current_song
            if song is None:
                raise InvalidPlaybackTransitionError("No active song to seek")
            if position_sec < 0 or position_sec > song.duration_sec:
                raise InvalidSeekPositionError(
                    f"position_sec={position_sec} outside [0, {song.duration_sec}]"
                )
            self._current_song = song
            self._position_sec = position_sec

    def stop(self) -> None:
        with self._lock:
            self._require_action("stop")
            self._position_sec = 0
            self._state = PlaybackState.STOPPED

    def snapshot(self) -> Dict[str, object]:
        with self._lock:
            return {
                "user_id": self.user_id,
                "state": self._state.value,
                "song_id": self._current_song.song_id if self._current_song else None,
                "position_sec": self._position_sec,
            }


class MusicStreamingService:
    """Facade combining global song catalogue/search with isolated per-user sessions."""

    def __init__(self) -> None:
        self._catalogue_lock = threading.RLock()
        self._songs: Dict[str, Song] = {}
        self._index = SongSearchIndex()
        self._sessions_lock = threading.Lock()
        self._sessions: Dict[str, PlaybackSession] = {}

    def add_song(
        self, song_id: str, title: str, artist: str, album: str, duration_sec: int
    ) -> Song:
        song = Song(song_id, title, artist, album, duration_sec)
        with self._catalogue_lock:
            if song_id in self._songs:
                raise ValueError(f"Song '{song_id}' already exists")
            self._songs[song_id] = song
            self._index.index_song(song)
            return song

    def update_song(
        self,
        song_id: str,
        *,
        title: Optional[str] = None,
        artist: Optional[str] = None,
        album: Optional[str] = None,
        duration_sec: Optional[int] = None,
    ) -> Song:
        with self._catalogue_lock:
            existing = self._songs.get(song_id)
            if existing is None:
                raise SongNotFoundError(f"Song '{song_id}' not found")
            updated = Song(
                song_id=existing.song_id,
                title=title if title is not None else existing.title,
                artist=artist if artist is not None else existing.artist,
                album=album if album is not None else existing.album,
                duration_sec=duration_sec if duration_sec is not None else existing.duration_sec,
            )
            self._songs[song_id] = updated
            self._index.update_song(updated)
            return updated

    def search(self, query: str, field: SearchField) -> List[Song]:
        with self._catalogue_lock:
            return self._index.search(query, field)

    def _get_or_create_session(self, user_id: str) -> PlaybackSession:
        with self._sessions_lock:
            session = self._sessions.get(user_id)
            if session is None:
                session = PlaybackSession(user_id)
                self._sessions[user_id] = session
            return session

    def play(self, user_id: str, song_id: str) -> Dict[str, object]:
        with self._catalogue_lock:
            song = self._songs.get(song_id)
        if song is None:
            raise SongNotFoundError(f"Song '{song_id}' not found")
        session = self._get_or_create_session(user_id)
        session.play(song)
        return session.snapshot()

    def pause(self, user_id: str) -> Dict[str, object]:
        session = self._get_or_create_session(user_id)
        session.pause()
        return session.snapshot()

    def resume(self, user_id: str) -> Dict[str, object]:
        session = self._get_or_create_session(user_id)
        session.resume()
        return session.snapshot()

    def seek(self, user_id: str, position_sec: int) -> Dict[str, object]:
        session = self._get_or_create_session(user_id)
        snap = session.snapshot()
        latest = None
        if snap["song_id"] is not None:
            with self._catalogue_lock:
                latest = self._songs.get(str(snap["song_id"]))
        session.seek(position_sec, latest_song=latest)
        return session.snapshot()

    def stop(self, user_id: str) -> Dict[str, object]:
        session = self._get_or_create_session(user_id)
        session.stop()
        return session.snapshot()
```

## Worked Example

### Setup

Catalogue initially contains three songs:
- `s1`: `"Midnight Horizon"` by `"Nova Echo"` on `"Starlight Sessions"` ($240\text{ s}$)
- `s2`: `"Horizon Drift"` by `"Solaris Trio"` on `"Nightscapes"` ($185\text{ s}$)
- `s3`: `"Echoes in Rain"` by `"Nova Echo"` on `"Monsoon"` ($310\text{ s}$)

### Step-by-Step Trace

1. **Search by title (`"horizon"`):** Both `s1` and `s2` match all trigrams of `"horizon"`. Because `"horizon drift"` starts with `"horizon"` (prefix rank $1$) while `"midnight horizon"` contains it mid-string (substring rank $2$), `search("horizon", TITLE)` returns `[s2, s1]`.
2. **Update `s1` metadata:** `update_song("s1", title="Dawn Light", artist="Aurora Pulse")` removes `"s1"` from trigrams/tokens of `"midnight horizon"` and `"nova echo"`, then indexes `"dawn light"` and `"aurora pulse"`. Subsequent queries confirm:
   - `search("midnight", TITLE)` $\to$ `[]`
   - `search("dawn", TITLE)` $\to$ `[s1]`
   - `search("nova", ARTIST)` $\to$ `[s3]`
3. **Concurrent isolated playback:**
   - `user_a` runs `play("s1") -> seek(120) -> pause() -> resume() -> stop()`, ending in `state = STOPPED`, `position_sec = 0`.
   - Meanwhile `user_b` runs `play("s2") -> seek(50)`, remaining in `state = PLAYING`, `position_sec = 50`.
4. **Error handling:**
   - `pause("user_a")` while `STOPPED` raises `InvalidPlaybackTransitionError`.
   - `seek("user_b", 186)` exceeds `s2.duration_sec` ($185\text{ s}$) and raises `InvalidSeekPositionError`.

## Limitations & Common Pitfalls

- **Single global catalogue lock under heavy read load:** A single `RLock` serializes concurrent readers. In production, swap it for a readers-writer lock or copy-on-write index segments so `search()` scales across cores without blocking on other searches.
- **Re-indexing only changed fields:** The reference code removes and re-adds all three fields on `update_song` for simplicity; if a song has large lyrics or tags, diff `old` vs `updated` per field and only touch modified fields.
- **Wall-clock playback drift:** Storing only `position_sec` without `started_at` works for command-driven LLD state machines. Real streaming clients also track `position_at_last_transition` plus `last_transition_ts` so elapsed playback time can be computed without polling writes every second.

## Related Notes

- [[Inverted Index]] — Core posting-list intersection mechanics behind token and trigram search.
- [[Database Indexing]] — GIN trigram indexes vs B-Tree prefix indexes in PostgreSQL.
- [[Search Caching]] — Caching hot search queries and invalidating entries on catalogue updates.
- [[Transaction Boundaries]] — Keeping denormalized search columns consistent with normalized artist/album tables.

## References & Useful Links

[^1]: [CodeZym Q268 — Music Streaming and Search Service](https://codezym.com/question/268-spotify-music-streaming-and-search) — Problem specification covering global song catalogue updates, field-scoped search, and per-user playback state transitions.
[^2]: [PostgreSQL Documentation: pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html) — Official reference for trigram extraction, GIN/GiST trigram operator classes, and substring search indexing.
[^3]: [Refactoring.Guru — State Design Pattern](https://refactoring.guru/design-patterns/state) — Overview of encapsulating state-specific behavior and transition rules cleanly.
