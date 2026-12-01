---
tags:
  - system-design
  - data-engineering
  - backend
  - databases
---

## Overview

A **database index** is an auxiliary data structure maintained alongside a table so the database engine can locate rows matching a query without scanning the entire table from start to finish. Without an index, finding one order among 100 million rows forces a **full table scan** — reading every disk page sequentially in $O(N)$ I/O. With a B+ Tree index, the engine traverses a shallow, balanced search tree and reaches the target row in $O(\log_B N)$ page reads — typically 3 to 4 disk reads even for hundreds of millions of rows.

Indexes are not free. Every index speeds up reads that match its structure while adding storage overhead and slowing down writes (`INSERT`, `UPDATE`, `DELETE`) because the database must keep every index synchronized with the base table. Designing effective indexes is therefore an exercise in matching your physical access patterns to your read/write ratio.

## B-Tree vs B+ Tree Internals

Relational databases such as PostgreSQL and MySQL (InnoDB) use **B+ Trees** (a disk-optimized variant of the classic B-Tree) as their default general-purpose index structure.[^pg-btree][^mysql-innodb] Both are self-balancing $m$-way search trees designed around fixed-size **disk pages** (commonly 8 KB in PostgreSQL and 16 KB in InnoDB) so each tree node aligns with a single storage I/O unit and exploits [[Locality of Reference]].

### Key Structural Differences

- **Where row data or pointers live:** In a classic **B-Tree**, keys and their associated payloads (row data or row pointers) appear in *both* internal nodes and leaf nodes. In a **B+ Tree**, internal nodes store *only* routing keys and child page pointers; all actual row pointers (or full rows in a clustered index) reside exclusively in the leaf nodes.
- **Branching factor ($B$) and tree height:** Because B+ Tree internal nodes omit row payloads, many more keys fit into a single page. A larger branching factor $B$ keeps the tree drastically shallower for the same dataset size $N$, minimizing random disk seeks and maximizing the fraction of upper tree levels that remain cached in RAM.
- **Leaf linked list for range scans:** B+ Tree leaf pages are connected by sibling pointers (typically a doubly linked list). To answer a range query such as `WHERE created_at BETWEEN '2026-01-01' AND '2026-01-31'`, the engine walks down the tree *once* to find the starting key and then scans sequentially across leaf pages. In a classic B-Tree, range scans require backtracking up and down internal nodes.

```mermaid
flowchart TD
    Root["Root Page: keys 50 | 120"]
    Int1["Internal Page A: keys 20 | 35"]
    Int2["Internal Page B: keys 80 | 100"]
    Int3["Internal Page C: keys 150 | 200"]

    L1["Leaf 1: 10, 15, 19"]
    L2["Leaf 2: 20, 28, 34"]
    L3["Leaf 3: 35, 42, 49"]
    L4["Leaf 4: 50, 65, 79"]
    L5["Leaf 5: 80, 91, 99"]

    Root --> Int1
    Root --> Int2
    Root --> Int3

    Int1 --> L1
    Int1 --> L2
    Int1 --> L3
    Int2 --> L4
    Int2 --> L5

    L1 <--> L2
    L2 <--> L3
    L3 <--> L4
    L4 <--> L5
```

### Worked Example: Branching Factor and Tree Height

Suppose an InnoDB table holds $N = 100{,}000{,}000$ rows indexed by an 8-byte `BIGINT` key on 16 KB pages, with 6-byte child page pointers and 1 KB of page header/metadata reserved per page. Assume internal pages are on average 70% full (a realistic fill factor after splits).

**Inputs:**
- Usable page capacity: $P = 16{,}384 - 1{,}024 = 15{,}360\text{ bytes}$
- Internal entry size (key + pointer): $E = 8 + 6 = 14\text{ bytes}$
- Fill factor: $f = 0.70$
- Rows per leaf page (assuming 500-byte rows in a clustered index, 70% full): $L$

**Step 1: Effective branching factor ($B$) of an internal page.**

$$
B = \left\lfloor \frac{P \times f}{E} \right\rfloor = \left\lfloor \frac{15{,}360 \times 0.70}{14} \right\rfloor = 768
$$

