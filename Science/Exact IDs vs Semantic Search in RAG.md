---
tags:
  - ai-engineering
  - search-eng
  - ds-foundations
---

Back to [[Science/Action-Plan Science|Action-Plan Science]] · [[Action-Plan]] · [[Home]].

## Problem

In a RAG system with similarity search, how do you ensure that searching for an exact ID like `"Order #1234"` does not return a near-neighbour like `"Order #1235"`, while still using semantic search for open-ended queries?

## Why Dense Similarity Search Fails on Exact IDs

Dense embedding models map text into continuous vectors that capture **semantic** closeness, not exact symbolic identity. `"Order #1234"` and `"Order #1235"` share the same surrounding words, structure, and subword patterns, so their vectors sit right next to each other (very high cosine similarity). If `"Order #1234"` is missing or ranked slightly lower than `"Order #1235"`, pure ANN search returns `"Order #1235"` and the LLM answers using the wrong order.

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

1. **Query Understanding & Intent Routing ([[Query Understanding]]):** Run lightweight entity extraction (regex like `Order\s*#?(\d+)`, SKU/UUID matchers, or a fast NER/router) before hitting the vector index. Route structured lookups to a deterministic store and open-ended queries to hybrid/semantic search.
2. **Deterministic Tool Calling for Structured Records ([[Tool Calling]]):** Keep transactional records (orders, invoices, tickets) in SQL/KV rather than unstructured chunks. Expose a typed tool such as `get_order_by_id(order_id)` with exact `WHERE order_id = :id` and object/tenant permission checks ([[API Authorization Patterns]]).
3. **Metadata Pre-Filtering ([[Filtered Vector Search]]):** When unstructured documents (e.g., support tickets or emails) live in a vector DB, store `order_id` as an exact-match metadata field at ingestion and apply a hard **pre-filter** (`order_id == "1234"`) before ANN search.
4. **Hybrid Retrieval with Un-Tokenized Keyword Fields ([[Hybrid Retrieval]], [[BM25]], [[Dense Retrieval]]):** Pair dense embeddings with a lexical index where identifier fields use an un-tokenized `keyword` analyzer. Fuse lexical and dense rankings (e.g., RRF) with an exact-match boost, then rerank with a [[Cross-Encoder]].
5. **Post-Retrieval Verification & Abstention ([[Retrieval-Augmented Generation]]):** If the query explicitly asks for `#1234` and no retrieved record matches `1234`, abstain (*"Order #1234 not found"*) instead of passing `#1235` to the generator.

## Worked Examples

- **Exact ID (`"Where is Order #1234?"`):** Regex/NER extracts `1234` → calls `get_order_by_id("1234")` with user AuthZ → returns exact status or abstains. Vector search is bypassed.
- **Open-ended (`"How do I get a refund for a damaged delivery?"`):** No ID detected → runs [[Hybrid Retrieval]] (dense + BM25) over policy docs → reranks → generates a cited answer.
- **Mixed (`"Can I still return Order #1234?"`):** Runs deterministic lookup for `1234` (purchase date, item type) **and** semantic RAG over return policy docs, then combines both grounded contexts.

## Follow-Up Pitfalls

- **Typos in IDs (`#1234` vs. `#1243`):** Never silently substitute a nearby ID in financial/order flows; abstain and optionally show the user's own recent orders (after AuthZ).
- **Why not fine-tune embeddings?** Even fine-tuned dense vectors remain approximate and cannot guarantee zero false positives across millions of arbitrary IDs.
- **Evaluation:** Add a dedicated exact-ID and missing-ID slice to offline evals ([[Search Evaluation]], [[LLM Evaluation]]) measuring exact-match recall and abstention accuracy.

## Related Notes

- [[Retrieval-Augmented Generation]] — End-to-end RAG pipeline and failure modes.
- [[Hybrid Retrieval]] — Combining lexical (BM25) and dense vector retrieval with RRF.
- [[Filtered Vector Search]] — Pre-filtering vs. post-filtering on exact metadata fields.
- [[Query Understanding]] — Entity extraction, intent classification, and query routing.
- [[Tool Calling]] — Routing structured lookups to deterministic tools.
- [[API Authorization Patterns]] — Enforcing object-level and tenant-level access control on ID lookups.
