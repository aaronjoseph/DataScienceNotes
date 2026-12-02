---
tags:
  - ds-foundations
  - ai-engineering
---

Back to [[Science/ML and LLM Interview Questions|ML & LLM Interview Questions]] · [[Action-Plan Kanban#Science|Science Kanban]].

## The Three Stages of LLM Training

- **1. Pretraining (Base Model)**
	- Self-supervised next-token prediction over massive unlabeled text corpora.
	- Teaches broad language syntax, world patterns, and reasoning primitives — *not* how to act as a helpful assistant.
- **2. Supervised Fine-Tuning (SFT) — *"What to say"***
	- Trains the base model on curated `(prompt, ideal_response)` demonstrations written by humans or verified teachers.
	- Teaches instruction-following, formatting, tone, and domain-specific conventions.
- **3. Preference Alignment (RLHF / DPO) — *"What is better"***
	- **RLHF (Reinforcement Learning from Human Feedback):** Humans rank multiple candidate answers (`A > B`); a reward model learns those preferences and policy optimization (e.g., PPO) fine-tunes the LLM to maximize the reward ([Ouyang et al. (2022) — InstructGPT](https://arxiv.org/abs/2203.02155)).
	- **DPO (Direct Preference Optimization):** Directly optimizes the LLM on `(chosen, rejected)` preference pairs without training a separate reward model or running RL loops ([Rafailov et al. (2023) — DPO](https://arxiv.org/abs/2305.18290)).

![[Excalidraw/LLM - Post-Training SFT vs RLHF.excalidraw|700]]

## Can You Fine-Tune Away Missing Facts? (Fine-Tuning vs. RAG)

- **Short answer: No** — fine-tuning updates model *behavior, style, and task patterns*, not reliable live factual lookup.
- **Why fine-tuning fails as a knowledge base**
	- Facts baked into weights still go stale immediately, cannot be selectively deleted per user/tenant, and can still hallucinate.
	- Every update requires collecting training data, retraining, and re-evaluating.
- **Use [[Retrieval-Augmented Generation|RAG]] when:**
	- You need up-to-date, private, or customer-specific information.
	- You must enforce document-level permissions ([[API Authorization Patterns]]) and return clickable citations.
- **Use Fine-Tuning (SFT / DPO) when:**
	- You want strict output schemas, consistent brand voice, specialized domain jargon, or lower latency by distilling a large model into a smaller one.

## Related Notes

- [[Retrieval-Augmented Generation]] — Injecting fresh and private facts at query time without retraining.
- [[LLM Hallucination and Grounding]] — Why parametric memory alone cannot guarantee accuracy.
- [[Transformers]] — Underlying architecture updated during pretraining and post-training.

## References & Useful Links

- [Ouyang et al. (2022) — Training language models to follow instructions with human feedback (InstructGPT)](https://arxiv.org/abs/2203.02155) — Foundational three-step SFT + reward model + RLHF pipeline.
- [Rafailov et al. (2023) — Direct Preference Optimization (DPO)](https://arxiv.org/abs/2305.18290) — Simplifies preference alignment without a separate reward model.
