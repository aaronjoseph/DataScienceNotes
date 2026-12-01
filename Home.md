---
note_type: learning_map
tags:
  - moc
---

Central directory and Map of Content for this knowledge vault. The vault root holds only dashboards, maps, and agent instructions; every topic note lives in its domain folder below.

## Dashboards & Maps

- [[Action-Plan Kanban]] — Active coding, HLD, LLD, and Science study board.
- [[Reading List]] — Saved external links, interview write-ups, articles, and papers with concise summaries.
- [[Action Plan.base]] — Obsidian Base table views for search notes by stage, track, and classification.
- [[Search Engineering]] — Structured learning map for query understanding, indexing, retrieval, ranking, evaluation, and serving.

## Architecture & Engineering

### High-Level System Design (`System_Design - HLD/`)

Standalone, company-agnostic end-to-end architecture designs (tracked on [[Action-Plan Kanban#HLD|Action-Plan Kanban]]):

- **Messaging, Orders & Real-Time:** [[System_Design - HLD/Notification Service|Notification Service]], [[System_Design - HLD/Kafka Consumer Lag Debugging|Kafka Consumer Lag Debugging]], [[System_Design - HLD/Order Management System|Order Management System]], [[System_Design - HLD/Order State Orchestration and Live Tracking|Order State Orchestration and Live Tracking]], [[System_Design - HLD/Collaborative Document Editor|Collaborative Document Editor]]
- **Scale, Scheduling & Feeds:** [[System_Design - HLD/Rate Limiter|Rate Limiter]], [[System_Design - HLD/Distributed Job Scheduler|Distributed Job Scheduler]], [[System_Design - HLD/Metrics Logging and Monitoring System|Metrics Logging and Monitoring System]], [[System_Design - HLD/Quick-Commerce Surge Architecture|Quick-Commerce Surge Architecture]], [[System_Design - HLD/Social Media Feed|Social Media Feed]]
- **Core Infrastructure & Search Systems:** [[System_Design - HLD/Consistent Hashing|Consistent Hashing]], [[System_Design - HLD/Key-Value Store|Key-Value Store]], [[System_Design - HLD/Distributed Unique ID Generator|Distributed Unique ID Generator]], [[System_Design - HLD/Web Application Scaling|Web Application Scaling]], [[System_Design - HLD/File Storage System|File Storage System]], [[System_Design - HLD/Accommodation Booking System|Accommodation Booking System]], [[System_Design - HLD/Vector Database|Vector Database]], [[System_Design - HLD/Vector Search Scaling|Vector Search Scaling]], [[System_Design - HLD/Agoda Search Service|Agoda Search Service]], [[System_Design - HLD/Design a Personalized Search Recommendation System for Rapido|Personalized Search & Recommendation]], [[System_Design - HLD/Recommendation_System_System_Design|Recommendation System Architecture]], [[System_Design - HLD/Shein_Recommendation_System|E-Commerce Recommendation System]]

### Low-Level Design (`LLD/`)

Class design, relational database schemas, concurrency, and runnable implementations (tracked on [[Action-Plan Kanban#LLD|Action-Plan Kanban]]):

- [[LLD/Unix Find Command|Unix Find Command]] — In-memory file search with Strategy & Specification boolean predicates.
- [[LLD/Parking Lot|Parking Lot]] — Multi-floor grid, vehicle types, pluggable spot-assignment Strategy, and park/unpark flows.
- [[LLD/Thread-Safe Cache|Thread-Safe Cache]] — Pluggable eviction policies (LRU/LFU/FIFO), concurrency control, and tested Python code.
- [[LLD/Notification Service|Notification Service]] — Pluggable channel Strategy, Factory/Observer patterns, and delivery schema.
- [[LLD/Meeting Room Scheduler|Meeting Room Scheduler]] — Inclusive interval overlap, free-room search, and atomic recurrent bookings.
- [[LLD/Vending Machine|Vending Machine]] — State pattern lifecycle, exact payment without change, cancel/refund, and restock.
- [[LLD/Ecommerce Cart Stock and Orders|E-Commerce Cart, Stock & Orders]] — Stock-bounded carts, atomic checkout, and cancellation restock.
- [[LLD/Music Streaming and Search|Music Streaming & Search]] — Multi-index song catalogue and per-user playback session state machine.
- [[LLD/Logging Framework|Logging Framework]] — Multi-module sequence validation, FILE/TOOL sinks, ACK/REJECTED, and log queries.
- [[LLD/Pizza Pricing System|Pizza Pricing System]] — Decorator pattern for base/toppings/tax, serving tiers, and size-based rules.
- [[LLD/Voting System|Voting System]] — Multi-tenant polling, access control, time windows, and archival schema.
- [[LLD/Train Search and Booking System|Train Search and Booking System]] — Stop-order modelling, segment seat allocation, quotas, and coupons.
- [[LLD/Social Media Feed|Social Media Feed]] — Cursor pagination API, fan-out strategies, and relational schema.

### Data Engineering & Distributed Systems (`Data Engineering/`)

Reusable backend, database, messaging, infrastructure, and systems-programming fundamentals:

- **Distributed Transactions & Reliability:** [[Saga Pattern]], [[Two-Phase Commit]], [[Delivery Semantics and Idempotency]], [[Transaction Boundaries]], [[Money and Currency Representation]], [[API Authorization Patterns]]
- **Messaging & Real-Time Protocols:** [[Kafka]], [[RabbitMQ]], [[WebSockets]], [[OT vs CRDT]]
- **Databases & Storage Engines:** [[Database Indexing]], [[Time-Series Database]], [[Database Sharding]], [[CAP Theorem]], [[SQL vs NoSQL]], [[7 Database Paradigms]], [[SQL Query Execution Order]]
- **Big Data & Compute:** [[Spark]], [[Spark Architecture]], [[Hadoop]], [[HDFS]], [[MapReduce]], [[BigTable]], [[Batch vs Streaming Data]]
- **Scaling, Networking & Operations:** [[Horizontal & Vertical Scaling]], [[Latency vs Throughput]], [[Tail Latency]], [[Search Caching]], [[Microservices]], [[Kubernetes]], [[Deployment Patterns]], [[Feature Flags]], [[API]], [[REST]]
- **Languages & Tooling:** [[Go Language|Go]], [[Rust and Go]], [[Python Internals]], [[Shell Commands and Tricks]], [[Big O]]

## Science, ML & Search (`Science/`)

Core data science, machine learning, deep learning, NLP/LLMs, search & IR, statistics, and MLOps:

- **Search & Information Retrieval:** [[Search Architecture]], [[Search2.0 architecture]], [[Science/Understanding Transformer to Search 2.0|Understanding Transformer to Search 2.0]], [[Information Retrieval]], [[Query Understanding]], [[BM25]], [[Dense Retrieval]], [[Hybrid Retrieval]], [[SPLADE]], [[Approximate Nearest Neighbours]], [[Filtered Vector Search]], [[Learning to Rank]], [[Cross-Encoder]], [[Search Evaluation]], [[NDCG]]
- **LLMs, Transformers & AI Agents:** [[Transformers]], [[BERT]], [[RoBERTa]], [[Embeddings]], [[Tokenization]], [[Retrieval-Augmented Generation]], [[LLM Evaluation]], [[Tool Calling]], [[Model Context Protocol]], [[Structured Outputs]], [[Multi-Agent Systems]], [[Prompt Injection]]
- **ML & Deep Learning Foundations:** [[Decision Trees]], [[Random Forest]], [[Gradient Boosting Machines (GBM)]], [[XGBoost]], [[Light GBM]], [[CatBoost]], [[Deep Learning]], [[Backpropagation]], [[Gradient Descent]], [[Adam Optimizer]], [[Convolutional Networks]], [[Autoencoders]], [[K Means]], [[DBSCAN]]
- **Statistics, Experimentation & Math:** [[AB Testing]], [[Interleaving]], [[Hypothesis Testing]], [[Confidence Interval]], [[P-Value]], [[ARIMA]], [[Calculus]], [[Integral]], [[Jacobians]], [[Probability Calibration]]
- **MLOps & Lifecycle:** [[MLOPs]], [[ML Pipelines]], [[Experiment Tracking]], [[Data Drift]], [[Concept Drift]], [[Monitoring - MLOPS]]

## Coding, Cloud & Reference Folders

| Folder | Focus | Key Entry Points |
|---|---|---|
| `LeetCode/` | Algorithmic patterns & NeetCode/LC revision | [[Action-Plan Kanban#Coding Backlog\|Coding Backlog]], [[LeetCode/Binary Search/Binary Search\|Binary Search]], [[LeetCode/Linked List/LRU Cache\|LRU Cache]], [[LeetCode/Heap and Priority Queue/Design Twitter\|Design Twitter]] |
| `SQL/` | Analytical SQL patterns & practice | [[SQL/Ranking\|SQL Ranking]], [[SQL/SQL Best Practices\|SQL Best Practices]], [[SQL/Questions List\|SQL Questions List]] |
| `GCP/` | Google Cloud architecture & data services | [[GCP/GCP\|GCP Learning Map]], [[GCP/Storage Options\|GCP Storage Options]], [[GCP/BigQuery\|BigQuery]], [[GCP/PubSub\|Pub/Sub]] |
| `Job Interviews/` | Interview preparation, communication & behavioural prep | [[Job Interviews/Preparation\|Preparation]], [[Job Interviews/Behavioural/Behavioral Questions\|Behavioral Questions]], [[Job Interviews/Communication/STAR Answer Format\|STAR Answer Format]] |
| `Research_Paper/` | Paper summaries & PDFs | [[Research_Paper/Attention is not all you need\|Attention is not all you need]], [[Research_Paper/Deep and confident predictions for Time Series at Uber\|Uber Time Series Paper]] |
| `Finance/` | Financial accounting, valuation & ratios | [[Finance/Financial Accounting\|Financial Accounting]], [[Finance/Financial Ratios\|Financial Ratios]], [[Finance/Discounted Cash Flow (DCF)\|Discounted Cash Flow (DCF)]] |
| `Vim/` | Editor motions, modes & macros | [[Vim/Normal Mode Commands\|Normal Mode Commands]], [[Vim/Command Line Mode\|Command Line Mode]], [[Vim/Macros\|Macros]] |
| `Excalidraw/` & `Attachements/` | Visual diagrams & binary attachments | Embedded directly inside topic notes |
