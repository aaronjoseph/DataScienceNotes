---
note_type: concept
search_stage: evaluation
tags:
  - ai-engineering
  - search-eng
---

Using an LLM as a judge scales evaluation of free-form outputs where exact-match or n-gram metrics fail, but it behaves as a biased, noisy measurement instrument rather than ground truth. Always pair deterministic checks first with calibrated, bias-mitigated judge rubrics.

> [!tip] Printable Study Booklet & Worksheet (PDF)
> For end-to-end interview prep covering Production RAG, MCP, Agents, and LLM-as-a-Judge calibration with step-by-step worksheets and a worked answer key, open [[Attachements/AI Engineering - RAG, MCP, Agents and LLM-as-a-Judge Booklet.pdf|AI Engineering — RAG, MCP, Agents & LLM-as-a-Judge Study Booklet (PDF)]].

![[Excalidraw/LLM-as-a-Judge - Pipeline and Biases.excalidraw|700]]

## Core Evaluation Paradigms

- **Pointwise rubric scoring (single candidate)**
	- Grades one `(query, context, response)` tuple against explicit rubric anchors (for example, `1–5` or binary pass/fail).
	- Emit an `evidence_analysis` or chain-of-thought critique field *before* the verdict token so the judge catches errors prior to committing a label.
	- Best suited for CI/CD regression gates and strict policy or safety checks; watch out for score drift when rubric phrasing changes.
- **Pairwise comparison (position-swapped Arena)**
	- Ranks candidate responses `A` vs. `B` side-by-side, as studied in [Zheng et al. (2023) — Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685), where GPT-4 judges matched human preferences over 80% of the time.
	- Always run both `(A, B)` and `(B, A)` prompt orders and count only order-consistent wins; classify flipped verdicts as ties.
	- Doubles judge inference cost and does not tell you whether both candidates fail an absolute quality bar.
