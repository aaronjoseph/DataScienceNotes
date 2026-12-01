---
tags:
  - data-engineering
  - distributed-systems
---

Co-ordinates tasks running on the cluster
Assigns new nodes in cases of faliures.

Components of Yarn

1. Resource Manager
	1. Runs on a single master node
	2. Schedules tasks across nodes
2. Node Manager
	1. Run on all other nodes
	2. Manages tasks on the individual node
	
Scheduling Policies in YARN

1. FIFI Scheduler
2. Capacity Scheduler
3. Fair Scheduler
