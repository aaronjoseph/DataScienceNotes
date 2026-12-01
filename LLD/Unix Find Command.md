---
tags:
  - lld
  - system-design
---

## Problem Statement & Requirements

Design an extensible, in-memory **Unix `find` command** library that searches a hierarchical directory tree for files matching composable filtering criteria—supporting both basic attribute filters (file size, extension, name) and compound boolean predicates (`AND`, `OR`, `AND NOT`) evaluated strictly left-to-right.

A naive implementation that accepts optional flags such as `find(dir, min_size=None, extension=None, name=None)` quickly collapses under combinatorial explosion as soon as new attributes (regex, modification time, permissions) or arbitrary boolean logic are introduced. A clean Low-Level Design separates **tree representation**, **predicate evaluation**, and **graph traversal** so new filters can be added without modifying the search engine.

### Functional Requirements

- **Hierarchical file system model:** Represent directories (which contain nested directories and files) and files (with `name`, full `path`, `size` in bytes, `extension`, and extensible metadata such as `modified_at`).
- **Basic attribute filters:** Filter files by minimum/maximum size, exact extension, name substring/prefix/exact match, and future attributes (e.g., regular expressions or timestamps).
- **Boolean predicate composition:** Combine any sequence of filters with `AND`, `OR`, and `AND NOT`, evaluated **strictly left-to-right** (left-associative chaining).
- **Deterministic output:** Return **unique, lexicographically sorted** full file paths matching the criteria beneath a given starting directory.
- **Extensibility (Open/Closed Principle):** Adding a new filter criterion (e.g., `NameRegexFilter` or `ModifiedAfterFilter`) must require zero changes to `FileSearcher` or existing filters.

### Non-Functional Requirements

- **Traversal efficiency:** Visit each node in the target subtree once in $O(V + E)$ time (which is $O(N)$ for a tree of $N$ nodes), and sort only the $K$ matched paths in $O(K \log K)$ time.
- **Short-circuit evaluation:** Composite boolean filters (`AndFilter`, `OrFilter`) must short-circuit so expensive leaf checks (such as regex matching) are skipped when earlier predicates already determine the outcome.
- **Memory safety on deep trees:** Support clean recursive DFS for readability, with a straightforward swap to iterative stack-based DFS when directory depth could exceed the call-stack limit.

## Interview Strategy: Core Methods to Write First

In a time-boxed LLD interview, skip filesystem-builder boilerplate first and immediately establish the two core abstractions that prove the design is extensible:

1. **`Filter.matches(file: File) -> bool`** (plus `AndFilter`, `OrFilter`, `NotFilter`) — immediately demonstrates the **Strategy** and **Specification** patterns and satisfies the Open/Closed Principle.
2. **`FileSearcher.search(start_dir: Directory, criteria: Filter) -> list[str]`** — shows that the traversal engine depends *only* on the abstract `Filter` interface and never inspects concrete filter types.

Once the interviewer agrees on those two contracts, fill in the `FileSystemNode` (`File` / `Directory`) Composite hierarchy, concrete leaf filters, and the left-to-right `PredicateBuilder`.

## Object-Oriented Architecture (Composite + Strategy + Specification)

The design combines three classic patterns:

- **Composite Pattern (`FileSystemNode`, `File`, `Directory`):** Treats files and directories uniformly inside a recursive tree so traversal code handles arbitrary nesting depth cleanly.
- **Strategy Pattern (`Filter` and concrete leaf filters):** Encapsulates each matching rule behind a single `matches(file)` method.
- **Specification Pattern (`AndFilter`, `OrFilter`, `NotFilter`):** Wraps `Filter` instances inside recursive boolean combinators that themselves implement `Filter`, allowing arbitrarily deep predicate trees to be passed anywhere a single `Filter` is expected.

