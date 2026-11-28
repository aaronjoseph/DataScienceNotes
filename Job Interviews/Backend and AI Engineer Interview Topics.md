---
tags:
  - interview-prep
  - system-design
source: "https://www.reddit.com/r/LeetcodeDesi/comments/1y6soj4/sharing_all_my_interview_experiences_that_i_went/"
---

These study topics come from one candidate's write-up of SDE-2 interviews at **Target, Indeed, Headout, Zluri, Atlassian and Oracle (OCI)** in September–October 2026.[^post] The candidate had about 4 years of experience and applied for backend, distributed-systems and AI-engineer roles. Each question below shows the company that asked it and whether this vault already covers it.

**How to read the status markers:**

- ✅ **Covered:** a substantial note already exists.
- 🟡 **Thin:** a note exists but is short or only touches the topic.
- ❌ **Missing:** no note yet.

> [!info] Interpretation
> Questions are paraphrased from the post. The "study prompts" under each item are my breakdown of what you'd need to answer them; they're not things the interviewer is reported to have asked.

## What the Loops Looked Like

| Company | Rounds |
|---|---|
| Target | DSA + LLD + HLD combo · AI deep dive · Kafka debugging HLD · 2 HM |
| Indeed | String screening · AI feature build · AI debugging · PR review · Past experience · HM |
| Headout | AI coding (feed) · HLD (orders) · Managerial + HLD (order states) |
| Zluri | DSA (heaps) · LLD voting · LLD IRCTC · HLD monitoring · Managerial |
| Atlassian | DSA + rate limiter screen · DSA (BFS) · AI coding · HLD collab doc · Values · Management |
| Oracle OCI | HM screen · Easy DSA · 3 DSA · LLD thread-safe cache · HLD job scheduler · Managerial + rate limiter |

**Patterns worth noticing:**

1. **HLD came up at every company,** sometimes twice in one loop.
2. **LLD was mostly database schema plus class design.** Only Oracle required complete working code without AI.
3. **AI-assisted coding rounds were a new format** at Indeed, Headout and Atlassian. You drive the design and edge cases while the AI writes the code.
4. **Interviewers went deep on internals:** Kafka, B+ Trees, vector DB indexing, time-series DBs, WebSockets.
5. **Repeats:** rate limiter (Atlassian and Oracle), Kafka (Target, Indeed, Headout, Zluri), order-state orchestration (Headout, twice).

## 1. System Design (HLD)

- **Q1: Design a Notification Service** *(Target)* ✅ [[System_Design - HLD/Notification Service|Notification Service]]
	- At-least-once, at-most-once and exactly-once delivery; deduplicating notifications; retries and failed-delivery handling (dead-letter queue, backoff): see [[Delivery Semantics and Idempotency]] ✅.
	- Microservice patterns: **Saga** vs **Two-Phase Commit (2PC)**: see [[Saga Pattern]] ✅, [[Two-Phase Commit]] ✅.
- **Q2: Debug Kafka consumer lag at 500K events/sec (worked at 100K)** *(Target)* ✅ [[System_Design - HLD/Kafka Consumer Lag Debugging|Kafka Consumer Lag Debugging]]
	- Which metrics to ask for: consumer throughput, partition lag, DB CPU/RAM, read/write patterns.
	- The candidate traced the bottleneck to **database indexing** ([[Database Indexing]] ✅), then discussed sharding, partitioning and caching.
	- Study prompts: consumer parallelism is capped by the partition count; batching writes; backpressure. Related: [[Kafka]] ✅.
- **Q3: Design an e-commerce Order Management System** *(Headout)* ✅ [[System_Design - HLD/Order Management System|Order Management System]]
- **Q4: Orchestrate order states for a Zomato-like app, plus live delivery tracking** *(Headout)* ✅ [[System_Design - HLD/Order State Orchestration and Live Tracking|Order State Orchestration and Live Tracking]]
	- An order state machine from placement to delivery, with failure handling at each stage.
	- What happens if a restaurant accepts an order but later can't fulfil it? (compensation and refunds: see [[Saga Pattern]] ✅).
	- Live location: **WebSocket protocol**, **API Gateway for WebSockets** ([[WebSockets]] ✅), [[Kafka]] ✅, SQL database selection.
	- Routing WebSocket connections with **consistent hashing**: see [[System_Design - HLD/Consistent Hashing|Consistent Hashing]] ✅.