**Step 2: Number of rows per leaf page ($L$) and total leaf pages ($M$).**

$$
L = \left\lfloor \frac{15{,}360 \times 0.70}{500} \right\rfloor = 21
$$

$$
M = \left\lceil \frac{100{,}000{,}000}{21} \right\rceil = 4{,}761{,}905\text{ leaf pages}
$$

**Step 3: Internal tree levels required above the leaves.**

$$
h_{\text{internal}} = \left\lceil \log_{768}(4{,}761{,}905) \right\rceil = \left\lceil \frac{\ln(4{,}761{,}905)}{\ln(768)} \right\rceil = \lceil 2.31 \rceil = 3
$$

Including the leaf level, the entire 100-million-row table sits in a B+ Tree of height **4** (root, 2 intermediate levels, and the leaf level). Because the root and upper internal levels occupy only a few megabytes, they stay pinned in the buffer pool in RAM — meaning a cold point lookup typically requires only **1 physical disk read** (the leaf page).

## Clustered vs Secondary Indexes

Storage engines differ sharply in how the base table rows relate to the primary index:

- **Clustered index (Index-Organized Table, e.g., MySQL InnoDB):** The table *is* the primary-key B+ Tree. Leaf nodes of the clustered index store the entire row payload directly in primary-key order.[^mysql-innodb] Because rows can be physically ordered in only one way, a table can have **at most one** clustered index.
- **Heap table + non-clustered indexes (e.g., PostgreSQL):** Table rows live in an unordered collection of heap pages. Every index — including the primary key — is a separate B+ Tree whose leaves store a physical **tuple identifier (TID)** `(page_number, slot_offset)` pointing into the heap.[^pg-btree]
- **Secondary (non-clustered) index in InnoDB:** Leaf nodes store `(secondary_key_columns, primary_key)` rather than a physical disk address.[^mysql-innodb] Storing the logical primary key decouples secondary indexes from row movement during clustered-index page splits, at the cost of a **double lookup** (also called a bookmark lookup): first traverse the secondary B+ Tree to obtain the primary key, then traverse the clustered B+ Tree to fetch the remaining columns.

```mermaid
flowchart LR
    Query["SELECT email, status FROM users WHERE email = 'a@b.com'"]
    SecIdx["Secondary B+ Tree on email"]
    PK["Found leaf: email = 'a@b.com', user_id = 4821"]
    ClustIdx["Clustered B+ Tree on user_id"]
    Row["Leaf page: full row for user_id = 4821"]

    Query -->|"1. Traverse secondary index"| SecIdx
    SecIdx --> PK
    PK -->|"2. Second B+ Tree lookup by PK"| ClustIdx
    ClustIdx --> Row
```

### Practical Consequence: Sequential Keys vs Random UUIDs

In a clustered index (InnoDB), inserting monotonically increasing keys (such as auto-increment integers or time-ordered UUIDv7) appends to the rightmost leaf page, keeping pages densely packed and sequential. Inserting random **UUIDv4** primary keys forces every insert to land in a random leaf page across the entire tree, triggering frequent page splits, buffer-pool thrashing, and bloated secondary indexes (because every secondary index embeds the 16-byte primary key in every entry).

## Composite Indexes and the Leftmost-Prefix Rule

A **composite (multicolumn) index** indexes a tuple of columns such as `(tenant_id, status, created_at)` in **lexicographic order**: rows are sorted first by `tenant_id`, ties are broken by `status`, and remaining ties are sorted by `created_at`.[^pg-multi]

This ordering produces the **leftmost-prefix rule**: a B+ Tree on `(a, b, c)` can directly serve queries filtering on:
- `(a)`
- `(a, b)`
- `(a, b, c)`

It generally cannot efficiently serve a query filtering *only* on `(b)` or `(c)` without scanning a large portion of the index (unless the engine uses an index skip scan for very low-cardinality leading columns).

### The Equality-Before-Range Rule

Once a query uses a **range predicate** (`>`, `<`, `BETWEEN`, `LIKE 'foo%'`) on a column, the subsequent columns in the index are no longer globally sorted across the matching slice. Therefore:

