---
tags:
  - ai-engineering
  - system-design
  - search-eng
---

Back to [[Science/ML and LLM Interview Questions|ML & LLM Interview Questions]] · [[Action-Plan Kanban#Science|Science Kanban]].

## Why Caching Is High-Leverage for LLMs

- **Cost savings:** Every cache hit avoids paying input + output token fees to the LLM provider.
- **Lower tail latency:** Serving from Redis or an in-memory vector store takes tens of milliseconds instead of 1–5 seconds of model generation.
- **Rate-limit relief:** Reduces requests per minute (RPM) and tokens per minute (TPM) quota pressure during traffic spikes.

![[Excalidraw/LLM - Caching Architecture.excalidraw|700]]

## Four Practical Caching Layers

- **1. Exact Response Cache**
	- Cache key is a deterministic hash of `(normalized_prompt, model_version, temperature, tenant_scope)`.
	- Zero false positives; ideal for recurring FAQs, templates, and deterministic `T = 0` classification calls.
- **2. Semantic Response Cache**
	- Embed the user query and search a vector store for prior queries with high [[Cosine Similarity|cosine similarity]] (e.g., $\ge 0.95$).
	- *Pitfall:* Slightly different numbers, dates, or IDs (*"Order #1234"* vs. *"Order #1235"*) can look semantically similar — never use semantic caching for transactional or ID-scoped queries (see [[Exact IDs vs Semantic Search in RAG]]).
- **3. Provider Prefix Prompt Caching**
	- Caches the model's internal KV-cache for long, static prompt prefixes (long system instructions, tool definitions, or shared reference manuals) — see [Anthropic Prompt Caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) and [OpenAI Prompt Caching](https://platform.openai.com/docs/guides/prompt-caching).
	- Cuts input token cost and Time To First Token without losing dynamic per-user responses at the end of the prompt.
- **4. Embedding & Tool-Output Caching**
	- Cache document chunk embeddings (keyed by text hash + embedding model ID) and deterministic read-only tool/API responses so repeated steps never re-compute.

## Multi-Tenant Cache Security Rule

- **Never share un-scoped cache keys across users or tenants:** Always prefix cache keys with `tenant_id` (and permission/role tier when RAG docs have ACLs) so User B can never receive User A's cached private answer (see [[API Authorization Patterns]]).

> [!note]- General Search Caching Principles (click to expand)
> ![[Search Caching]]

## Related Notes

- [[Search Caching]] — Cache invalidation, TTLs, and staleness tradeoffs in search pipelines.
- [[Cosine Similarity]] — Similarity metric and thresholds behind semantic caching.
- [[Exact IDs vs Semantic Search in RAG]] — Why ID-bearing queries must bypass semantic caches.
- [[Data Engineering/Latency vs Throughput|Latency vs Throughput]] — How cache hit ratios cut p99 latency and increase capacity.

## References & Useful Links

- [Anthropic Prompt Caching Documentation](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) — Prefix KV-cache reuse for long system prompts, tool schemas, and documents.
- [OpenAI Prompt Caching Guide](https://platform.openai.com/docs/guides/prompt-caching) — Automatic prompt-prefix caching mechanics, minimum token thresholds, and latency/cost impact.