- **Q5: Design a metrics logging and monitoring system** *(Zluri)* ✅ [[System_Design - HLD/Metrics Logging and Monitoring System|Metrics Logging and Monitoring System]]
	- Hot vs cold storage; moving old data to object storage; a query engine for very old data.
	- **Time-series database internals** and design choices ([[Time-Series Database]] ✅); [[Kafka]] ✅ as the ingestion buffer.
	- Related: [[Monitoring - MLOPS]] 🟡, [[Time Series]] 🟡 (ML-focused, not storage).
- **Q6: Design a Rate Limiter** *(Atlassian screen; Oracle managerial)* ✅ [[System_Design - HLD/Rate Limiter|Rate Limiter]]
	- Know the algorithms well enough to **choose one from the requirements**: token bucket, leaky bucket, fixed window, sliding-window log, sliding-window counter.
	- Distributed rate limiting (shared counters in Redis, race conditions).
- **Q7: Design a collaborative document editor (Google Docs-style)** *(Atlassian)* ✅ [[System_Design - HLD/Collaborative Document Editor|Collaborative Document Editor]]
	- **WebSockets vs SSE vs polling**, with trade-offs: see [[WebSockets]] ✅.
	- **Operational Transformation (OT)** vs **CRDTs** vs **Differential Synchronization**: see [[OT vs CRDT]] ✅.
	- Handling concurrent edits; real-time consistency.
	- The interviewer expected trade-offs to be weighed before each design decision.
- **Q8: Quick-commerce app under peak-hour traffic surges** *(Oracle)* ✅ [[System_Design - HLD/Quick-Commerce Surge Architecture|Quick-Commerce Surge Architecture]]
	- Related: [[Horizontal & Vertical Scaling]], [[System_Design - HLD/Web Application Scaling|Web Application Scaling]], [[Search Caching]].
- **Q9: Design a Distributed Job Scheduler** *(Oracle)* ✅ [[System_Design - HLD/Distributed Job Scheduler|Distributed Job Scheduler]]
	- Study prompts: leader election or locking, at-least-once execution plus idempotent jobs ([[Delivery Semantics and Idempotency]] ✅), retries, cron vs delayed jobs, partitioning the job queue.
- **Q10: Social media feed** *(Headout; designed, then built with AI)* ✅ [[System_Design - HLD/Social Media Feed|Social Media Feed]]
	- Storing user relationships, fan-out on write vs fan-out on read, **pagination API design** (cursor vs offset).
	- Related: [[LeetCode/Heap and Priority Queue/Design Twitter|Design Twitter]] ✅ (DSA version only).

## 2. Low-Level Design (LLD)

The candidate's advice: most companies only wanted **class design plus database schema**, so practise both together.

- **Q1: Notification Service class design** *(Target)* ✅ [[LLD/Notification Service LLD|Notification Service LLD]]
	- Strategy pattern for channels (email, SMS, push), Observer, Factory, relational schema, and idempotent dispatch.
- **Q2: Voting / polling system** *(Zluri)* ✅ [[LLD/Voting System|Voting System]]
	- Single- vs multi-select questions; a voting time window.
	- **Multi-tenant** architecture; per-question view/vote access control.
	- Archive questions some time after voting ends; archived questions are visible only to their creator.
	- Database schema and selection, plus service and domain classes.
- **Q3: IRCTC train search and booking** *(Zluri)* ✅ [[LLD/Train Search and Booking System|Train Search and Booking System]]
	- **Intermediate stations:** stop-order modelling so A→B is valid while B→A isn't (`route_stops` and segment-level seat availability).
	- **Reserved quotas:** specially abled, senior citizen (60+) and women seats.
	- **Coupons/discounts** integrated cleanly into the booking and pricing schema.
- **Q4: Thread-safe cache with pluggable eviction** *(Oracle; full working code, no AI)* ✅ [[LLD/Thread-Safe Cache|Thread-Safe Cache]]
	- Eviction behind an interface (LRU, LFU, FIFO) using the Strategy pattern, with runnable thread-safe Python code.
	- **Concurrency:** locks vs striped locking / `ConcurrentHashMap`, read-write locks, lock granularity.
	- Related: [[LeetCode/Linked List/LRU Cache|LRU Cache]] ✅ (single-threaded DSA version).
- **Q5: Social feed class and API design** *(Headout)* ✅ [[LLD/Social Media Feed LLD|Social Media Feed LLD]]
	- Cursor-based pagination API, feed repositories, fan-out strategy classes, and relational schema.

## 3. Backend & Distributed Systems Internals

### Messaging

