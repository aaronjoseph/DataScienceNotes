---
tags:
  - data-engineering
  - distributed-systems
  - databases
---

Is a database management system on top of [[Hadoop]]. 
Integrates with your application just like a traditional database.

This is inbetween BigData Technology and Storage technology.

- It is a columnar datastore
- Denormalized storage
- Only CRUD operations supported [Create, Read, Update & Delete]
- ACID at row level
	- Operations are atomic at the level of `Row`
