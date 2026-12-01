---
tags:
  - lld
  - system-design
---

## Problem Statement & Requirements

Design the **low-level backend architecture** (relational schema, composite indexes, REST API contracts, opaque cursor pagination, and modular service classes) for a **social media feed service** supporting user follows, post publishing with media metadata, home and profile timelines, likes, and visibility controls.

For the distributed scaling architecture (capacity estimation, multi-shard Redis timelines, and asynchronous fan-out pipelines), see [[System_Design - HLD/Social Media Feed|Social Media Feed (HLD)]]. For the core in-memory $k$-way heap merge algorithm, see [[LeetCode/Heap and Priority Queue/Design Twitter|Design Twitter]].

### Functional Requirements

- **Social graph:** Users can follow and unfollow other users (idempotently, disallowing self-follows).
- **Post publishing & visibility:** Users create posts with text, structured media metadata (image/video URLs, MIME types, dimensions), and visibility (`PUBLIC` or `FOLLOWERS_ONLY`), and can soft-delete their own posts.
- **Engagement:** Users can like and unlike posts idempotently without double-counting.
- **Home timeline:** Retrieve a reverse-chronological, cursor-paginated feed of visible posts from followed accounts (and optionally the viewer's own posts).
- **User profile timeline:** Retrieve a cursor-paginated list of posts authored by a specific user, enforcing visibility rules relative to the viewer.

### Non-Functional Requirements

- **Stable pagination under live writes:** Cursor-based keyset pagination must never return duplicate items or silently skip posts when new posts arrive between pages.[^no-offset]
- **Index-aligned queries:** Every timeline read and fan-out lookup must hit a composite B-Tree index in $O(\log N + k)$ time without full scans or in-memory sorts.[^pg-indexes]
- **Pluggable feed generation:** Decouple push (`FanOutOnWriteStrategy`), pull (`FanOutOnReadStrategy`), and hybrid (`HybridFeedStrategy`) assembly behind a single Strategy interface.
- **Strict authorization and clean transaction boundaries:** Enforce object-level authorization on every read and mutation (see [[API Authorization Patterns]]) and keep database transactions short and isolated from external I/O (see [[Transaction Boundaries]]).

## Database Schema & Storage Choices

A relational database such as PostgreSQL serves as the durable source of truth for users, social graph edges, posts, likes, and a precomputed `feed_items` inbox table (which can later be offloaded to Redis Sorted Sets at higher scale while keeping the same repository interface).

```mermaid
erDiagram
    USERS ||--o{ FOLLOWS : "follower_id"
    USERS ||--o{ FOLLOWS : "followee_id"
    USERS ||--o{ POSTS : "authors"
    USERS ||--o{ POST_LIKES : "likes"
    POSTS ||--o{ POST_LIKES : "receives"
    USERS ||--o{ FEED_ITEMS : "recipient_id"
    POSTS ||--o{ FEED_ITEMS : "referenced_in"

    USERS {
        bigint user_id PK
        varchar handle UK
        int follower_count
        boolean is_celebrity
        timestamptz created_at
    }

    FOLLOWS {
        bigint follower_id PK,FK
        bigint followee_id PK,FK
        timestamptz created_at
    }

    POSTS {
        bigint post_id PK
        bigint author_id FK
        text body
        jsonb media_metadata
        varchar visibility
        int like_count
        boolean is_deleted
        varchar idempotency_key
        timestamptz created_at
    }

    POST_LIKES {
        bigint post_id PK,FK
        bigint user_id PK,FK
        timestamptz created_at
    }

    FEED_ITEMS {
        bigint recipient_id PK,FK
        bigint post_id PK,FK
        bigint author_id FK
        timestamptz created_at
    }
```

### PostgreSQL DDL & Index Alignment

```sql
CREATE TABLE users (
    user_id         BIGINT PRIMARY KEY,
    handle          VARCHAR(32) NOT NULL UNIQUE,
    follower_count  INTEGER NOT NULL DEFAULT 0 CHECK (follower_count >= 0),
    is_celebrity    BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Composite PK serves outbound queries ("who does user X follow?").
CREATE TABLE follows (
    follower_id     BIGINT NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    followee_id     BIGINT NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (follower_id, followee_id),
    CHECK (follower_id <> followee_id)
);

-- Reverse composite index serves inbound fan-out ("who follows author Y?").
CREATE INDEX idx_follows_followee
    ON follows (followee_id, follower_id);

CREATE TABLE posts (
    post_id          BIGINT PRIMARY KEY, -- 64-bit Snowflake / time-ordered ID
    author_id        BIGINT NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    body             TEXT NOT NULL CHECK (char_length(body) BETWEEN 1 AND 4000),
    media_metadata   JSONB NOT NULL DEFAULT '[]'::jsonb,
    visibility       VARCHAR(16) NOT NULL DEFAULT 'PUBLIC'
                     CHECK (visibility IN ('PUBLIC', 'FOLLOWERS_ONLY')),
    like_count       INTEGER NOT NULL DEFAULT 0 CHECK (like_count >= 0),
    is_deleted       BOOLEAN NOT NULL DEFAULT FALSE,
    idempotency_key  VARCHAR(64),
    created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (author_id, idempotency_key)
);

-- Serves profile timelines and celebrity pull queries via keyset pagination.
CREATE INDEX idx_posts_author_timeline
    ON posts (author_id, created_at DESC, post_id DESC)
    WHERE is_deleted = FALSE;

-- Composite PK enforces at most one like per (post, user) naturally.
CREATE TABLE post_likes (
    post_id         BIGINT NOT NULL REFERENCES posts(post_id) ON DELETE CASCADE,
    user_id         BIGINT NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (post_id, user_id)
);

-- Precomputed inbox for push fan-out; PK deduplicates retries idempotently.
CREATE TABLE feed_items (
    recipient_id    BIGINT NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    post_id         BIGINT NOT NULL REFERENCES posts(post_id) ON DELETE CASCADE,
    author_id       BIGINT NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    created_at      TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (recipient_id, post_id)
);

-- Keyset-aligned covering index for home timeline scans without heap sorting.
CREATE INDEX idx_feed_items_inbox
    ON feed_items (recipient_id, created_at DESC, post_id DESC)
    INCLUDE (author_id);
```

### Why These Indexes Matter

- **Bidirectional follow lookups:** The primary key `(follower_id, followee_id)` answers "who does Alice follow?" and checks `is_following(alice, bob)` in $O(\log N)$. The reverse index `(followee_id, follower_id)` answers "who follows Bob?" for push fan-out without scanning the entire `follows` table (see [[Database Indexing]]).
- **Deterministic tie-breaking in keyset pagination:** Two posts can share the same `created_at` timestamp (microsecond collision or batch insert). Including `post_id DESC` as a deterministic tie-breaker ensures a strict total order.
- **Exact B-Tree alignment for tuple predicates:** PostgreSQL executes row-value comparisons directly against a multicolumn B-Tree index when the column order and sort directions match:[^pg-indexes][^no-offset]

```sql
-- Home timeline inbox keyset query (fetch limit + 1 to detect has_next_page)
SELECT fi.post_id, fi.author_id, fi.created_at
FROM feed_items AS fi
WHERE fi.recipient_id = $1
  AND (fi.created_at, fi.post_id) < ($2, $3)
ORDER BY fi.created_at DESC, fi.post_id DESC
LIMIT $4;
```

Because `idx_feed_items_inbox` orders `(recipient_id, created_at DESC, post_id DESC)` and includes `author_id`, PostgreSQL performs an **index-only seek** directly to the cursor tuple and reads only `limit + 1` sequential leaf entries — never sorting in memory and never scanning skipped pages.

## API Design (REST + Cursor Pagination)

### Endpoint Contracts

| Method & Path | Purpose | Idempotency Mechanism | Authorization Check |
|---|---|---|---|
| `POST /v1/posts` | Publish a post with media metadata & visibility | `Idempotency-Key` header + `UNIQUE (author_id, idempotency_key)` | Authenticated caller becomes `author_id` |
| `DELETE /v1/posts/{post_id}` | Soft-delete a post (`is_deleted = TRUE`) | Naturally idempotent (`204` if already deleted by owner) | Owner only (`post.author_id == viewer_id`) |
| `POST /v1/users/{user_id}/follow` | Follow a user | `INSERT ... ON CONFLICT DO NOTHING` | Authenticated caller; reject `viewer_id == user_id` (`400`) |
| `DELETE /v1/users/{user_id}/follow` | Unfollow a user | `DELETE` returning `204` even if absent | Authenticated caller |
| `POST /v1/posts/{post_id}/likes` | Like a post | `INSERT ... ON CONFLICT DO NOTHING` (increment count only when inserted) | Viewer must have read visibility on the post |
| `DELETE /v1/posts/{post_id}/likes` | Unlike a post | `DELETE` (decrement count only when row existed) | Authenticated caller |
| `GET /v1/feed?cursor=...&limit=20` | Authenticated home timeline | Safe read (`GET`) | Scoped strictly to authenticated `viewer_id` |
| `GET /v1/users/{user_id}/posts?cursor=...&limit=20` | User profile feed | Safe read (`GET`) | Filter `FOLLOWERS_ONLY` unless `viewer_id == user_id` or active follow edge exists |

### Example Request & Response Payloads

**Create Post (`POST /v1/posts`):**

```json
{
  "body": "Shipped cursor-based pagination today.",
  "visibility": "PUBLIC",
  "media_metadata": [
    {
      "media_id": "med_9012",
      "media_type": "image/webp",
      "url": "https://cdn.example.net/u101/med_9012.webp",
      "width": 1280,
      "height": 720
    }
  ]
}
```

**Home Feed Response (`GET /v1/feed?limit=20`):**

```json
{
  "items": [
    {
      "post_id": "724918204123456789",
      "author_id": "202",
      "body": "Shipped cursor-based pagination today.",
      "visibility": "PUBLIC",
      "media_metadata": [],
      "like_count": 14,
      "viewer_has_liked": false,
      "created_at": "2026-10-01T12:00:00.123456Z"
    }
  ],
  "page_info": {
    "next_cursor": "eyJpZCI6NzI0OTE4MjA0MTIzNDU2Nzg5LCJ0cyI6IjIwMjYtMTAtMDFUMTI6MDA6MDAuMTIzNDU2WiJ9",
    "has_next_page": true
  }
}
```

Note that 64-bit integer `post_id` values are serialized as JSON strings so JavaScript clients do not lose precision above $2^{53} - 1$.

### Opaque Base64 Cursor Design vs. Offset Pagination

Encode the last item's sort tuple `(created_at, post_id)` into a URL-safe base64 token (`page_info.next_cursor`, matching Relay Connection conventions[^relay-spec]). Treating the cursor as **opaque** lets the backend evolve the underlying sort key (for example, adding a ranking score or HMAC signature) without breaking mobile clients.

Comparing scan complexity at page $p$ of size $k$ over $N$ total posts:

**Offset pagination (`LIMIT k OFFSET (p - 1)k`):**

$$
T_{\text{offset}}(p, k) = O\!\left((p - 1)k + k\right) = O(pk)
$$

**Keyset (cursor) pagination (`WHERE (created_at, post_id) < (c_ts, c_id) LIMIT k + 1`):**

$$
T_{\text{cursor}}(N, k) = O(\log N + k)
$$

Offset pagination both slows linearly with scroll depth and duplicates/skips posts whenever new items are inserted above the current viewport.[^no-offset] Keyset pagination anchors to a fixed boundary `(created_at, post_id)`, making page transitions invariant to new inserts above the cursor.

### Idempotency, Authorization, and Transaction Boundaries

- **Idempotency ([[Delivery Semantics and Idempotency]]):** Mobile clients retry timed-out `POST /v1/posts` requests. Storing `idempotency_key` with a `UNIQUE (author_id, idempotency_key)` constraint lets retries return the previously created `post_id` instead of publishing duplicate posts. Natural composite primary keys on `follows` and `post_likes` make graph and engagement mutations idempotent with `ON CONFLICT DO NOTHING`.
- **Authorization ([[API Authorization Patterns]]):** Always enforce object-level authorization on the server using the verified session's `viewer_id` — never trust a client-supplied `author_id` or `recipient_id` query parameter. Check ownership on `DELETE /v1/posts/{post_id}`, and re-verify visibility (`PUBLIC` vs. `FOLLOWERS_ONLY`) at **read time** during hydration so unfollowed or newly private posts never leak from a precomputed inbox.
- **Transaction boundaries ([[Transaction Boundaries]]):**
  - Keep `POST /v1/posts` to a single short database transaction that inserts the `posts` row (plus an outbox row for async fan-out). Upload media binaries to object storage *before* calling `POST /v1/posts`, passing only verified media metadata into the transaction.
  - For `POST /v1/posts/{id}/likes`, insert into `post_likes` with `ON CONFLICT DO NOTHING RETURNING 1`, and increment `posts.like_count` inside the same transaction *only* if a row was actually inserted (for normal-volume posts; viral posts switch to async counter batching).

## Class Design & Design Patterns

The service layer separates **HTTP transport / cursor encoding**, **authorization**, **repository access**, and **feed generation strategy** so switching between push, pull, and hybrid fan-out requires zero changes to controllers or database repositories.

```mermaid
classDiagram
    class FeedService {
        -_posts: PostRepository
        -_graph: SocialGraphRepository
        -_strategy: FeedGenerationStrategy
        -_cursor_codec: FeedCursorCodec
        +create_post(viewer_id, body, media, visibility, idem_key) Post
        +delete_post(viewer_id, post_id) None
        +follow(viewer_id, followee_id) None
        +unfollow(viewer_id, followee_id) None
        +get_home_feed(viewer_id, cursor, limit) FeedPage
        +get_profile_feed(viewer_id, author_id, cursor, limit) FeedPage
    }

    class FeedGenerationStrategy {
        <<abstract>>
        +on_post_published(post: Post) None
        +fetch_home_feed(viewer_id, cursor, limit) list~Post~
    }

    class FanOutOnWriteStrategy {
        -_graph: SocialGraphRepository
        -_inbox: FeedInboxRepository
        -_posts: PostRepository
        +on_post_published(post: Post) None
        +fetch_home_feed(viewer_id, cursor, limit) list~Post~
    }

    class FanOutOnReadStrategy {
        -_graph: SocialGraphRepository
        -_posts: PostRepository
        +on_post_published(post: Post) None
        +fetch_home_feed(viewer_id, cursor, limit) list~Post~
    }

    class HybridFeedStrategy {
        -_graph: SocialGraphRepository
        -_inbox: FeedInboxRepository
        -_posts: PostRepository
        -_celebrity_threshold: int
        +on_post_published(post: Post) None
        +fetch_home_feed(viewer_id, cursor, limit) list~Post~
    }

    class FeedCursorCodec {
        +encode(cursor: FeedCursor) str
        +decode(token: str) FeedCursor
    }

    class SocialGraphRepository {
        <<interface>>
        +follow(follower_id, followee_id) bool
        +unfollow(follower_id, followee_id) bool
        +is_following(follower_id, followee_id) bool
        +list_followers(author_id) list~int~
        +list_followees(user_id) list~int~
        +list_celebrity_followees(user_id) list~int~
        +is_celebrity(user_id) bool
    }

    class PostRepository {
        <<interface>>
        +create(post: Post, idempotency_key: str | None) Post
        +soft_delete(post_id: int, author_id: int) bool
        +get_by_ids(post_ids: list~int~) dict~int, Post~
        +list_by_author(author_id, cursor, limit) list~Post~
    }

    class FeedInboxRepository {
        <<interface>>
        +fan_out_insert(recipient_ids, post) None
        +query_inbox(recipient_id, cursor, limit) list~int~
    }

    FeedService o-- FeedGenerationStrategy
    FeedService o-- FeedCursorCodec
    FeedService o-- PostRepository
    FeedService o-- SocialGraphRepository
    FeedGenerationStrategy <|.. FanOutOnWriteStrategy
    FeedGenerationStrategy <|.. FanOutOnReadStrategy
    FeedGenerationStrategy <|.. HybridFeedStrategy
    HybridFeedStrategy o-- SocialGraphRepository
    HybridFeedStrategy o-- FeedInboxRepository
    HybridFeedStrategy o-- PostRepository
```

### Hybrid Fan-Out Decision Flow

```mermaid
flowchart TD
    Publish["Post Published (author_id, post_id)"] --> CheckCeleb{"Author is_celebrity?"}
    CheckCeleb -->|"No (Normal Author)"| Push["Push post_id to active followers in feed_items"]
    CheckCeleb -->|"Yes (Celebrity)"| SkipPush["Skip Push (Author posts table only)"]

    ReadReq["GET /v1/feed (viewer_id, cursor, limit)"] --> ParallelPull["Fetch limit+1 from feed_items AND limit+1 per followed celebrity"]
    ParallelPull --> Merge["K-way Heap Merge by (created_at DESC, post_id DESC)"]
    Merge --> Filter["Deduplicate + Enforce Visibility & Non-Deleted Checks"]
    Filter --> Slice["Take first limit items; compute has_next_page & encode next_cursor"]
```

### Typed Python Service & Strategy Skeleton

```python
from __future__ import annotations

import base64
import heapq
import json
from abc import ABC, abstractmethod
from dataclasses import dataclass, field
from datetime import datetime, timezone
from enum import Enum
from typing import Protocol


class Visibility(str, Enum):
    PUBLIC = "PUBLIC"
    FOLLOWERS_ONLY = "FOLLOWERS_ONLY"


@dataclass(frozen=True, slots=True)
class MediaAttachment:
    media_id: str
    media_type: str
    url: str
    width: int
    height: int


@dataclass(frozen=True, slots=True)
class Post:
    post_id: int
    author_id: int
    body: str
    created_at: datetime
    visibility: Visibility = Visibility.PUBLIC
    media_metadata: tuple[MediaAttachment, ...] = ()
    like_count: int = 0
    is_deleted: bool = False


@dataclass(frozen=True, slots=True)
class FeedCursor:
    created_at: datetime
    post_id: int


@dataclass(frozen=True, slots=True)
class FeedPage:
    items: list[Post]
    next_cursor: str | None
    has_next_page: bool


class FeedCursorCodec:
    """Encodes and decodes opaque URL-safe base64 keyset cursors."""

    def encode(self, cursor: FeedCursor) -> str:
        payload = {
            "ts": cursor.created_at.astimezone(timezone.utc).isoformat(),
            "id": cursor.post_id,
        }
        raw = json.dumps(payload, separators=(",", ":"), sort_keys=True).encode("utf-8")
        return base64.urlsafe_b64encode(raw).decode("ascii")

    def decode(self, token: str) -> FeedCursor:
        try:
            raw = base64.urlsafe_b64decode(token.encode("ascii"))
            data = json.loads(raw.decode("utf-8"))
            ts = datetime.fromisoformat(data["ts"]).astimezone(timezone.utc)
            post_id = int(data["id"])
        except (ValueError, KeyError, TypeError) as exc:
            raise ValueError("Invalid feed cursor") from exc
        return FeedCursor(created_at=ts, post_id=post_id)


class SocialGraphRepository(Protocol):
    def follow(self, follower_id: int, followee_id: int) -> bool: ...
    def unfollow(self, follower_id: int, followee_id: int) -> bool: ...
    def is_following(self, follower_id: int, followee_id: int) -> bool: ...
    def list_followers(self, author_id: int) -> list[int]: ...
    def list_followees(self, user_id: int) -> list[int]: ...
    def list_celebrity_followees(self, user_id: int) -> list[int]: ...
    def is_celebrity(self, user_id: int) -> bool: ...


class PostRepository(Protocol):
    def create(self, post: Post, idempotency_key: str | None = None) -> Post: ...
    def soft_delete(self, post_id: int, author_id: int) -> bool: ...
    def get_by_ids(self, post_ids: list[int]) -> dict[int, Post]: ...
    def list_by_author(
        self, author_id: int, cursor: FeedCursor | None, limit: int
    ) -> list[Post]: ...


class FeedInboxRepository(Protocol):
    def fan_out_insert(self, recipient_ids: list[int], post: Post) -> None: ...
    def query_inbox(
        self, recipient_id: int, cursor: FeedCursor | None, limit: int
    ) -> list[int]: ...


def _merge_sorted_posts(streams: list[list[Post]], limit: int) -> list[Post]:
    """K-way merge of reverse-chronological post lists ordered by (created_at DESC, post_id DESC)."""
    heap: list[tuple[float, int, int, int, Post]] = []
    for stream_idx, stream in enumerate(streams):
        if stream:
            first = stream[0]
            heapq.heappush(
                heap,
                (-first.created_at.timestamp(), -first.post_id, stream_idx, 0, first),
            )

    merged: list[Post] = []
    seen_ids: set[int] = set()
    while heap and len(merged) < limit:
        _, _, stream_idx, item_idx, post = heapq.heappop(heap)
        if post.post_id not in seen_ids and not post.is_deleted:
            seen_ids.add(post.post_id)
            merged.append(post)
        next_idx = item_idx + 1
        if next_idx < len(streams[stream_idx]):
            nxt = streams[stream_idx][next_idx]
            heapq.heappush(
                heap,
                (-nxt.created_at.timestamp(), -nxt.post_id, stream_idx, next_idx, nxt),
            )
    return merged


class FeedGenerationStrategy(ABC):
    @abstractmethod
    def on_post_published(self, post: Post) -> None:
        """Execute write-path feed maintenance when a post is published."""

    @abstractmethod
    def fetch_home_feed(
        self, viewer_id: int, cursor: FeedCursor | None, limit: int
    ) -> list[Post]:
        """Return up to `limit` reverse-chronological candidate posts strictly older than `cursor`."""


class FanOutOnWriteStrategy(FeedGenerationStrategy):
    """Push model: writes post references into every follower's precomputed inbox."""

    def __init__(
        self,
        graph: SocialGraphRepository,
        inbox: FeedInboxRepository,
        posts: PostRepository,
    ) -> None:
        self._graph = graph
        self._inbox = inbox
        self._posts = posts

    def on_post_published(self, post: Post) -> None:
        recipients = list(self._graph.list_followers(post.author_id))
        recipients.append(post.author_id)
        self._inbox.fan_out_insert(recipients, post)

    def fetch_home_feed(
        self, viewer_id: int, cursor: FeedCursor | None, limit: int
    ) -> list[Post]:
        post_ids = self._inbox.query_inbox(viewer_id, cursor, limit)
        hydrated = self._posts.get_by_ids(post_ids)
        return [
            hydrated[pid]
            for pid in post_ids
            if pid in hydrated and not hydrated[pid].is_deleted
        ]


class FanOutOnReadStrategy(FeedGenerationStrategy):
    """Pull model: zero write amplification; merges followee timelines on read."""

    def __init__(
        self,
        graph: SocialGraphRepository,
        posts: PostRepository,
    ) -> None:
        self._graph = graph
        self._posts = posts

    def on_post_published(self, post: Post) -> None:
        return

    def fetch_home_feed(
        self, viewer_id: int, cursor: FeedCursor | None, limit: int
    ) -> list[Post]:
        authors = list(self._graph.list_followees(viewer_id))
        authors.append(viewer_id)
        streams = [
            self._posts.list_by_author(author_id, cursor, limit)
            for author_id in authors
        ]
        return _merge_sorted_posts(streams, limit)


class HybridFeedStrategy(FeedGenerationStrategy):
    """Hybrid model: push for normal accounts, pull-merge for followed celebrities."""

    def __init__(
        self,
        graph: SocialGraphRepository,
        inbox: FeedInboxRepository,
        posts: PostRepository,
    ) -> None:
        self._graph = graph
        self._inbox = inbox
        self._posts = posts

    def on_post_published(self, post: Post) -> None:
        if self._graph.is_celebrity(post.author_id):
            return
        recipients = list(self._graph.list_followers(post.author_id))
        recipients.append(post.author_id)
        self._inbox.fan_out_insert(recipients, post)

    def fetch_home_feed(
        self, viewer_id: int, cursor: FeedCursor | None, limit: int
    ) -> list[Post]:
        inbox_ids = self._inbox.query_inbox(viewer_id, cursor, limit)
        hydrated = self._posts.get_by_ids(inbox_ids)
        inbox_stream = [
            hydrated[pid]
            for pid in inbox_ids
            if pid in hydrated and not hydrated[pid].is_deleted
        ]

        streams: list[list[Post]] = [inbox_stream]
        for celeb_id in self._graph.list_celebrity_followees(viewer_id):
            streams.append(self._posts.list_by_author(celeb_id, cursor, limit))

        return _merge_sorted_posts(streams, limit)


class FeedService:
    """Application service coordinating authz, pagination, and feed strategies."""

    MAX_PAGE_SIZE = 100

    def __init__(
        self,
        posts: PostRepository,
        graph: SocialGraphRepository,
        strategy: FeedGenerationStrategy,
        cursor_codec: FeedCursorCodec | None = None,
    ) -> None:
        self._posts = posts
        self._graph = graph
        self._strategy = strategy
        self._cursor_codec = cursor_codec or FeedCursorCodec()

    def _can_view(self, viewer_id: int, post: Post) -> bool:
        if post.is_deleted:
            return False
        if post.visibility == Visibility.PUBLIC or post.author_id == viewer_id:
            return True
        return self._graph.is_following(viewer_id, post.author_id)

    def create_post(
        self,
        post: Post,
        idempotency_key: str | None = None,
    ) -> Post:
        saved = self._posts.create(post, idempotency_key=idempotency_key)
        self._strategy.on_post_published(saved)
        return saved

    def delete_post(self, viewer_id: int, post_id: int) -> None:
        deleted = self._posts.soft_delete(post_id=post_id, author_id=viewer_id)
        if not deleted:
            raise PermissionError("Post not found or caller is not the author")

    def follow(self, viewer_id: int, followee_id: int) -> None:
        if viewer_id == followee_id:
            raise ValueError("Users cannot follow themselves")
        self._graph.follow(viewer_id, followee_id)

    def unfollow(self, viewer_id: int, followee_id: int) -> None:
        self._graph.unfollow(viewer_id, followee_id)

    def get_home_feed(
        self,
        viewer_id: int,
        cursor_token: str | None = None,
        limit: int = 20,
    ) -> FeedPage:
        page_size = max(1, min(limit, self.MAX_PAGE_SIZE))
        cursor = self._cursor_codec.decode(cursor_token) if cursor_token else None

        # Fetch limit + 1 to detect whether another page exists without COUNT(*).
        candidates = self._strategy.fetch_home_feed(viewer_id, cursor, page_size + 1)
        visible = [p for p in candidates if self._can_view(viewer_id, p)]

        has_next = len(visible) > page_size
        page_items = visible[:page_size]
        next_cursor = (
            self._cursor_codec.encode(
                FeedCursor(
                    created_at=page_items[-1].created_at,
                    post_id=page_items[-1].post_id,
                )
            )
            if has_next and page_items
            else None
        )
        return FeedPage(items=page_items, next_cursor=next_cursor, has_next_page=has_next)
```

> [!note] Handling Filtered Holes During Pagination
> If read-time filtering drops deleted or newly unfollowed posts from the `limit + 1` candidate window, a production `get_home_feed` loops up to a bounded number of backfill fetches (for example, 3 iterations advancing an internal cursor) so the client still receives a full page of `limit` visible items whenever more exist.

## Worked Example & Smoke-Test Verification

### Concrete End-to-End Trace

**Setup:**
- **Alice (`user_id=101`)** follows **Bob (`user_id=202`, normal user, $120$ followers)** and **Diana (`user_id=303`, celebrity, $250{,}000$ followers)**.
- Bob publishes `P_5001` at `12:00:01Z` and `P_5002` at `12:00:05Z` (both fanned out into Alice's `feed_items` inbox).
- Diana publishes `P_5003` at `12:00:08Z` (written only to `posts`; skipped from `feed_items`).

```mermaid
sequenceDiagram
    participant Alice as Alice (user 101)
    participant API as FeedService
    participant Graph as SocialGraphRepo
    participant Posts as PostRepo
    participant Inbox as FeedInboxRepo

    Alice->>API: POST /v1/users/202/follow
    API->>Graph: follow(101, 202) [idempotent]
    Graph-->>API: OK
    API-->>Alice: 204 No Content

    Note over API,Inbox: Bob publishes P_5001 (12:00:01Z) and P_5002 (12:00:05Z)
    API->>Posts: INSERT P_5002
    API->>Inbox: fan_out_insert(followers_of_202, P_5002)

    Note over API,Posts: Celebrity Diana publishes P_5003 (12:00:08Z)
    API->>Posts: INSERT P_5003 (skip inbox fan-out)

    Alice->>API: GET /v1/feed?limit=2
    API->>Inbox: query_inbox(101, cursor=None, limit=3) -> [P_5002, P_5001]
    API->>Graph: list_celebrity_followees(101) -> [303]
    API->>Posts: list_by_author(303, cursor=None, limit=3) -> [P_5003]
    API->>API: Merge -> [P_5003, P_5002, P_5001] -> slice 2 + encode cursor(P_5002)
    API-->>Alice: 200 OK items=[P_5003, P_5002], next_cursor=C1, has_next_page=true

    Note over API,Inbox: Live write: Bob publishes P_5004 (12:00:12Z) above cursor!
    Alice->>API: GET /v1/feed?limit=2&cursor=C1
    API->>Inbox: query_inbox(101, cursor=(12:00:05Z, 5002), limit=3) -> [P_5001]
    API->>Posts: list_by_author(303, cursor=(12:00:05Z, 5002), limit=3) -> []
    API-->>Alice: 200 OK items=[P_5001], next_cursor=null, has_next_page=false
```

**Outcome:**
1. **Page 1 (`limit=2`)** merges `[P_5002, P_5001]` from Alice's inbox with `[P_5003]` from Diana's author index, returning `[P_5003, P_5002]` and `next_cursor = encode(12:00:05Z, 5002)` with `has_next_page = true`.
2. **Concurrent live write:** Before Alice scrolls to Page 2, Bob publishes `P_5004` at `12:00:12Z`.
3. **Page 2 (`cursor=C1`)** seeks strictly older than `(12:00:05Z, 5002)` in both `feed_items` and Diana's `posts`, returning `[P_5001]` with **zero duplicates** (`P_5002` is not repeated) and **zero skips** (`P_5001` is not missed).

### End-to-End `curl` / Bash Smoke-Test Checklist

Use the following illustrative smoke-test script template against a locally running API instance to verify idempotency, cursor stability under live writes, and object-level authorization end to end (requires `curl` and `jq`):

```bash
#!/usr/bin/env bash
set -euo pipefail

BASE_URL="${BASE_URL:-http://localhost:8080}"
ALICE_TOKEN="${ALICE_TOKEN:?set ALICE_TOKEN}"
BOB_TOKEN="${BOB_TOKEN:?set BOB_TOKEN}"

# 1. Idempotent follow (calling twice succeeds without error or duplicate row)
curl -fsS -X POST "$BASE_URL/v1/users/202/follow" \
  -H "Authorization: Bearer $ALICE_TOKEN"
curl -fsS -X POST "$BASE_URL/v1/users/202/follow" \
  -H "Authorization: Bearer $ALICE_TOKEN"

# 2. Idempotent post creation with Idempotency-Key (retry returns same post_id)
IDEM_KEY="smoke-post-001"
POST_1=$(curl -fsS -X POST "$BASE_URL/v1/posts" \
  -H "Authorization: Bearer $BOB_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $IDEM_KEY" \
  -d '{"body":"First post","visibility":"PUBLIC","media_metadata":[]}' | jq -r '.post_id')

POST_1_RETRY=$(curl -fsS -X POST "$BASE_URL/v1/posts" \
  -H "Authorization: Bearer $BOB_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $IDEM_KEY" \
  -d '{"body":"First post","visibility":"PUBLIC","media_metadata":[]}' | jq -r '.post_id')
test "$POST_1" = "$POST_1_RETRY"

# 3. Publish a second post, fetch Page 1 (limit=1), then insert a 3rd post mid-scroll
curl -fsS -X POST "$BASE_URL/v1/posts" \
  -H "Authorization: Bearer $BOB_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: smoke-post-002" \
  -d '{"body":"Second post","visibility":"PUBLIC","media_metadata":[]}' >/dev/null

PAGE_1=$(curl -fsS "$BASE_URL/v1/feed?limit=1" \
  -H "Authorization: Bearer $ALICE_TOKEN")
P1_ID=$(echo "$PAGE_1" | jq -r '.items[0].post_id')
NEXT_CURSOR=$(echo "$PAGE_1" | jq -r '.page_info.next_cursor')
test "$NEXT_CURSOR" != "null"

# Insert a brand-new post before requesting Page 2
curl -fsS -X POST "$BASE_URL/v1/posts" \
  -H "Authorization: Bearer $BOB_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: smoke-post-003" \
  -d '{"body":"Live write during scroll","visibility":"PUBLIC","media_metadata":[]}' >/dev/null

PAGE_2=$(curl -fsS "$BASE_URL/v1/feed?limit=1&cursor=$NEXT_CURSOR" \
  -H "Authorization: Bearer $ALICE_TOKEN")
P2_ID=$(echo "$PAGE_2" | jq -r '.items[0].post_id')
test "$P1_ID" != "$P2_ID"

# 4. Authorization check: Alice must NOT be able to delete Bob's post (expect 403)
STATUS=$(curl -s -o /dev/null -w '%{http_code}' -X DELETE "$BASE_URL/v1/posts/$POST_1" \
  -H "Authorization: Bearer $ALICE_TOKEN")
test "$STATUS" = "403"

echo "Smoke tests passed: idempotency, cursor stability, and authz verified."
```

## Limitations & Common Pitfalls

- **Visibility leaks through stale precomputed inboxes:** If Bob publishes a post as `PUBLIC`, fans it out into Alice's `feed_items`, and later Alice unfollows Bob (or Bob changes visibility to `FOLLOWERS_ONLY`), querying `feed_items` without read-time visibility verification leaks unauthorized posts. Always enforce `_can_view` during hydration (see [[API Authorization Patterns]]).
- **Synchronous bulk deletes on unfollow:** Running `DELETE FROM feed_items WHERE recipient_id = $1 AND author_id = $2` synchronously inside `DELETE /v1/users/{id}/follow` can lock thousands of rows for long-running relationships. Instead, filter unfollowed authors at read time and purge stale inbox rows asynchronously in bounded batches.
- **Hot-row lock contention on `posts.like_count`:** Updating `posts.like_count = like_count + 1` synchronously inside every like request serializes concurrent likes on a viral post onto a single database row lock. For high-engagement traffic, record likes durably in `post_likes` (or an event log) and flush aggregated counter deltas periodically.
- **Clock skew in `(created_at, post_id)` cursors:** Generating `created_at` on unsynchronized application servers can invert chronological order across nodes. Assign `created_at` via the database (`NOW()`) or derive ordering directly from monotonically increasing Snowflake `post_id` values.
- **Unbounded celebrity pull fan-in:** Even with hybrid fan-out, a user following $500$ celebrities triggers $500$ author queries per feed load if uncached. Cache recent celebrity post IDs in an in-process or distributed cache (see [[LLD/Thread-Safe Cache|Thread-Safe Cache]]) and bound per-request pull concurrency.

## Related Notes

- [[System_Design - HLD/Social Media Feed|Social Media Feed (HLD)]] — High-level distributed architecture, capacity math, Redis ZSET timelines, and ranking pipeline.
- [[LeetCode/Heap and Priority Queue/Design Twitter|Design Twitter]] — Core $k$-way min-heap merge behind pull-based timeline assembly.
- [[Database Indexing]] — Composite B-Tree leftmost-prefix rules, sort direction alignment, and index-only scans.
- [[API Authorization Patterns]] — Object-level authorization (BOLA prevention) and read-time visibility enforcement.
- [[Transaction Boundaries]] — Keeping database transactions short and separated from external media/fan-out I/O.
- [[Delivery Semantics and Idempotency]] — Idempotency keys and deduplication patterns for retried mutations.
- [[Database Sharding]] — Horizontal partitioning when single-instance PostgreSQL tables outgrow vertical scaling.
- [[LLD/Thread-Safe Cache|Thread-Safe Cache]] — In-process thread-safe L1 caching for hot celebrity posts and author profiles.

## References & Useful Links

[^no-offset]: [Use The Index, Luke!: We Need Tool Support for Keyset Pagination (No Offset)](https://use-the-index-luke.com/no-offset) — SQL performance and correctness comparison of `OFFSET` versus keyset (seek) pagination under live writes.
[^relay-spec]: [Relay Documentation: GraphQL Cursor Connections Specification](https://relay.dev/graphql/connections.htm) — Standardized opaque cursor pagination contract (`edges`, `pageInfo`, `hasNextPage`).
[^pg-indexes]: [PostgreSQL Documentation: Chapter 11 — Indexes](https://www.postgresql.org/docs/current/indexes.html) — Multicolumn B-Tree index ordering, `DESC` index alignment, partial indexes, and `INCLUDE` covering columns.
