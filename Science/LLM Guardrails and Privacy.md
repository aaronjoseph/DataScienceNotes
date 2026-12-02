---
tags:
  - ai-engineering
  - backend
  - system-design
---

Back to [[Science/ML and LLM Interview Questions|ML & LLM Interview Questions]] · [[Action-Plan Kanban#Science|Science Kanban]].

## Third-Party LLM Data Privacy Risks

Sending raw user inputs directly to an external LLM API introduces two primary risks:

- **Sensitive data & PII exposure**
	- Users paste names, emails, SSNs, API keys, medical notes, or proprietary source code into free-text prompts.
- **Provider logging & model training retention**
	- Depending on API tier and terms, prompts/completions may be logged for abuse monitoring or used to improve future models.
- **Mitigations before sending data out**
	- Strip/mask PII and secrets before the API call (e.g., regex + NER tokenization, replacing `john@acme.com` with `[EMAIL_1]` and restoring locally).
	- Use enterprise API agreements with **zero data retention (ZDR)** and explicit training opt-out, or self-host open-weights models inside your VPC for regulated workloads.

![[Excalidraw/LLM - Guardrails and Privacy Pipeline.excalidraw|700]]

## Guardrails: Input & Output Safety Nets

Guardrails are programmatic checks wrapping an LLM call so unsafe, off-policy, or malformed inputs/outputs are caught before causing harm:

- **Input guardrails (before LLM inference)**
	- PII/secret scrubbing, input length/rate limits, topic boundaries, and prompt-injection classifiers ([OWASP LLM01: Prompt Injection](https://genai.owasp.org/llmrisk/llm01-2025-prompt-injection/)).
- **Output guardrails (after LLM inference)**
	- Schema validation (e.g., strict JSON/Pydantic parsing), toxicity/policy moderation, secret scanning, and grounding/citation checks ([[LLM Hallucination and Grounding]]).
- **Important engineering boundaries**
	- Guardrails **reduce risk**, they do not make a model 100% foolproof — stack fast deterministic checks first to control latency.
	- Never rely on prompt rules or guardrails to enforce authorization; enforce user/tenant permissions in deterministic backend code ([[API Authorization Patterns]]).

## Prompt Injection in Brief

Prompt injection occurs when untrusted user text — or hidden instructions inside retrieved RAG documents / web pages — tricks the model into overriding developer instructions ([OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/), [OWASP Prompt Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html)).

> [!note]- Prompt Injection Deep Dive (click to expand full note)
> ![[Prompt Injection]]

## Related Notes

- [[Prompt Injection]] — Direct vs. indirect prompt injection, RAG poisoning, and layered defenses.
- [[API Authorization Patterns]] — Enforcing tenant and object permissions outside the LLM prompt.
- [[Tool Calling]] — Guarding state-changing tool calls with typed schemas, confirmations, and AuthZ.

## References & Useful Links

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) — Canonical taxonomy of LLM security risks (injection, sensitive info disclosure, excessive agency).
- [OWASP LLM01: Prompt Injection](https://genai.owasp.org/llmrisk/llm01-2025-prompt-injection/) — Attack vectors and impact of direct and indirect prompt injection.
- [OWASP LLM Prompt Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) — Actionable defensive controls for input/output validation and tool privileges.