- **Kafka** *(Indeed; also Target, Headout, Zluri)* ✅ [[Kafka]]
	- How Kafka guarantees ordering (per partition only).
	- Delivery guarantees; producer `acks` settings; idempotent producer.
	- Topics, partitions, consumer groups and rebalancing; consumer lag.
	- Related: [[GCP/PubSub|Pub/Sub]] 🟡 (a different system, but it covers similar concepts).
- **RabbitMQ** *(Indeed)* ✅ [[RabbitMQ]]
	- Push vs pull consumption, and which protocol the push mechanism uses (AMQP 0-9-1).
	- Routing: exchange types (direct, topic, fanout, headers).
	- How RabbitMQ differs from Kafka.

### Databases

- **Indexing** *(Indeed, Target)* ✅ [[Database Indexing]]: how indexes speed up reads and slow down writes; composite indexes; when the planner skips an index.
- **B-Trees vs B+ Trees** *(Indeed)* ✅ (covered in [[Database Indexing]])
- **Normalization** *(Indeed)* ❌: normal forms and when to denormalize.
- **Sharding and partitioning** *(Indeed, Target)*: [[Database Sharding]] 🟡
- **Database selection** *(Zluri, Headout)*: [[SQL vs NoSQL]] 🟡, [[7 Database Paradigms]] 🟡, [[CAP Theorem]] 🟡
- **Time-series DB internals** *(Zluri)* ✅ [[Time-Series Database]]

### Transactions, Consistency & Correctness

- **Delivery semantics and idempotency** *(Target, Indeed)* ✅ [[Delivery Semantics and Idempotency]]: idempotency keys, deduplication tables.
- **Saga vs 2PC** *(Target)* ✅ [[Saga Pattern]], [[Two-Phase Commit]]: orchestration vs choreography; compensating transactions.
- **Transaction boundaries**, such as Spring Boot `@Transactional` *(Indeed PR review)* ✅ [[Transaction Boundaries]]
- **Money data types:** `double` vs `long` or decimal for currency *(Indeed PR review)* ✅ [[Money and Currency Representation]]
- **Authorization checks** in API code *(Indeed PR review)* ✅ [[API Authorization Patterns]]
- Related: [[Microservices]] 🟡

### Real-Time Communication

- **WebSockets** (protocol, handshake, scaling, gateway) vs **SSE** vs **long polling** *(Headout, Atlassian)* ✅ [[WebSockets]]
- **Real-time conflict resolution (OT vs CRDT)** *(Atlassian)* ✅ [[OT vs CRDT]]
- Related: [[API]] 🟡, [[REST]] 🟡

### Infrastructure

- **Kubernetes and distributed systems** *(Indeed)*: [[Kubernetes]] 🟡

## 4. AI / LLM Engineering (Data Science)

This was one full round at Target, based on the RAG and guardrails work on the candidate's resume. **This is the best-covered area in the vault.**

- **How does a vector DB work? Its internal architecture?** *(Target)* ✅ [[System_Design - HLD/Vector Database|Vector Database]], [[System_Design - HLD/Vector Search Scaling|Vector Search Scaling]]
- **Indexing mechanisms in vector DBs** (HNSW, IVF, PQ) *(Target)* ✅ [[Approximate Nearest Neighbours]]
- **Retrieval algorithms and how to choose between them** *(Target)* ✅ [[Dense Retrieval]], [[Hybrid Retrieval]], [[Inverted Index]]
- **Optimizing LLM cost and latency** *(Target)* ❌
	- Study prompts: caching (exact and semantic), model routing to smaller models, prompt compression, batching, streaming, quantization. Related: [[Tail Latency]], [[Latency vs Throughput]].
- **Transformer architecture and multi-head attention** *(Target)* ✅ [[Transformers]]
- **Embeddings and other LLM internals** *(Target)* ✅ [[Embeddings]], [[Tokenization]]
- **RAG** *(Target, from resume)* ✅ [[Retrieval-Augmented Generation]]
- **Guardrails** *(Target, from resume)* 🟡 [[Prompt Injection]] covers one part; input/output guardrail design is missing.
- **Evaluating LLM apps** (worth preparing if RAG is on your resume) ✅ [[LLM Evaluation]]

> [!tip] The candidate's view on AI-engineer roles
> AI engineering at most companies is "backend engineering with a touch of LLM." Strong backend fundamentals carry over, but research or model-building roles are a different track.[^post]

## 5. DSA (Coding)

- **Intervals + Knapsack DP in one problem** *(Target)* 🟡
	- Have: [[LeetCode/Intervals/Merge Intervals|Intervals notes]], [[LeetCode/1-D Dynamic Programming/Partition Equal Subset Sum|Partition Equal Subset Sum]] (0/1 knapsack).
	- TODO: weighted interval scheduling (for example, LC 1235 Maximum Profit in Job Scheduling) as practice that combines both. This is my suggestion; the post doesn't name the problem.