```mermaid
classDiagram
    class FileSystemNode {
        <<abstract>>
        +name: str
        +path: str
        +is_directory() bool
    }

    class File {
        +size: int
        +modified_at: int
        +extension: str
        +is_directory() bool
    }

    class Directory {
        -_children: dict
        +add_child(node: FileSystemNode) None
        +get_child(name: str) FileSystemNode
        +children() Iterable
        +is_directory() bool
    }

    class Filter {
        <<abstract>>
        +matches(file: File) bool
    }

    class MinSizeFilter {
        +min_bytes: int
        +matches(file: File) bool
    }

    class ExtensionFilter {
        +extension: str
        +matches(file: File) bool
    }

    class NameRegexFilter {
        -_regex: Pattern
        +matches(file: File) bool
    }

    class AndFilter {
        +left: Filter
        +right: Filter
        +matches(file: File) bool
    }

    class OrFilter {
        +left: Filter
        +right: Filter
        +matches(file: File) bool
    }

    class NotFilter {
        +inner: Filter
        +matches(file: File) bool
    }

    class PredicateBuilder {
        -_root: Filter
        +where(predicate: Filter) PredicateBuilder
        +combine(op: LogicalOp, predicate: Filter) PredicateBuilder
        +build() Filter
    }

    class FileSearcher {
        +search(start_dir: Directory, criteria: Filter) list
        -_dfs(directory: Directory, criteria: Filter, matched: set) None
    }

    FileSystemNode <|-- File
    FileSystemNode <|-- Directory
    Directory o-- FileSystemNode : contains
    Filter <|-- MinSizeFilter
    Filter <|-- ExtensionFilter
    Filter <|-- NameRegexFilter
    Filter <|-- AndFilter
    Filter <|-- OrFilter
    Filter <|-- NotFilter
    AndFilter o-- Filter : wraps
    OrFilter o-- Filter : wraps
    NotFilter o-- Filter : negates
    PredicateBuilder ..> Filter : constructs
    FileSearcher ..> Directory : traverses
    FileSearcher ..> Filter : evaluates
```

### Why This Satisfies the Open/Closed Principle

`FileSearcher` is **closed for modification** (it only calls `criteria.matches(file)`) and **open for extension** (any new requirement such as `NameRegexFilter`, `ModifiedAfterFilter`, or `OwnerFilter` is just a new subclass of `Filter`). Neither `FileSearcher` nor `AndFilter` / `OrFilter` / `NotFilter` ever changes.

## Left-to-Right Boolean Predicate Evaluation

A subtle but critical requirement in boolean-predicate file search is **associativity**. Standard boolean algebra gives `AND` higher precedence than `OR`, whereas left-to-right chained query APIs evaluate strictly in order of appearance:

- Query chain: `ext == "log"` `OR` `ext == "xml"` `AND` `size >= 1000`
- **Left-to-right evaluation:** `((ext == "log") OR (ext == "xml")) AND (size >= 1000)`
- **Standard precedence:** `(ext == "log") OR ((ext == "xml") AND (size >= 1000))`

For a 400-byte file `debug.log`, left-to-right returns `False` (fails the final `size >= 1000` gate), whereas standard precedence would return `True`. `PredicateBuilder` encodes strict left-to-right folding by wrapping the accumulated `_root` as the `left` child of each new binary combinator, and translating `AND NOT B` into `AndFilter(_root, NotFilter(B))`.

```mermaid
flowchart TD
    root["AndFilter (final root)"]
    orNode["OrFilter (step 2)"]
    extLog["ExtensionFilter('log')"]
    extXml["ExtensionFilter('xml')"]
    minSize["MinSizeFilter(1000)"]

    root -->|"left"| orNode
    root -->|"right"| minSize
    orNode -->|"left"| extLog
    orNode -->|"right"| extXml
```

> [!tip] Supporting Parentheses or Precedence as a Follow-Up
> Because the runtime engine evaluates an arbitrary `Filter` expression tree, adding full operator precedence (`NOT` > `AND` > `OR`) or parenthesized query strings only requires swapping `PredicateBuilder` for a Shunting-Yard parser—`FileSearcher` and every `Filter` class stay untouched.

