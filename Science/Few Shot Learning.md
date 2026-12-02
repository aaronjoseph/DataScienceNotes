---
tags:
  - ai-engineering
---

## Zero-Shot, One-Shot, and Few-Shot Prompting

Prompting strategies differ by how many input/output demonstration examples are included in the prompt:

- **Zero-shot prompting**
	- Give only the task instruction with **no examples** (e.g., `"Classify this review as Positive or Negative: ..."`).
	- Fastest and uses the fewest tokens; works well for straightforward tasks on strong instruction-tuned models.
- **One-shot prompting**
	- Include **1 example** alongside the instruction to lock down an output format or naming convention cleanly.
- **Few-shot prompting**
	- Include **multiple examples** (typically 2–5) demonstrating tricky edge cases, label boundaries, or JSON structure.
	- Improves consistency and style alignment without updating model weights.

## Practical Tradeoffs

- **Token cost & context budget:** Examples count toward input tokens on every call (see [[LLM Context Windows]]).
- **Selection & ordering sensitivity:** Pick representative, balanced examples; imbalanced or ordered labels can bias the model's final prediction.
- **When few-shot is not enough:** If you need hundreds of examples or strict domain style at scale, consider [[LLM Post-Training (SFT vs RLHF)|supervised fine-tuning (SFT)]].

## Related Notes

- [[Prompting and Decoding]] — System vs. user prompts, examples, and sampling temperature.
- [[LLM Post-Training (SFT vs RLHF)]] — Moving from in-context examples to parameter updates.