- Put **equality columns** (`=`, `IN`) first in the composite key.
- Put the **range or sort column** (`>`, `<`, `ORDER BY`) after the equality columns.

### Worked Example: Matching Queries to `INDEX (tenant_id, status, created_at)`

| Query `WHERE` / `ORDER BY` Clause | Columns Used from Index | Why |
|---|---|---|
| `WHERE tenant_id = 7 AND status = 'OPEN' AND created_at > '2026-05-01'` | `tenant_id`, `status`, `created_at` | Equality on first two columns narrows to one contiguous slice sorted by `created_at`. |
| `WHERE tenant_id = 7 AND created_at > '2026-05-01'` | `tenant_id` only (for tree search) | `status` is skipped, so `created_at` values are scattered across different statuses within `tenant_id = 7`. |
| `WHERE status = 'OPEN' AND created_at > '2026-05-01'` | None (typically full scan) | Missing leftmost column `tenant_id`. |
| `WHERE tenant_id = 7 AND created_at > '2026-05-01' ORDER BY status` | `tenant_id`, `created_at` partially; extra sort needed | Switching the index to `(tenant_id, created_at, status)` would match the range, whereas `(tenant_id, status, created_at)` needs `status = ...` to avoid sorting. |

## Covering Indexes (Index-Only Scans)

A **covering index** contains *every* column referenced by a query (`SELECT`, `WHERE`, `JOIN`, `ORDER BY`). Because all required data already lives in the index leaf page, the database executes an **index-only scan** and skips the expensive second lookup to the table heap or clustered index.[^pg-ios]

- **PostgreSQL `INCLUDE` clause:** `CREATE INDEX idx_orders_cov ON orders (tenant_id, created_at) INCLUDE (total_cents, status);` stores `total_cents` and `status` only in the leaf pages as non-key payload. They do not bloat internal routing nodes or affect sort order, yet still enable index-only scans.[^pg-ios]
- **PostgreSQL Visibility Map caveat:** Because PostgreSQL stores MVCC transaction visibility metadata in the heap rather than in index entries, an index-only scan consults the **Visibility Map (VM)** for each page. If `VACUUM` has not marked a page as "all-visible", PostgreSQL must still fetch the heap page to verify tuple visibility.[^pg-ios]
- **InnoDB implicit covering:** Because every InnoDB secondary index automatically appends the primary key, a query like `SELECT id FROM users WHERE email = 'a@b.com'` is already covered by `INDEX (email)` alone.[^mysql-innodb]

## Write Amplification and Page Splits

Every additional index turns one logical write into multiple physical B+ Tree modifications — a phenomenon called **write amplification**:

1. **Multi-index maintenance:** Inserting one row into a table with 1 primary key and 5 secondary indexes requires locating and updating **6 separate B+ Trees**, generating write-ahead log (WAL) records for each and dirtying up to 6 distinct pages in memory.
2. **Page splits:** When an `INSERT` targets a full leaf page, the engine must allocate a new page, move roughly half the entries to the new page (a **50/50 split**), update sibling pointers, and insert a new routing key into the parent node — which can cascade upward if the parent is also full.
3. **Buffer-pool eviction:** Secondary indexes whose keys arrive in non-sequential order (for example, `email`, `user_id`, or `external_ref`) force random page reads to bring leaf pages into RAM before modifying them, evicting hot pages and degrading both reads and writes.

```mermaid
flowchart LR
    Consumer["High-Throughput Writer (e.g., Kafka Consumer)"]
    Insert["Single Logical INSERT into events table"]
    PK["Clustered PK Tree (sequential append)"]
    S1["Secondary Index 1: user_id (random page I/O)"]
    S2["Secondary Index 2: session_id (random page I/O)"]
    S3["Secondary Index 3: status, updated_at (random + page split)"]
    S4["Secondary Index 4: external_ref (random page I/O)"]
    WAL["Write-Ahead Log + Dirty Page Flushes"]

    Consumer --> Insert
    Insert --> PK
    Insert --> S1
    Insert --> S2
    Insert --> S3
    Insert --> S4
    PK --> WAL
    S1 --> WAL
    S2 --> WAL
    S3 --> WAL
    S4 --> WAL
```