## Traversal Mechanics & Execution Flow

`FileSearcher.search()` performs a depth-first traversal starting from `start_dir`, evaluates `criteria.matches(child)` on every `File` leaf, deduplicates matches in a `set[str]`, and returns `sorted(matched)`.

```mermaid
sequenceDiagram
    participant Client
    participant Builder as PredicateBuilder
    participant Searcher as FileSearcher
    participant Dir as Directory
    participant Criteria as Filter Tree

    Client->>Builder: where(ext='log').combine(OR, ext='xml').combine(AND, min_size=1000).build()
    Builder-->>Client: rootFilter (AndFilter)
    Client->>Searcher: search(start_dir, rootFilter)
    loop Recursive DFS over subtree
        Searcher->>Dir: children()
        Dir-->>Searcher: [subdirectories, files]
        alt child is Directory
            Searcher->>Searcher: _dfs(child, rootFilter, matched)
        else child is File
            Searcher->>Criteria: matches(child)
            Criteria-->>Searcher: True / False
            opt matched
                Searcher->>Searcher: matched.add(child.path)
            end
        end
    end
    Searcher-->>Client: sorted(matched)
```

### Time & Space Complexity

Let $N$ be the total number of nodes (files and directories) in the starting subtree, $F \le N$ be the number of files, $P$ be the number of leaf predicates in the `Filter` tree, $K \le F$ be the number of matching files, and $D$ be the maximum directory nesting depth.

Total worst-case search time:

$$
T(N, F, P, K) = O(N + F \cdot P + K \log K)
$$

Auxiliary space complexity (excluding the output list of $K$ paths):

$$
S(D, K) = O(D + K)
$$

Here $O(D)$ is the DFS recursion stack depth and $O(K)$ is the deduplication set holding matched paths before sorting.

## Complete Python 3 Implementation & Unit Tests

The implementation below is self-contained, type-annotated, and verified with `python3`. It supports both single filters, Python operator overloads (`&`, `|`, `~`), and the strict left-to-right `PredicateBuilder`.

