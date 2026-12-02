---
tags:
  - ai-engineering
---

Back to [[Science/ML and LLM Interview Questions|ML & LLM Interview Questions]] · [[Action-Plan Kanban#Science|Science Kanban]].

## System Prompt vs. User Prompt

- **System prompt (Developer-controlled)**
	- Sets the model's persistent role, tone, formatting rules, safety boundaries, and fallback instructions (e.g., *"Answer concisely in JSON; say 'I don't know' if unsure"*).
	- Usually hidden from end users so responses stay consistent and reliable across requests.
- **User prompt (Per-turn untrusted input)**
	- Carries the caller's actual question, task payload, or conversation turn.
	- Treated as **untrusted data** — never rely on prompt text alone for security or access control (see [[LLM Guardrails and Privacy]]).

![[Excalidraw/LLM - Prompting and Temperature.excalidraw|700]]

## Zero-Shot, One-Shot, and Few-Shot Prompting

- **Zero-shot:** Instruction only, no examples — fastest and cheapest when the task is simple.
- **One-shot:** Instruction + 1 input/output pair — anchors an exact format without many extra tokens.
- **Few-shot:** Instruction + 2–5 diverse examples — teaches edge cases, tone, and [[Structured Outputs|structured output]] conventions cleanly.

> [!note]- Few-Shot Prompting Details (click to expand)
> ![[Few Shot Learning]]

## Decoding Temperature & Determinism

At each step, an LLM computes logits over its vocabulary and applies [[Softmax Function|softmax]] scaled by **temperature ($T$)** before sampling the next token:

- **$T = 0$ (Greedy / Near-deterministic)**
	- Picks the highest-probability token at each step.
	- Best for classification, JSON/SQL generation, data extraction, and reproducible tests.
	- *Important caveat:* Even at $T = 0$, hardware floating-point parallelism and dynamic batching across GPUs can still produce slight nondeterminism.
- **$T = 0.5\text{--}0.8$ (Balanced)**
	- Samples across plausible top candidates for more natural phrasing.
	- Best for general Q&A, drafting, and conversational assistants.
- **$T \ge 1.0$ (High creativity / High variance)**
	- Flattens the distribution so lower-probability tail tokens are sampled more often.
	- Best for brainstorming; raises hallucination risk in factual workflows.

## Related Notes

- [[Few Shot Learning]] — Zero/one/few-shot tradeoffs, example selection, and token cost.
- [[LLM Hallucination and Grounding]] — Adding *"I don't know"* instructions and lowering temperature.
- [[Structured Outputs]] — Enforcing valid JSON schemas reliably alongside low temperature.
- [[LLM Production Reliability]] — Why `T > 0` and unpinned model versions cause inconsistent behavior.
