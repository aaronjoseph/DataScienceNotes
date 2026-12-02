---
tags:
  - ds-foundations
  - search-eng
  - mlops
---
Experiment tracking is a way of tracking MLOPs performance.


`Things to keep track of`
- Algorithm/Code versioning
- Dataset Used
- Hyperparameters
- Results

## Reproducible ML Experiments

To reproduce an exact experiment months later, lock and track five components together:

- **Random seeds:** Fix seeds across Python, NumPy, and deep learning / tree frameworks (`random_state`, `torch.manual_seed`), noting any non-deterministic GPU ops.
- **Data & split version:** Version the exact training/validation snapshot or content hash, not just a mutable table name.
- **Code & configuration:** Record the Git commit SHA and exact hyperparameters / prompt templates.
- **Runtime environment:** Pin Python version and package dependencies (`pyproject.toml` / lockfile / container digest).
- **Experiment tracking tooling:** Log metrics, artifacts, and model checkpoints automatically in MLflow or Weights & Biases (`W&B`).

## Search Connections

- [[Search Engineering]] — Learning map and review status.
- [[Latency vs Throughput|Latency and throughput]]
- [[Information Retrieval|Retrieval pipeline]]