```python
from __future__ import annotations

import re
from abc import ABC, abstractmethod
from dataclasses import dataclass
from enum import Enum
from typing import Iterable


# --- Composite Pattern: In-Memory File System ---


class FileSystemNode(ABC):
    def __init__(self, name: str, path: str) -> None:
        self.name = name
        self.path = path

    @abstractmethod
    def is_directory(self) -> bool:
        ...


class File(FileSystemNode):
    def __init__(
        self,
        name: str,
        path: str,
        size: int,
        modified_at: int = 0,
    ) -> None:
        if size < 0:
            raise ValueError("File size must be non-negative")
        super().__init__(name=name, path=path)
        self.size = size
        self.modified_at = modified_at

    @property
    def extension(self) -> str:
        # Treat dotfiles like ".gitignore" as having no extension.
        trimmed = self.name.lstrip(".")
        if "." not in trimmed:
            return ""
        return trimmed.rsplit(".", 1)[1].lower()

    def is_directory(self) -> bool:
        return False


class Directory(FileSystemNode):
    def __init__(self, name: str, path: str) -> None:
        super().__init__(name=name, path=path)
        self._children: dict[str, FileSystemNode] = {}

    def is_directory(self) -> bool:
        return True

    def add_child(self, node: FileSystemNode) -> None:
        self._children[node.name] = node

    def get_child(self, name: str) -> FileSystemNode | None:
        return self._children.get(name)

    def children(self) -> Iterable[FileSystemNode]:
        return self._children.values()


class InMemoryFileSystem:
    def __init__(self) -> None:
        self.root = Directory(name="", path="/")

    def add_file(self, full_path: str, size: int, modified_at: int = 0) -> File:
        parts = [p for p in full_path.strip("/").split("/") if p]
        if not parts:
            raise ValueError("File path cannot be root '/'")
        curr = self.root
        built = ""
        for folder in parts[:-1]:
            built = f"{built}/{folder}"
            nxt = curr.get_child(folder)
            if nxt is None:
                nxt = Directory(name=folder, path=built)
                curr.add_child(nxt)
            elif not isinstance(nxt, Directory):
                raise ValueError(f"Path component '{built}' is a file, not a directory")
            curr = nxt

        filename = parts[-1]
        file_path = f"{built}/{filename}"
        file_node = File(name=filename, path=file_path, size=size, modified_at=modified_at)
        curr.add_child(file_node)
        return file_node

    def get_directory(self, dir_path: str) -> Directory:
        if dir_path == "/":
            return self.root
        parts = [p for p in dir_path.strip("/").split("/") if p]
        curr: FileSystemNode = self.root
        for part in parts:
            if not isinstance(curr, Directory):
                raise FileNotFoundError(f"Not a directory: {dir_path}")
            nxt = curr.get_child(part)
            if nxt is None:
                raise FileNotFoundError(f"Directory not found: {dir_path}")
            curr = nxt
        if not isinstance(curr, Directory):
            raise NotADirectoryError(f"Path is a file, not a directory: {dir_path}")
        return curr


# --- Strategy + Specification Pattern: Composable Filters ---


class Filter(ABC):
    @abstractmethod
    def matches(self, file: File) -> bool:
        ...

    def __and__(self, other: Filter) -> Filter:
        return AndFilter(self, other)

    def __or__(self, other: Filter) -> Filter:
        return OrFilter(self, other)

    def __invert__(self) -> Filter:
        return NotFilter(self)


class MinSizeFilter(Filter):
    def __init__(self, min_bytes: int) -> None:
        self.min_bytes = min_bytes

    def matches(self, file: File) -> bool:
        return file.size >= self.min_bytes


class MaxSizeFilter(Filter):
    def __init__(self, max_bytes: int) -> None:
        self.max_bytes = max_bytes

    def matches(self, file: File) -> bool:
        return file.size <= self.max_bytes


class ExtensionFilter(Filter):
    def __init__(self, extension: str) -> None:
        self.extension = extension.lstrip(".").lower()

    def matches(self, file: File) -> bool:
        return file.extension == self.extension


class NameContainsFilter(Filter):
    def __init__(self, substring: str, case_sensitive: bool = True) -> None:
        self.substring = substring if case_sensitive else substring.lower()
        self.case_sensitive = case_sensitive

    def matches(self, file: File) -> bool:
        target = file.name if self.case_sensitive else file.name.lower()
        return self.substring in target


class NameRegexFilter(Filter):
    """Extensibility example — added with zero edits to FileSearcher (OCP)."""

    def __init__(self, pattern: str) -> None:
        self._regex = re.compile(pattern)

    def matches(self, file: File) -> bool:
        return self._regex.search(file.name) is not None


class ModifiedAfterFilter(Filter):
    """Extensibility example — metadata filter with zero edits to FileSearcher."""

    def __init__(self, timestamp: int) -> None:
        self.timestamp = timestamp

    def matches(self, file: File) -> bool:
        return file.modified_at > self.timestamp


class AndFilter(Filter):
    def __init__(self, left: Filter, right: Filter) -> None:
        self.left = left
        self.right = right

    def matches(self, file: File) -> bool:
        return self.left.matches(file) and self.right.matches(file)


class OrFilter(Filter):
    def __init__(self, left: Filter, right: Filter) -> None:
        self.left = left
        self.right = right

    def matches(self, file: File) -> bool:
        return self.left.matches(file) or self.right.matches(file)


class NotFilter(Filter):
    def __init__(self, inner: Filter) -> None:
        self.inner = inner

    def matches(self, file: File) -> bool:
        return not self.inner.matches(file)


class LogicalOp(Enum):
    AND = "AND"
    OR = "OR"
    AND_NOT = "AND NOT"


@dataclass
class PredicateBuilder:
    """Builds a strictly left-to-right boolean specification tree."""

    _root: Filter | None = None

    def where(self, predicate: Filter) -> PredicateBuilder:
        if self._root is not None:
            raise ValueError("Initial predicate already set; use combine()")
        self._root = predicate
        return self

    def combine(self, op: LogicalOp, predicate: Filter) -> PredicateBuilder:
        if self._root is None:
            raise ValueError("Call where() before combine()")
        if op == LogicalOp.AND:
            self._root = AndFilter(self._root, predicate)
        elif op == LogicalOp.OR:
            self._root = OrFilter(self._root, predicate)
        elif op == LogicalOp.AND_NOT:
            self._root = AndFilter(self._root, NotFilter(predicate))
        else:
            raise ValueError(f"Unsupported operator: {op}")
        return self

    def build(self) -> Filter:
        if self._root is None:
            raise ValueError("PredicateBuilder has no filters")
        return self._root


# --- Search Engine ---


class FileSearcher:
    def search(self, start_dir: Directory, criteria: Filter) -> list[str]:
        matched: set[str] = set()
        self._dfs(start_dir, criteria, matched)
        return sorted(matched)

    def _dfs(self, directory: Directory, criteria: Filter, matched: set[str]) -> None:
        for child in directory.children():
            if isinstance(child, Directory):
                self._dfs(child, criteria, matched)
            elif isinstance(child, File) and criteria.matches(child):
                matched.add(child.path)


# --- Unit Tests ---


def run_tests() -> None:
    fs = InMemoryFileSystem()
    fs.add_file("/var/log/app.log", size=1200, modified_at=100)
    fs.add_file("/var/log/debug.log", size=400, modified_at=200)
    fs.add_file("/var/log/archive/old.tar.gz", size=5000, modified_at=50)
    fs.add_file("/var/data/report.xml", size=800, modified_at=300)
    fs.add_file("/var/data/.gitignore", size=50, modified_at=150)

    searcher = FileSearcher()
    root = fs.get_directory("/var")

    # 1. Basic single filters
    assert searcher.search(root, ExtensionFilter("log")) == [
        "/var/log/app.log",
        "/var/log/debug.log",
    ]
    assert searcher.search(root, MinSizeFilter(1000)) == [
        "/var/log/app.log",
        "/var/log/archive/old.tar.gz",
    ]

    # 2. Dotfile has empty extension
    assert searcher.search(root, ExtensionFilter("")) == ["/var/data/.gitignore"]

    # 3. Strict left-to-right evaluation:
    # (ext == "log" OR ext == "xml") AND size >= 1000
    # Left-to-right matches ONLY app.log (1200 bytes), excluding debug.log (400 bytes).
    ltr_filter = (
        PredicateBuilder()
        .where(ExtensionFilter("log"))
        .combine(LogicalOp.OR, ExtensionFilter("xml"))
        .combine(LogicalOp.AND, MinSizeFilter(1000))
        .build()
    )
    assert searcher.search(root, ltr_filter) == ["/var/log/app.log"]

    # 4. AND NOT operator
    not_debug = (
        PredicateBuilder()
        .where(ExtensionFilter("log"))
        .combine(LogicalOp.AND_NOT, NameContainsFilter("debug"))
        .build()
    )
    assert searcher.search(root, not_debug) == ["/var/log/app.log"]

    # 5. Open/Closed extensibility: custom Regex + mtime filters
    recent_logs = NameRegexFilter(r"^(app|report)\.") & ModifiedAfterFilter(150)
    assert searcher.search(root, recent_logs) == ["/var/data/report.xml"]

    # 6. Subdirectory scoping
    log_dir = fs.get_directory("/var/log")
    assert searcher.search(log_dir, MaxSizeFilter(500)) == ["/var/log/debug.log"]

    print("All Unix Find Command tests passed!")


if __name__ == "__main__":
    run_tests()
```

