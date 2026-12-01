---
tags:
  - ds-foundations
  - search-eng
  - ai-engineering
---

Back to [[Action-Plan Kanban#Science|Action-Plan Kanban]] · [[Home]].

## Problem

In a RAG system with similarity search, how do you ensure that searching for an exact ID like `"Order #1234"` never returns a near-neighbour like `"Order #1235"`, while still supporting semantic search for open-ended questions?

## Why Dense Similarity Search Fails on Exact IDs

- **Embeddings capture meaning, not exact identity**
	- Dense vector models place texts with similar *meaning* close together in vector space.
- **Adjacent IDs look nearly identical to an embedding model**
	- `"Order #1234"` and `"Order #1235"` share the same surrounding words, structure, and subword patterns, producing very high cosine similarity.
- **ANN search always returns the closest neighbours**
	- If `"Order #1234"` is missing from the index (or ranks slightly below `"Order #1235"`), pure vector search still returns `"Order #1235"` — and the LLM confidently answers using the wrong order.

## Architecture: Query Routing + Hybrid Retrieval + Verification

```mermaid
flowchart LR
    Q["User Query"] --> QU["Query Understanding (Regex / NER / Router)"]
    QU -->|"Exact ID detected"| DET["Deterministic Lookup (SQL / KV / Tool Call)"]
    QU -->|"ID + semantic intent"| FILT["Filtered Vector Search (order_id = 1234)"]
    QU -->|"Open-ended query"| HYB["Hybrid Retrieval (BM25 keyword + Dense ANN)"]
    DET --> VER["ID Verification & AuthZ Check"]
    FILT --> VER
    HYB --> RERANK["Reranker (Cross-Encoder)"]
    VER -->|"Found"| GEN["Grounded LLM Generation"]
    VER -->|"Not found"| ABS["Abstain (Order #1234 not found)"]
    RERANK --> GEN
```

## Layered Production Solution

Each layer handles a different part of the problem; in production, they work together as defense-in-depth.

### 1. Query Understanding & Intent Routing ([[Query Understanding]])

- **Goal:** Detect exact identifiers *before* the query ever reaches the vector index.
- **How it works**
	- Run fast pattern matchers (regex such as `Order\s*#?(\d+)`, SKU, UUID, or ticket IDs) or a lightweight NER/classifier on the user's query.
	- Route the query down the right path:
		- **Exact ID lookup** → deterministic database/tool call (bypass vector search).
		- **ID + semantic question** → metadata-filtered vector search (or deterministic lookup + RAG).
		- **Open-ended question** → hybrid retrieval.
- **Why it matters:** Keeps exact-match lookups out of fuzzy similarity search in the first place.

### 2. Deterministic Tool Calling for Structured Records ([[Tool Calling]])

- **Goal:** Fetch transactional records (orders, invoices, user profiles) with 100% precision.
- **How it works**
	- Keep structured records in SQL or a key-value store rather than turning them into unstructured vector chunks.
	- Expose a typed tool such as `get_order_by_id(order_id)` backed by an exact query (`WHERE order_id = :id`).
	- Enforce object-level and tenant-level permission checks on the backend ([[API Authorization Patterns]]).
- **Why it matters:** A SQL `WHERE` clause never confuses `#1234` with `#1235` and guarantees access control.

### 3. Metadata Pre-Filtering in the Vector DB ([[Filtered Vector Search]])

- **Goal:** Search **unstructured text** (support emails, call transcripts, PDFs) that belongs in a vector DB *and* is scoped to a specific ID.
- **How it works**
	- At ingestion time, extract `order_id` and store it as an exact-match metadata field alongside each chunk's embedding.
	- At query time, apply a hard **pre-filter** (`order_id == "1234"`) *before* running ANN similarity search.
- **Why pre-filtering instead of post-filtering?**
	- Pre-filtering restricts candidates strictly to `#1234` chunks, so `#1235` can never leak into top-$k$.
	- Post-filtering (search first, filter later) can return zero results if `#1234` didn't make the initial top-$k$.

### 4. Hybrid Retrieval with Un-Tokenized Keyword Fields ([[Hybrid Retrieval]])

- **Goal:** Act as a safety net when an exact ID appears in an open-ended query or doesn't match a known regex pattern.
- **How it works**
	- Run lexical search ([[BM25]]) and dense vector search ([[Dense Retrieval]]) in parallel.
	- Index identifier fields with an **un-tokenized `keyword` analyzer** so `"ORD-1234"` is matched as one exact token rather than split into `"ord"` and `"1234"`.
	- Fuse both ranked lists (e.g., Reciprocal Rank Fusion / RRF) with an exact-match boost, then rerank top candidates with a [[Cross-Encoder]].
- **Why it matters:** Combines exact lexical precision with semantic recall when routing rules alone aren't enough.

### 5. Post-Retrieval Verification & Abstention ([[Retrieval-Augmented Generation]])

- **Goal:** Stop the LLM from answering about the wrong record when the requested ID is missing.
- **How it works**
	- Before calling the LLM, verify that at least one retrieved record explicitly matches the requested ID (`1234`).
	- If nothing matches, **abstain** cleanly (*"Order #1234 not found"*) rather than passing `#1235` into the prompt.
- **Why it matters:** Turns a missing-record edge case into an honest refusal instead of a confident hallucination.

## Worked Examples

- **Exact ID (`"Where is Order #1234?"`)**
	- Regex/NER extracts `1234` → calls `get_order_by_id("1234")` with user AuthZ.
	- Returns the exact order status or abstains; vector search is skipped completely.
- **Open-ended (`"How do I get a refund for a damaged delivery?"`)**
	- No ID detected → runs [[Hybrid Retrieval]] (dense + BM25) over policy docs.
	- Reranks top chunks with a [[Cross-Encoder]] → generates a cited answer.
- **Mixed (`"Can I still return Order #1234?"`)**
	- Runs deterministic lookup for `1234` (purchase date, item category) **and** semantic RAG over return policy docs.
	- Combines both grounded contexts before generating the final answer.

## Follow-Up Pitfalls

- **Typos in IDs (`#1234` vs. `#1243`)**
	- Never silently substitute a nearby ID in order or financial flows.
	- Abstain and optionally list the user's own recent orders (after AuthZ).
- **Why not just fine-tune the embedding model?**
	- Even fine-tuned dense vectors remain approximate and cannot guarantee zero false positives across millions of arbitrary IDs.
- **Evaluation**
	- Add a dedicated exact-ID and missing-ID slice to offline evals ([[Search Evaluation]], [[LLM Evaluation]]).
	- Track both **exact-match recall** and **abstention accuracy**.

## Related Notes

- [[Retrieval-Augmented Generation]] — End-to-end RAG pipeline and failure modes.
- [[Hybrid Retrieval]] — Combining lexical (BM25) and dense vector retrieval with RRF.
- [[Filtered Vector Search]] — Pre-filtering vs. post-filtering on exact metadata fields.
- [[Query Understanding]] — Entity extraction, intent classification, and query routing.
- [[Tool Calling]] — Routing structured lookups to deterministic tools.
- [[API Authorization Patterns]] — Enforcing object-level and tenant-level access control on ID lookups.
