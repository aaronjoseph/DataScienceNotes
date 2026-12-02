---
tags:
  - ds-foundations
  - ai-engineering
---

Back to [[Science/ML and LLM Interview Questions|ML & LLM Interview Questions]] · [[Action-Plan Kanban#Science|Science Kanban]].

## Core Distinction

- **AI (Artificial Intelligence)**
	- Broad goal: making computers perform tasks that normally require human intelligence.
	- Includes non-learning techniques such as rule engines, search algorithms (e.g., A*), and constraint solvers, as well as learning systems.
- **ML (Machine Learning)**
	- Subset of AI where models learn patterns from data instead of following explicitly coded `if/else` rules.
	- Includes classical tabular algorithms ([[Linear Regression]], [[Random Forest]], [[XGBoost]]) and neural networks.
- **Deep Learning (DL)**
	- Subset of ML using multi-layer neural networks trained with [[Backpropagation]] to learn representations directly from raw text, images, or audio.
- **LLM (Large Language Model)**
	- Specialized subset of Deep Learning based on [[Transformers]] (typically [[Decoder-Only Model (Transformers)|decoder-only architectures]]).
	- Trained on massive text corpora to predict the next token, enabling fluent language understanding, generation, summarization, and reasoning.

![[Excalidraw/AI vs ML vs LLM - Hierarchy.excalidraw|700]]

## Concrete Examples Side by Side

- **Non-ML AI:** Chess engine using minimax + alpha-beta pruning, or rule-based tax/fraud routing.
- **Classical ML:** Predicting churn or house prices from structured tabular columns using [[XGBoost]] or [[Logistic Regression]].
- **Deep Learning (Non-LLM):** Image classification with [[Convolutional Networks|CNNs]] or forecasting with [[LSTM|LSTMs]].
- **LLM:** Summarizing support tickets, drafting SQL from natural language, or powering [[Retrieval-Augmented Generation|RAG]].

## When You Do Not Need an LLM

- **Deterministic rules suffice:** Validation, exact ID lookups, or simple tax/pricing math are faster and 100% reliable in plain code.
- **Tabular prediction at low latency:** A gradient-boosted tree runs in milliseconds, costs pennies, and usually beats an LLM on structured tables.
- **Strict SLA or privacy constraints:** Only add an LLM when unstructured language understanding or synthesis delivers real value — see [[Scoping AI Products]].

## Related Notes

- [[Deep Learning]] — Neural network foundations sitting between classical ML and LLMs.
- [[Transformers]] — Attention-based architecture powering modern LLMs.
- [[Supervised Learning]] — Learning input-output mappings from labeled data.
- [[Scoping AI Products]] — Deciding when rules or classical ML beat an LLM.
