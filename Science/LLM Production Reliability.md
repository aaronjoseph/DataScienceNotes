---
tags:
  - ai-engineering
  - mlops
  - system-design
---

Back to [[Science/ML and LLM Interview Questions|ML & LLM Interview Questions]] · [[Action-Plan Kanban#Science|Science Kanban]].

## Why Tested LLM Features Act Inconsistently in Production

An LLM feature that passes staging tests can still fail or behave erratically after launch for five main reasons:

- **Non-deterministic sampling (`temperature > 0`)**
	- The same prompt can pick different next tokens across runs; even at `T = 0`, GPU floating-point reduction order and batching cause minor drift.
- **Prompt & input drift**
	- Real users submit messy formatting, mixed languages, adversarial prompts, or extra-long inputs missing from your small staging set.
- **Silent model or API updates**
	- Using floating model aliases (like `latest`) lets providers update weights, safety filters, or system formatting under your feet.
- **Retrieval & tool drift**
	- In RAG or agent apps, updated docs, broken chunking, or slow/errored external APIs feed degraded context to an otherwise unchanged prompt.
- **Latency vs. throughput bottlenecks**
	- Under production concurrency, queueing delays and TPM rate limits trigger timeouts or fallback errors even though single-user latency looked fast in dev.

![[Excalidraw/LLM - Production Drift and Debugging.excalidraw|700]]

## Systematic Stabilization & Debugging Playbook

- **1. Pin everything in version control**
	- Pin exact dated model snapshots (never unpinned `latest` tags), prompt templates, parser schemas, temperature (`T = 0` for structured tasks), and seeds.
- **2. Log structured request traces**
	- Record retrieved doc IDs, rendered prompt hash, tool inputs/outputs, model snapshot, token counts, and raw response (redacting PII per [[LLM Guardrails and Privacy]]).
- **3. Replay failures against a golden eval set**
	- Compare failed production traces against your CI eval suite ([[LLM Evaluation]]) to isolate whether the bug is in retrieval, prompting, model weights, or downstream parsing.
- **4. Balance latency and throughput**
	- Track both **latency** (p50/p95/p99 TTFT and total time) and **throughput** (requests/sec and tokens/sec); combine streaming responses, [[LLM Caching|caching]], batching, and fallback models.

> [!note]- Latency vs. Throughput & Monitoring Foundations (click to expand)
> ![[Data Engineering/Latency vs Throughput#Overview]]

## Related Notes

- [[Data Engineering/Latency vs Throughput|Latency vs Throughput]] — Defining p50/p99 latency vs. system throughput capacity.
- [[Monitoring - MLOPS]] — Stage-by-stage monitoring, SLIs, and rollback triggers.
- [[Data Drift]] — Detecting input distribution shifts before model quality silently decays.
- [[Model Degradation]] — Diagnosing gradual vs. sudden drops after deployment.
- [[LLM Evaluation]] — Building golden datasets and automated judges to catch regressions before ship.
