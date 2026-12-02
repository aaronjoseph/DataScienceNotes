---
tags:
  - ai-engineering
  - search-eng
---

Back to [[Science/ML and LLM Interview Questions|ML & LLM Interview Questions]] · [[Action-Plan Kanban#Science|Science Kanban]].

## Why a Bigger Context Window Is Not Always Better

- **Token budget reality:** Context windows count total **tokens** (input + retrieved docs + chat history + generated output), not characters or words (see [[Tokenization]]).
- **Four tradeoffs of stuffing huge prompts**
	- **Higher cost:** API billing scales linearly with input tokens — filling 100K tokens on every turn quickly blows up unit economics.
	- **Higher latency:** Prefill time (Time To First Token) grows noticeably as input length scales, hurting interactive UX.
	- **Lost in the Middle:** [Liu et al. (2023) — Lost in the Middle](https://arxiv.org/abs/2307.03172) showed that LLM accuracy degrades sharply when key facts sit in the middle of a long prompt rather than at the very start or end.
	- **Context distraction:** Irrelevant documents or stale chat turns dilute attention and increase hallucination risk.

![[Excalidraw/LLM - Context Window Management.excalidraw|700]]

## Handling Context Window Overflow in Chat Apps

Context window overflow occurs when `system_prompt + history + retrieved_docs + new_input + output_reserve` exceeds the model's maximum context limit.

- **1. Sliding-Window Truncation**
	- Drop the oldest messages while always preserving the system prompt and the most recent $K$ turns.
	- *Tradeoff:* Zero extra latency/cost, but forgets facts mentioned early in the session.
- **2. Rolling Conversation Summarization**
	- Periodically summarize older turns into a compact memory block kept near the top of the prompt.
	- *Tradeoff:* Preserves key decisions/entities across long sessions at a modest summarization cost.
- **3. Retrieve Relevant History (RAG)**
	- Index past conversation turns or user notes and retrieve only the top-$K$ relevant snippets per query ([[Hybrid Retrieval]]).
	- *Tradeoff:* Scales to arbitrary history sizes while keeping prompts short and focused.
- **4. Clean Thread Reset**
	- Prompt users (or detect topic switches) to start a fresh session when switching tasks, preventing stale assumptions from leaking forward.

## Practical Rule of Thumb

- Retrieve and pass **only the minimum relevant context** — smaller, higher-signal prompts are cheaper, faster, and usually more accurate than dumping entire documents into a massive context window.

## Related Notes

- [[Tokenization]] — Why limits and billing are measured in subword tokens rather than characters.
- [[Hybrid Retrieval]] — Selecting only high-signal passages instead of cramming raw documents.
- [[LLM Caching]] — Reusing static prompt prefixes via provider prompt caching.

## References & Useful Links

- [Liu et al. (2023) — Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172) — Empirical U-shaped performance curve showing models struggle with information placed in the middle of long contexts.