- **Probability-weighted scoring (G-Eval)**
	- Proposed in [Liu et al. (2023) — G-Eval](https://arxiv.org/abs/2303.16634), weights integer rubric tokens `{1, ..., K}` by their normalized softmax token probabilities instead of taking greedy argmax:

$$
\text{Score}_{\text{G-Eval}} = \sum_{s=1}^{K} p(s) \cdot s
$$

	- Reveals continuous regressions (such as `4.65` dropping to `4.20`) that discrete `1–5` integer scores hide.
- **Reference-free claim decomposition (RAGAS)**
	- Introduced in [Es et al. (2023) — RAGAS](https://arxiv.org/abs/2309.15217) to decompose answers into atomic factual statements and judge each claim individually against retrieved chunks, preventing a single fluent hallucination from slipping past a coarse holistic score.

## The 5 Systematic Biases & Mitigations

| Bias | Failure Mode | Required Engineering Mitigation |
|---|---|---|
| **Position Bias** | Favors slot 1 (primacy) or slot 2 (recency) in pairwise prompts | Evaluate both `(A, B)` and `(B, A)`; mark flips as inconsistent/tie |
| **Verbosity Bias** | Rewards longer, padded prose over concise factual answers | Cap response budget; score atomic claim precision separately |
| **Self-Enhancement Bias** | Judge scores outputs from its own model family higher | Use a cross-family judge or a diverse multi-model panel |
| **Format & Sycophancy Bias** | Over-rewards polished Markdown lists or confident polite tone | Normalize/strip decorative formatting; enforce NLI evidence checks |
| **Reasoning & Math Blindness** | Approves plausible steps containing arithmetic or logic bugs | Execute deterministic Python, SQL, or unit assertions *before* judging |

## Human Calibration & Statistical Debiasing

Raw judge accuracy misleads when class distributions are skewed, and raw judge pass rates differ from true system quality whenever false positives and false negatives do not cancel evenly.

- **Stratified golden set:** label 150–300 traces with human experts (including tricky boundary cases, abstentions, and prompt injections) and track labeller agreement per [[Annotation Agreement]].
- **Measure inter-rater agreement (Cohen's $\kappa$):** compute chance-corrected agreement between judge and human verdicts on the golden set:

$$
\kappa = \frac{p_o - p_e}{1 - p_e}
$$

- **Debias raw pass rates (Rogan–Gladen estimator):** record judge Sensitivity ($\text{TPR}$) and Specificity ($\text{TNR}$) on the golden audit. Provided $\text{TPR} + \text{TNR} > 1$, estimate true pass prevalence $\hat{\theta}$ from an observed production pass rate $p_{\text{obs}}$:

$$
\hat{\theta} = \frac{p_{\text{obs}} + \text{TNR} - 1}{\text{TPR} + \text{TNR} - 1}
$$

### Worked Example

Inputs from one golden audit ($N = 100$) and production batch ($1{,}000$ traces):

- Confusion counts (Human vs. Judge): Both Pass $= 72$, Human Pass / Judge Fail $= 8$, Human Fail / Judge Pass $= 4$, Both Fail $= 16$.
- Judge metrics from that confusion matrix: $\text{TPR} = 72 / 80 = 0.90$ and $\text{TNR} = 16 / 20 = 0.80$.
- Observed raw judge pass rate on live logs: $p_{\text{obs}} = 0.78$.

**Step 1 — Observed agreement and chance agreement ($N = 100$)**

$$
p_o = \frac{72 + 16}{100} = 0.880
$$

$$
p_e = (0.80 \times 0.76) + (0.20 \times 0.24) = 0.6080 + 0.0480 = 0.6560
$$

$$
\kappa = \frac{0.880 - 0.6560}{1 - 0.6560} = \frac{0.2240}{0.3440} \approx 0.651
$$

**Step 2 — Rogan–Gladen debiased prevalence ($\text{TPR} = 0.90, \text{TNR} = 0.80, p_{\text{obs}} = 0.78$)**

$$
\hat{\theta} = \frac{0.78 + 0.80 - 1}{0.90 + 0.80 - 1} = \frac{0.58}{0.70} \approx 0.829
$$

**Interpretation.** Even though raw accuracy is `88.0%`, $\kappa \approx 0.651$ is still below a strict `0.70` gate because chance agreement is high ($0.656$), signalling that rubric anchors can be tightened further. Using those exact sensitivity and specificity values, the debiased true production pass rate is $\approx 82.9\%$ rather than the raw $78.0\%$ reported by the judge.

## Grounding Metrics (Embedded Reference)

In RAG pipelines, LLM-as-a-Judge verdicts usually quantify claim-level faithfulness and citation accuracy across the units defined in [[LLM Evaluation]]:

> [!note]- Core RAG Faithfulness, Citation & Abstention Definitions (click to expand)
> ![[LLM Evaluation#Metric Definitions]]

## Production & CI Operational Rules

- **Run deterministic gates first:** execute JSON schema checks ([[Structured Outputs]]), citation ID existence checks, regex policy filters, and unit tests in $< 10\text{ ms}$ at zero LLM cost before invoking a judge.
- **Decompose holistic prompts into binary sub-checks:** prefer focused yes/no criteria (such as unretrieved claim detection and refusal accuracy) over one noisy `1–10` overall quality prompt.
- **Pin everything and re-audit:** version-control the exact judge model snapshot ID, `temperature = 0.0`, rubric prompt, and few-shot anchors, and audit a fresh human sample weekly to catch drift.

## Related Notes

- [[LLM Evaluation]] — Broader 7-layer eval framework, 5 test-set slices, and offline-to-online separation.
- [[Annotation Agreement]] — Computing Cohen's $\kappa$ and inter-annotator reliability for golden labels.
- [[Retrieval-Augmented Generation]] — Retrieval, chunking, and context grounding evaluated by RAG judges.
- [[Multi-Agent Systems]] — Why evaluator-optimizer loops need deterministic termination criteria alongside model judges.
- [[Structured Outputs]] — Enforcing parseable CoT-before-verdict judge schemas via constrained decoding.

## References & Useful Links

- [Zheng et al. (2023) — Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685) — Documents position, verbosity, self-enhancement, and reasoning biases plus GPT-4 human agreement.
- [Liu et al. (2023) — G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment](https://arxiv.org/abs/2303.16634) — Probability-weighted rubric scoring and chain-of-thought judge prompts.
- [Es et al. (2023) — RAGAS: Automated Evaluation of Retrieval Augmented Generation](https://arxiv.org/abs/2309.15217) — Reference-free claim decomposition for faithfulness and context relevance.