### Why Over-Indexing Kills High-Throughput Consumers

Consider a [[Kafka]] consumer group writing 20,000 events/second into an OLTP database table. If the table carries 6 or 7 ad-hoc secondary indexes added over time for dashboards and back-office queries, each logical insert fans out into 7+ B+ Tree updates, random I/O, lock contention on hot index pages, and heavy WAL flushing. Write throughput collapses below the topic's produce rate, and consumer lag climbs unboundedly — a classic failure mode covered in [[System_Design - HLD/Kafka Consumer Lag Debugging|Kafka Consumer Lag Debugging]]. On write-heavy tables, keep only the indexes strictly required on the hot OLTP path and offload analytical or multi-dimensional queries to read replicas, a columnar warehouse, or a dedicated [[Time-Series Database]].

## Selectivity and When the Query Planner Skips an Index

Having an index on a column does **not** guarantee the query optimizer will use it. Cost-based optimizers estimate the total I/O and CPU cost of an index scan versus a sequential table scan and pick the cheaper plan.

**Selectivity** measures the fraction of table rows matched by a predicate:

$$
\text{Selectivity} = \frac{\text{Rows matching predicate}}{\text{Total rows in table}}
$$

A **highly selective** predicate (low selectivity value, e.g., $0.001$ or $0.1\%$ of rows) benefits enormously from an index. A **low-selectivity** predicate (matching, say, $20\%$–$50\%$ of rows, such as `WHERE is_active = true`) often runs *slower* via a non-covering index than via a sequential scan because jumping from index leaves to scattered heap pages causes random I/O and reads the same heap pages repeatedly.

### Common Reasons an Index Goes Unused

- **Low selectivity / skewed distributions:** Querying `status = 'COMPLETED'` when 95% of historical orders are completed makes a sequential scan cheaper. A **partial index** (`CREATE INDEX ... ON orders (created_at) WHERE status = 'PENDING'`) solves this by indexing only the small, active subset.
- **Non-sargable predicates (functions on indexed columns):** Writing `WHERE LOWER(email) = 'a@b.com'` or `WHERE DATE(created_at) = '2026-05-01'` prevents the planner from traversing the B+ Tree on `email` or `created_at`. Rewrite ranges as `created_at >= '2026-05-01' AND created_at < '2026-05-02'`, or create an expression/functional index on `LOWER(email)`.
- **Implicit type casts:** Comparing a `VARCHAR` indexed column against an integer literal (e.g., `WHERE phone_number = 9876543210`) can force the database to cast every stored string to a number, disabling the index.
- **Leading wildcards:** `LIKE '%smith'` cannot use a standard B+ Tree (which sorts from left to right); substring search requires a trigram index or an [[Inverted Index]].
- **Stale table statistics:** If `ANALYZE` has not run after a bulk load, the planner under- or overestimates row counts and picks a poor plan.

## Limitations & Common Pitfalls

- **Treating indexes as "set and forget":** Unused or redundant indexes (for example, keeping `INDEX (a)` when `INDEX (a, b)` already exists) waste RAM in the buffer pool and tax every write. Audit index usage views (`pg_stat_user_indexes` in PostgreSQL, `sys.schema_unused_indexes` in MySQL) regularly.
- **Ignoring `UPDATE` write amplification on indexed columns:** Updating a column that appears in three indexes requires deleting the old key and inserting the new key in all three trees (and in PostgreSQL disables HOT — Heap-Only Tuple — updates).
- **Confusing index ordering with `SELECT` projection:** Ordering columns inside `SELECT` never affects index usage; only `WHERE`, `JOIN`, `GROUP BY`, and `ORDER BY` predicates interact with index key order (see [[SQL Query Execution Order]]).
- **Scaling past a single node:** Indexes accelerate lookups within a shard, not across petabytes of write throughput. Once working sets exceed memory or single-node write capacity, combine indexing with [[Database Sharding]] or purpose-built engines ([[SQL vs NoSQL]], [[7 Database Paradigms]]).

## Revision Exercise

