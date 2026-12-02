---
tags:
  - search-eng
  - mlops
---
 It is an infrastructure for automating, monitoring and maintaining model training and deployment in an end-to-end manner.
 
 ML pipeline workflows are usually DAGs.
 
 ```mermaid
 flowchart LR 
 A[Scoping] -->B[Data] --> C[Modeling] --> D[Deployment]
 ```
 
 The [[Machine Learning Life Cycle - MLOPs | MLOPs lifecycle]] can be formulated and encapsulated into an ML Pipeline, overlapping onto all  aspects of pipeline. 
 
 TFX - Tensorflow Extended, can be used for deploying production ML pipelines.

## Keeping Training & Production Preprocessing in Sync

- **Never fit preprocessing on the full dataset or refit in production**
	- Fit every stateful transformer ([[Feature Scaling|scalers]], [[Encoding|encoders]], [[Imputing Missing Values|imputers]], feature selectors) strictly on the **training split** to prevent [[Data Leakage|data leakage]].
- **Serialize the entire pipeline together**
	- Bundle preprocessing + estimator into a single artifact (e.g., `sklearn.pipeline.Pipeline`, Joblib, or ONNX) rather than re-implementing transforms manually in serving code.
- **Run `.transform()` only at inference time**
	- Load the exact saved training statistics (mean, standard deviation, category vocabulary) when transforming live requests so training and serving features stay identical.

## Search Connections

- [[Search Engineering]] — Learning map and review status.
- [[Latency vs Throughput|Latency and throughput]]
- [[Information Retrieval|Retrieval pipeline]]
