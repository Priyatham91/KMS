---
title: How Python runs
date: 2026-12-02
tags:
  - python
  - diagrams
draft: true
---

# How python runs

When we run a python files, CPython compiles the source code to bytecode, and its virtual machine executes that bytecode.
Source: [Python glossary](https://docs.python.org/3/glossary.html#term-bytecode)

## From source to output

```mermaid
flowchart LR
    source[hello.py source code] -->|compiled to| bytecode[Bytecode]
    bytecode -->|executed by| vm[Pythom virtual machine]
    vm --> output[Output]
```

## What happens when we run it

```mermaid
sequenceDiagram
    participant You
    participant Terminal
    participant CPython
    You->>Terminal: python3 hello.py
    Terminal->>CPython: start the interpreter with hello.py
    CPython->>CPython: compile the source to bytecode
    CPython->>CPython: execute the bytecode
    CPython-->>Terminal: the program's output
```

## The sum a loop computes

```python
n = 100
total = 0
for i in range(1, n + 1):
    total += i
```

This loop computes $\sum_{i=1}^{n} i$, the sum of every whole number from 1 to $n$.

$$
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
$$

For $n = 100$, that is 5050, the same value `sum(range(1,101))` returns.