- **Count word occurrences in a long paragraph using prefix arrays and substring matching** *(Indeed)* ❌
	- Study: **KMP (prefix function)**, **Z-algorithm**, **Rabin–Karp rolling hash**. Related: [[LeetCode/Tries/Implement Trie Prefix Tree|Trie]] ✅.
- **Hard two-heaps problem** *(Zluri)* ✅ [[LeetCode/Heap and Priority Queue/Find Median From Data Stream|Find Median From Data Stream]]
- **2D grid BFS where plain multi-source BFS fails** *(Atlassian; explain why first)* 🟡
	- Have: [[LeetCode/Graphs/Rotting Oranges|Rotting Oranges]], [[LeetCode/Graphs/Walls And Gates|Walls And Gates]] (standard multi-source BFS).
	- Gap: know when multi-source BFS breaks, for example when the state must track *which* source or extra per-cell state, or when edge weights differ (0-1 BFS or Dijkstra).
- **Easy binary tree problem** *(Oracle)* ✅ [[LeetCode/Trees/Binary Tree Level Order Traversal|Trees notes]]
- **Hard heap + Easy/Medium heap** *(Oracle)* ✅ [[LeetCode/Heap and Priority Queue/Task Scheduler|Heap notes]]
- **String DP based on LCS** *(Oracle)* ✅ [[LeetCode/2-D Dynamic Programming/Longest Common Subsequence|Longest Common Subsequence]]

## 6. AI-Assisted Coding, Debugging & PR Review (New Round Types)

- **Build a feature with AI, then extend it without AI** (45 + 45 min, HackerRank, Java) *(Indeed)*
- **Debug a broken P2P payment flow across frontend and backend repos** *(Indeed)*
	- The candidate traced API calls in the **browser Network tab**, then fixed the backend with AI.
- **PR review: one backend PR (200+ lines) and one frontend PR (~20 lines)** *(Indeed)*
	- Issues the candidate flagged: transaction boundaries, idempotency, `double` for money, authorization logic, code that would be hard to extend.
- **Implement a backend feature in an existing repo with AI, then debug a bug the AI introduced** *(Atlassian)*
- **Design the feed, then implement it with an AI tool, plus Bash smoke tests** *(Headout)*