## Worked Example

Consider the directory tree under `/var` populated in the test suite:

- `/var/log/app.log` (`size = 1200`, `ext = "log"`)
- `/var/log/debug.log` (`size = 400`, `ext = "log"`)
- `/var/log/archive/old.tar.gz` (`size = 5000`, `ext = "gz"`)
- `/var/data/report.xml` (`size = 800`, `ext = "xml"`)
- `/var/data/.gitignore` (`size = 50`, `ext = ""`)

Now trace the left-to-right query `ext == "log"` `OR` `ext == "xml"` `AND` `size >= 1000`:

1. **Build tree:** `PredicateBuilder` produces `AndFilter(OrFilter(ExtensionFilter("log"), ExtensionFilter("xml")), MinSizeFilter(1000))`.
2. **Evaluate `/var/log/app.log`:** `OrFilter` evaluates `True` on its left branch (short-circuits right branch); `MinSizeFilter(1000)` evaluates `1200 >= 1000` (`True`). Added to `matched`.
3. **Evaluate `/var/log/debug.log`:** `OrFilter` evaluates `True`; `MinSizeFilter(1000)` evaluates `400 >= 1000` (`False`). Rejected.
4. **Evaluate `/var/log/archive/old.tar.gz`:** `OrFilter` evaluates `False`; `AndFilter` short-circuits and never calls `MinSizeFilter`. Rejected.
5. **Evaluate `/var/data/report.xml`:** `OrFilter` evaluates `True` on its right branch; `MinSizeFilter(1000)` evaluates `800 >= 1000` (`False`). Rejected.
6. **Return sorted unique paths:** `["/var/log/app.log"]`.

