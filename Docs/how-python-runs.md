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
    Cpython-->>Terminal: the program's output
```
    