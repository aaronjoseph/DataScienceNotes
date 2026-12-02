---
tags:
  - ai-engineering
  - search-eng
---

Back to [[Science/ML and LLM Interview Questions|ML & LLM Interview Questions]] · [[Action-Plan Kanban#Science|Science Kanban]].

## What Hallucination Is & Why It Happens

- **Definition:** A model produces fluent, confident output that is factually wrong, fabricated, or unsupported by the source context.
- **Root causes in LLM mechanics**
	- **Next-token probability, not truth verification:** LLMs generate whatever token sequence statistically fits the prompt pattern — there is no built-in fact checker.
	- **No awareness of gaps:** Without explicit refusal training or prompt guidance, a model tries to satisfy every question even when it lacks the facts.
	- **Stale or missing parametric knowledge:** Events after the training cutoff or private company records are absent from model weights.
	- **Lost in noisy context:** Even when facts are supplied, long or cluttered prompts can cause the model to miss the right snippet (see [[LLM Context Windows]]).

![[Excalidraw/LLM - Hallucination and Grounding.excalidraw|700]]

## How Grounding & Abstention Reduce Hallucinations

- **Retrieval-Augmented Generation ([[Retrieval-Augmented Generation|RAG]])**
	- Fetch verified, up-to-date documents first and instruct the model to answer *only* from retrieved passages with citations.
- **Deterministic [[Tool Calling|Tool Calls]] & Exact Lookups**
	- Query SQL databases, key-value stores, or APIs for exact IDs, balances, and live state instead of relying on memory or pure vector search (see [[Exact IDs vs Semantic Search in RAG]]).
- **System Prompt Abstention Rules**
	- Explicitly instruct the model: *"If the provided context does not contain the answer, say 'I don't know' — do not guess."*
	- Improves trustworthiness by converting ungrounded guesses into safe abstentions rather than confident errors.
- **Lower Decoding Randomness & Verification**
	- Use low temperature (`T = 0`) for factual extraction (see [[Prompting and Decoding]]).
	- Run post-retrieval citation/grounding checks before showing high-stakes answers (see [[LLM Guardrails and Privacy]] and [[LLM Evaluation]]).

> [!note]- Why Retrieve Before Generating? (click to expand RAG context)
> ![[Retrieval-Augmented Generation#Why Retrieve Before Generating?]]

## Related Notes

- [[Retrieval-Augmented Generation]] — Combining non-parametric retrieval with generative synthesis.
- [[Exact IDs vs Semantic Search in RAG]] — Preventing near-neighbour ID hallucinations (e.g., `#1234` vs `#1235`).
- [[Prompting and Decoding]] — Using `T = 0` and system-prompt rules to stabilize factual outputs.
- [[LLM Evaluation]] — Measuring faithfulness, groundedness, and abstention accuracy.