## Limitations, Edge Cases & Follow-Up Extensions

- **Symbolic link cycles:** On a real POSIX filesystem, a symlink can point to an ancestor directory and cause infinite recursion. Fix this by tracking visited `(device_id, inode)` pairs in a `set` during traversal when symlink following is enabled.
- **Deep directory trees (stack overflow):** Python's default recursion limit is 1,000 frames. Replacing `_dfs` with an explicit `list[Directory]` stack removes recursion-depth limits without changing any other class.
- **Streaming large result sets:** Returning `list[str]` buffers all matches in memory before sorting. For millions of files, expose a lazy `iter_search(start_dir, criteria) -> Iterator[str]` generator alongside `search()`.
- **Dotfiles and multi-part extensions:** `File.extension` strips leading dots so `.gitignore` has extension `""` rather than `"gitignore"`, and uses `rsplit(".", 1)` so `old.tar.gz` yields `"gz"`. If compound extensions like `tar.gz` are required, use a suffix or regex filter ([[Data Engineering/Regex|Regex]]).
- **Directory-level pruning:** Real Unix `find` supports `-maxdepth` and `-prune` to skip entire subtrees (such as `.git/` or `node_modules/`). Add an optional `DirectoryFilter` or `max_depth: int | None` parameter to `search()` to prune before descending.

## Related Notes

- [[Data Engineering/Regex|Regex]] — Pattern-matching mechanics behind `NameRegexFilter`.
- [[Data Engineering/Big O|Big O]] — Asymptotic analysis for tree traversal and output sorting.
- [[LLD/Thread-Safe Cache|Thread-Safe Cache]] — Another Strategy-pattern LLD separating core engine logic from pluggable policies.

## References & Useful Links

- [Design Unix Find Command — File Search (CodeZym #14)](https://codezym.com/question/14-design-unix-find-command-file-search) — Problem specification for hierarchical file search with size, extension, and name filters.
- [Design Unix Find Command — Boolean Predicates (CodeZym #15)](https://codezym.com/question/15-design-unix-find-command-boolean-predicates) — Problem specification for left-to-right `AND`, `OR`, and `AND NOT` predicate composition with unique sorted output.