> [!example] Exercise: Diagnosing a Slow Query and Designing One Composite Index
> You maintain an `orders` table with 50 million rows:
> `orders(order_id BIGINT PK, customer_id BIGINT, status VARCHAR, created_at TIMESTAMP, total_cents BIGINT)`.
> About 94% of rows have `status = 'DELIVERED'` and 6% have `status = 'IN_TRANSIT'`.
>
> Your service runs two hot queries:
> 1. `SELECT order_id, total_cents FROM orders WHERE customer_id = ? AND status = 'IN_TRANSIT' ORDER BY created_at DESC LIMIT 20;`
> 2. A background dashboard runs `SELECT COUNT(*) FROM orders WHERE status = 'DELIVERED';`
>
> **Questions:**
> 1. Why would a single-column index on `status` fail to speed up Query 2 (and possibly be ignored by the planner)?
> 2. Design **one** composite covering index (or partial covering index) that makes Query 1 an index-only scan without sorting. State the exact column order and explain why.

> [!tip]- Solution
> 1. **Why `INDEX (status)` fails for Query 2:** Because 94% of rows have `status = 'DELIVERED'`, the selectivity is $0.94$. Fetching 94% of the table via a non-covering secondary index causes massive random I/O (or scanning almost the entire index), so the query planner will prefer a sequential scan (or an index-only scan on a small index, which still scans 94% of index entries).
> 2. **Optimal index for Query 1:**
>    - Standard covering index: `CREATE INDEX idx_orders_cust_status_created ON orders (customer_id, status, created_at DESC) INCLUDE (total_cents, order_id);` (in InnoDB, `order_id` is implicitly included as the PK, so `(customer_id, status, created_at, total_cents)` suffices).
>    - Even leaner **partial covering index** (in PostgreSQL): `CREATE INDEX idx_orders_in_transit ON orders (customer_id, created_at DESC) INCLUDE (total_cents, order_id) WHERE status = 'IN_TRANSIT';`
>    - **Why this order works:** `customer_id` (and `status` in the non-partial version) are equality predicates, narrowing to a single customer's active orders; `created_at DESC` provides the exact sort order so `LIMIT 20` stops after reading 20 leaf entries; `INCLUDE (total_cents, order_id)` makes the query an index-only scan with zero heap lookups. Using the partial index shrinks index size by ~94%, dramatically reducing write amplification and keeping the entire index hot in RAM.

## Related Notes

- [[System_Design - HLD/Kafka Consumer Lag Debugging|Kafka Consumer Lag Debugging]] — How excessive secondary indexes on a sink database create write amplification and runaway consumer lag.
- [[Database Sharding]] — Horizontal partitioning when a single node's B+ Tree working set or write IOPS is saturated.
- [[Inverted Index]] — Alternative index structure for full-text search and high-dimensional tag lookups where B+ Trees cannot match substrings or arbitrary combinations.
- [[Time-Series Database]] — Why high-ingest append-only metrics workloads move away from general-purpose B+ Trees toward LSM/TSM engines.
- [[SQL vs NoSQL]] — Broader tradeoffs across relational and non-relational storage models.
- [[7 Database Paradigms]] — Survey of storage engines and data models beyond relational B+ Trees.
- [[Locality of Reference]] — Why page-aligned B+ Tree nodes and linked leaf scans exploit disk and cache hierarchy.

## References & Useful Links

[^pg-btree]: [PostgreSQL Documentation: B-Tree Indexes](https://www.postgresql.org/docs/current/btree.html) — Internals of PostgreSQL's B-Tree implementation, page layout, and heap tuple references.
[^pg-multi]: [PostgreSQL Documentation: Multicolumn Indexes](https://www.postgresql.org/docs/current/indexes-multicolumn.html) — Rules for composite B-Tree indexes, leftmost-prefix matching, and column ordering tradeoffs.
[^pg-ios]: [PostgreSQL Documentation: Index-Only Scans and Covering Indexes](https://www.postgresql.org/docs/current/indexes-index-only-scans.html) — Requirements for index-only scans, the `INCLUDE` clause, and Visibility Map interaction with MVCC.
[^mysql-innodb]: [MySQL 8.4 Reference Manual: Clustered and Secondary Indexes](https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html) — How InnoDB stores table rows inside the clustered primary-key B+ Tree and appends primary keys to secondary indexes.
