---
tags:
  - leetcode
  - graphs
problem_number: 323
problem_url: \"https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/\"
difficulty: "Medium"
pattern: "Graphs"
languages:
  - Python
---

## Algorithm at a glance

![[Attachements/LeetCode/LC0323 - Number of Connected Components In An Undirected Graph.png|700]]

## Overview

Count connected components in an undirected graph. Merge sets when an edge joins different components.[^implementation]

Completion: [[Action-Plan Kanban#Coding Backlog|Coding Backlog]].

## How to Solve

1. Initialize a disjoint-set parent and size for every vertex; start the component count at n.
2. For each edge, find both roots using path compression.
3. If roots differ, attach the smaller component to the larger and decrement the count.

## Why It Works

Each successful union merges exactly two previously separate components, reducing their number by one.

## Worked Example

**Illustrative input:** `n = 5`, edges `[[0, 1], [1, 2], [3, 4]]`.

**Trace:** Three successful unions reduce five initial components to two.

**Result:** Return `2`.

## Common Pitfalls

Include isolated vertices in the initial count. Do not decrement the count for an edge already inside one component.

## Related Notes

- [[Action-Plan Kanban#Coding Backlog|Coding Backlog]] — Mark practice completion on the board.

## Template

### Python

Adapted reference implementation for the LeetCode Python 3 judge.

```python
from __future__ import annotations
from typing import List

class Solution:
    def countComponents(self, n: int, edges: List[List[int]]) -> int:
        parent, size = list(range(n)), [1] * n
        def find(node):
            while node != parent[node]:
                parent[node] = parent[parent[node]]
                node = parent[node]
            return node
        components = n
        for first, second in edges:
            a, b = find(first), find(second)
            if a == b:
                continue
            if size[a] < size[b]:
                a, b = b, a
            parent[b] = a
            size[a] += size[b]
            components -= 1
        return components
```

## Complexity

$O((V+E)\alpha(V))$ amortized time and $O(V)$ extra space with path compression and union by size. Bounds describe the implementation above and exclude required output unless stated otherwise.

## References & Useful Links

- [LeetCode — LC 323: Number of Connected Components In An Undirected Graph](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/) — Official problem statement.
[^implementation]: [NeetCode contributors — Python reference for LC 323](https://github.com/neetcode-gh/leetcode/blob/d5ebb3ea8bd4b52d605bc7aa179e22af684d31bb/python/0323-number-of-connected-components-in-an-undirected-graph.py) — Source implementation reviewed on 18 October 2026; the walkthrough and illustrative example are written for this vault. Code is adapted where needed for the stated approach.

> [!info]- Reference implementation licence
> ![[LeetCode/LICENSE#Implementation Licence]]
