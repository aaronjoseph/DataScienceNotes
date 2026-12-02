---
tags:
  - ai-engineering
  - system-design
---

Back to [[Science/ML and LLM Interview Questions|ML & LLM Interview Questions]] · [[Action-Plan Kanban#Science|Science Kanban]].

## Questions to Ask Before Writing Any LLM Code

When a stakeholder says *"just add AI"*, run through five engineering scoping checks before picking a model or architecture:

- **1. What exact problem and user value are we solving?**
	- Define the user workflow, baseline pain point, and measurable product metric (e.g., ticket deflection rate, time saved, conversion lift) — not *"use an LLM."*
- **2. Do we actually need an LLM?**
	- Test whether deterministic code (SQL, regex, state machines) or lighter classical ML ([[XGBoost]], [[Logistic Regression]], [[BM25]]) solves 90% of the problem faster, cheaper, and with 100% repeatability ([[AI vs ML vs LLM]]).
- **3. What happens when the model is wrong, slow, or unavailable?**
	- LLMs are probabilistic and fail gracefully only if designed to: decide whether mistakes are low-cost (user edits a draft) or high-stakes (billing, medical, AuthZ checks), and design abstention, retries, or human-in-the-loop fallbacks.
- **4. How will we evaluate quality before and after launch?**
	- Agree on a golden test set, objective metrics (faithfulness, schema pass rate, latency), and clear launch thresholds *before* building (see [[LLM Evaluation]]).
- **5. Do unit economics, latency SLAs, and data governance pencil out?**
	- Estimate `(avg input tokens + output tokens) × price × daily volume`, check p95 latency requirements, and verify PII/compliance boundaries early (see [[LLM Caching]] and [[LLM Guardrails and Privacy]]).

![[Excalidraw/AI Product Scoping - Decision Flow.excalidraw|700]]

## Quick Decision Summary

- **Skip the LLM** when rules are explicit, outputs must be 100% deterministic, latency budgets are under 50 ms, or simpler ML matches the target KPI.
- **Use an LLM** when inputs are messy unstructured language, synthesis/reasoning adds clear user value, and fallback UX + cost + privacy checks hold at scale.

## Related Notes

- [[AI vs ML vs LLM]] — Matching the simplest layer of intelligence to the task.
- [[LLM Evaluation]] — Defining pass criteria before shipping an LLM feature.
- [[LLM Caching]] — Protecting unit economics and latency once an LLM is justified.
- [[LLM Guardrails and Privacy]] — Addressing PII and safety requirements up front.
