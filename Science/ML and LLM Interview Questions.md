---
tags:
  - ds-foundations
  - ai-engineering
  - mlops
  - search-eng
  - interview-prep
---

Back to [[Action-Plan Kanban#Science|Science Kanban]] · [[Home]].

Master index of 35 ML & LLM engineering interview questions mapped to standalone concept notes (no duplicated Q&A walls of text — click any concept note to study in depth).

## 1. LLM Fundamentals & Retrieval

1. **Q1:** What's the difference between AI, ML, and an LLM — in a way that shows you actually know, not just buzzwords? → [[Science/AI vs ML vs LLM|AI vs. ML vs. LLM]]
2. **Q2:** If an LLM gives a wrong but confident-sounding answer, what is that called, and why does it happen? → [[Science/LLM Hallucination and Grounding|LLM Hallucination & Grounding]]
3. **Q3:** What is a "token" and why does it matter for developers integrating an LLM API? → [[Science/Tokenization#Why Tokens Matter for LLM APIs|Tokenization]]
4. **Q4:** Is a bigger context window always better? → [[Science/LLM Context Windows#Why a Bigger Context Window Is Not Always Better|LLM Context Windows]]
5. **Q7:** Can you fine-tune your way out of a model simply not having the right information? → [[Science/LLM Post-Training (SFT vs RLHF)#Can You Fine-Tune Away Missing Facts? (Fine-Tuning vs. RAG)|LLM Post-Training (SFT vs. RLHF)]] · [[Science/Retrieval-Augmented Generation|Retrieval-Augmented Generation]]
6. **Q27:** What's the difference between cosine similarity and Euclidean distance when comparing embeddings? → [[Science/Cosine Similarity|Cosine Similarity]]
7. **Q28:** What is a "context window overflow" and how do developers handle it in a chat application? → [[Science/LLM Context Windows#Handling Context Window Overflow in Chat Apps|LLM Context Windows]]

## 2. Prompting, Decoding & Post-Training

1. **Q5:** What is a system prompt and a user prompt? → [[Science/Prompting and Decoding#System Prompt vs. User Prompt|Prompting & Decoding]]
2. **Q6:** What does "temperature" control in an LLM API call, and what happens at `temperature = 0`? → [[Science/Prompting and Decoding#Decoding Temperature & Determinism|Prompting & Decoding]]
3. **Q8:** What's the difference between zero-shot, one-shot, and few-shot prompting? → [[Science/Few Shot Learning|Few Shot Learning]] · [[Science/Prompting and Decoding#Zero-Shot, One-Shot, and Few-Shot Prompting|Prompting & Decoding]]
4. **Q26:** Why do developers often add a "confidence" or "I don't know" instruction in their system prompt? → [[Science/LLM Hallucination and Grounding#How Grounding & Abstention Reduce Hallucinations|LLM Hallucination & Grounding]]
5. **Q31:** What's the difference between supervised fine-tuning (SFT) and RLHF in simple terms? → [[Science/LLM Post-Training (SFT vs RLHF)#The Three Stages of LLM Training|LLM Post-Training (SFT vs. RLHF)]]

## 3. LLM Production, Safety & Product Scoping

1. **Q9:** Why might an LLM-powered feature that worked fine in testing suddenly behave inconsistently in production? → [[Science/LLM Production Reliability|LLM Production Reliability]]
2. **Q10:** What is "prompt injection" and why should developers building on top of LLMs care? → [[Science/Prompt Injection|Prompt Injection]] · [[Science/LLM Guardrails and Privacy|LLM Guardrails & Privacy]]
3. **Q29:** Why might caching be especially valuable in an LLM-powered application? → [[Science/LLM Caching|LLM Caching]]
4. **Q30:** What's the risk of sending user data directly into a third-party LLM API without any filtering? → [[Science/LLM Guardrails and Privacy#Third-Party LLM Data Privacy Risks|LLM Guardrails & Privacy]]
5. **Q32:** What do developers mean by "guardrails" in an LLM application? → [[Science/LLM Guardrails and Privacy#Guardrails: Input & Output Safety Nets|LLM Guardrails & Privacy]]
6. **Q33:** Why is evaluating LLM outputs harder than evaluating a traditional ML model? → [[Science/LLM Evaluation|LLM Evaluation]]
7. **Q34:** What's the difference between latency and throughput when scaling an LLM feature? → [[Data Engineering/Latency vs Throughput|Latency vs Throughput]] · [[Science/LLM Production Reliability|LLM Production Reliability]]
8. **Q35:** If a PM says "just add AI", what key engineering questions should you ask back? → [[Science/Scoping AI Products|Scoping AI Products]]

## 4. Classical ML, Features & Regularization

1. **Q11:** How can preprocessing accidentally cause data leakage? → [[Science/Data Leakage|Data Leakage]]
2. **Q12:** How would you handle a feature that is missing for 30% of your users? → [[Science/Imputing Missing Values|Imputing Missing Values]]
3. **Q13:** Why can highly correlated features sometimes be a problem? → [[Science/Collinearity|Collinearity]] · [[Science/PCA|PCA]]
4. **Q14:** When should you create a new feature instead of adding a more complex model? → [[Science/Feature Engineering|Feature Engineering]]
5. **Q15:** What happens when a categorical feature contains a value that wasn't present during training? → [[Science/Encoding|Encoding]]
6. **Q16:** Why does a complex model usually overfit more easily than a simple model? → [[Science/Bias-Variance Tradeoff|Bias-Variance Tradeoff]]
7. **Q17:** How does regularization reduce overfitting? → [[Science/L1 and L2 Regularization|L1 and L2 Regularization]]
8. **Q18:** Why can Random Forest reduce overfitting compared with a single Decision Tree? → [[Science/Random Forest|Random Forest]]
9. **Q19:** Why can increasing model complexity improve training accuracy but reduce test accuracy? → [[Science/Bias-Variance Tradeoff#Diagnosing High Bias vs. High Variance|Bias-Variance Tradeoff]]
10. **Q20:** How would you find out whether your model is suffering from high bias or high variance? → [[Science/Bias-Variance Tradeoff#Diagnosing High Bias vs. High Variance|Bias-Variance Tradeoff]]

## 5. MLOps, Drift & Production Debugging

1. **Q21:** How do you make sure training and production preprocessing are exactly the same? → [[Science/ML Pipelines#Keeping Training & Production Preprocessing in Sync|ML Pipelines]]
2. **Q22:** What happens if your production data has a different distribution from your training data? → [[Science/Data Drift|Data Drift]]
3. **Q23:** How would you handle a model that gives different predictions after deployment? → [[Science/Monitoring - MLOPS|Monitoring - MLOPS]] · [[Science/Model Degradation|Model Degradation]] · [[Science/LLM Production Reliability|LLM Production Reliability]]
4. **Q24:** How do you reproduce the exact same ML experiment later? → [[Science/Experiment Tracking#Reproducible ML Experiments|Experiment Tracking]]
5. **Q25:** How would you debug an ML model whose accuracy suddenly dropped after deployment? → [[Science/Model Degradation|Model Degradation]] · [[Science/Monitoring - MLOPS|Monitoring - MLOPS]] · [[Science/Data Drift|Data Drift]]