**How to prepare (the candidate's advice):**[^post]

1. Be strong at **LLD and database design.** You design and enumerate edge cases; the AI writes the code.
2. Make sure the AI follows *your* design and covers every edge case.
3. Most of these rounds were 1.5 hours; Atlassian's was 1 hour.
4. Practise reading unfamiliar codebases quickly and debugging with DevTools. The candidate mentioned a tool called "Gronex" for debugging practice (not verified here).

## 7. Behavioural & Hiring Manager

- **Atlassian Values round:** prepare one concrete story per Atlassian value; the recruiter shares the values document beforehand.
- **Ownership, decision-making, challenging situations** *(Oracle, Atlassian)*
- **Deep dives into past projects** *(every company)*
- **Feedback on the interview experience** *(Indeed HM)*
- Have: [[Job Interviews/Behavioural/Behavioral Questions|Behavioral Questions]] ✅, [[Job Interviews/Communication/STAR Answer Format|STAR Answer Format]] 🟡, [[Job Interviews/Communication/Amazon Leadership Principles|Amazon Leadership Principles]].

**The candidate's prep method:**

1. Upload your resume to ChatGPT and ask it to generate every likely behavioural question.
2. Edit the answers until they sound like you.
3. Keep them in one doc you can revise quickly before each interview.

## Gap Summary: What You're Missing

Topics are ordered by how often they came up and how central they are to backend SDE-2 loops.

| Priority | Topic | Asked at | Status |
|---|---|---|---|
| 🔴 High | Kafka internals | Target, Indeed, Headout, Zluri | ✅ [[Kafka]], [[System_Design - HLD/Kafka Consumer Lag Debugging\|Kafka Consumer Lag Debugging]] |
| 🔴 High | Rate limiter algorithms | Atlassian, Oracle | ✅ [[System_Design - HLD/Rate Limiter\|Rate Limiter]] |
| 🔴 High | Delivery semantics and idempotency | Target, Indeed | ✅ [[Delivery Semantics and Idempotency]] |
| 🔴 High | DB indexing, B-Tree vs B+ Tree | Indeed, Target | ✅ [[Database Indexing]] |
| 🔴 High | LLD practice (classes + schema) | Target, Zluri, Oracle, Headout | ✅ [[LLD/Notification Service LLD\|Notification Service LLD]], [[LLD/Voting System\|Voting System]], [[LLD/Train Search and Booking System\|Train Search and Booking System]], [[LLD/Thread-Safe Cache\|Thread-Safe Cache]], [[LLD/Social Media Feed LLD\|Social Media Feed LLD]] |
| 🔴 High | Notification service (HLD + LLD) | Target | ✅ [[System_Design - HLD/Notification Service\|Notification Service]], [[LLD/Notification Service LLD\|Notification Service LLD]] |
| 🟠 Medium | Saga vs 2PC | Target | ✅ [[Saga Pattern]], [[Two-Phase Commit]] |
| 🟠 Medium | WebSockets vs SSE vs polling | Headout, Atlassian | ✅ [[WebSockets]] |
| 🟠 Medium | OT vs CRDT | Atlassian | ✅ [[OT vs CRDT]], [[System_Design - HLD/Collaborative Document Editor\|Collaborative Document Editor]] |
| 🟠 Medium | Order state machine design | Headout | ✅ [[System_Design - HLD/Order State Orchestration and Live Tracking\|Order State Orchestration and Live Tracking]], [[System_Design - HLD/Order Management System\|Order Management System]] |
| 🟠 Medium | Distributed job scheduler | Oracle | ✅ [[System_Design - HLD/Distributed Job Scheduler\|Distributed Job Scheduler]] |
| 🟠 Medium | Time-series DB, hot/cold storage | Zluri | ✅ [[Time-Series Database]], [[System_Design - HLD/Metrics Logging and Monitoring System\|Metrics Logging and Monitoring System]] |
| 🟠 Medium | Thread-safe cache, concurrency | Oracle | ✅ [[LLD/Thread-Safe Cache\|Thread-Safe Cache]] |
| 🟠 Medium | PR review correctness (transactions, money, authz) | Indeed | ✅ [[Transaction Boundaries]], [[Money and Currency Representation]], [[API Authorization Patterns]] |
| 🟠 Medium | String matching (KMP, Z, rolling hash) | Indeed | ❌ |
| 🟠 Medium | LLM cost and latency optimization | Target | ❌ |
| 🟡 Low | RabbitMQ routing, push vs pull | Indeed | ✅ [[RabbitMQ]] |
| 🟡 Low | Normalization | Indeed | ❌ |
| 🟡 Low | Guardrails design | Target | 🟡 |
| 🟡 Low | Deepen CAP, SQL vs NoSQL, Sharding, Microservices, Kubernetes notes | Several | 🟡 |

**Already strong:** all 10 HLD system design topics (notification service, Kafka lag debugging, order management, order state orchestration & live tracking, metrics monitoring, rate limiter, collaborative editor, quick-commerce surge scaling, distributed job scheduler, and social media feed), all 5 LLD designs (notification service, voting system, train search and booking, thread-safe cache, and social media feed), core backend internals (Kafka, RabbitMQ, DB indexing, time-series DBs, delivery semantics & idempotency, Saga vs 2PC, transaction boundaries, money representation, API authorization, WebSockets, OT vs CRDT), vector databases, ANN indexing, RAG, retrieval, Transformers, embeddings, consistent hashing, heaps, intervals, BFS, LCS and LRU Cache.

## Open Questions

- TODO: Fill the remaining backend, AI, and DSA concept gaps: database normalization, string matching (KMP, Z-algorithm, Rabin–Karp), LLM cost and latency optimization, and input/output guardrails design.
- TODO: Deepen thin foundational notes ([[CAP Theorem]], [[SQL vs NoSQL]], [[Database Sharding]], [[Microservices]], [[Kubernetes]]).
- TODO: Read the candidate's linked context post, which lists their HLD resources and topics. It hasn't been reviewed here.

## References & Useful Links

[^post]: [Sharing all my interview experiences that I went through in the last 2 months (Target, Indeed, Atlassian, Oracle etc.)](https://www.reddit.com/r/LeetcodeDesi/comments/1y6soj4/sharing_all_my_interview_experiences_that_i_went/) — Post by u/triggered-detonator on r/LeetcodeDesi, 27 November 2026, plus the author's replies in the comments. Read on 28 November 2026. Every question and company attribution in this note comes from it.

- [Candidate's background and HLD resources post](https://www.reddit.com/r/LeetcodeDesi/s/ncvuvGVzb5) — Linked from the main post as context and HLD prep material; not yet reviewed.
