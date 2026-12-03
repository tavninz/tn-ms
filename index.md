# Python from Basics to Advanced

**A practical learning path · For beginners to advancing Python developers**

## The problem with "just learning syntax"

Many people start Python by copying snippets: a loop here, a function there, a class from a tutorial. It works — until the code grows. Variables have unclear names, errors crash the program, files are lost, and nobody (including you, two weeks later) can explain why a piece of code exists.

This documentation takes a different path. Instead of isolated tricks, you learn Python as a set of skills that build on each other: from writing your first script, to structuring data, to handling errors, to building reliable and maintainable programs.

**No programming background is needed for the first section.** If you already know the basics, jump to the section that matches your level.

## How the learning path flows

The path is organized in four stages. Each stage adds a new layer of capability.

| Stage | Focus | What you gain |
|---|---|---|
| **Basics** | Values, control flow, functions | Write clear scripts that make decisions and reuse logic |
| **Data Structures** | Lists, dicts, sets, strings, comprehensions | Model and transform real data efficiently |
| **Intermediate** | Modules, files, errors, OOP, generators | Organize code, persist data, handle failures, design objects |
| **Advanced** | Decorators, context managers, typing, concurrency, testing/packaging | Write robust, scalable, and professional Python |

## The principles behind this guide

Each section emphasizes a practical principle — a habit that makes code easier to read, test, and trust.

| Principle | In one sentence | Where |
|---|---|---|
| **Clear names and intent** | Code should say what it means; names and comments explain why. | [Getting Started](basics/getting-started.md) |
| **Know your data** | Understand types and conversions before operating on values. | [Variables & Data Types](basics/variables-data-types.md) |
| **Make logic explicit** | Conditions and loops should read like clear decisions. | [Control Flow](basics/control-flow.md) |
| **One function, one job** | Small, reusable functions are easier to test and trust. | [Functions](basics/functions.md) |
| **Choose the right structure** | The data structure should match the problem. | [Data Structures](data-structures/lists-tuples.md) |
| **Fail clearly** | Validate input and handle errors where they happen. | [Errors & Exceptions](intermediate/errors-exceptions.md) |
| **Never lose data** | Use safe file patterns and explicit persistence. | [File I/O](intermediate/file-io.md) |
| **Design for change** | Separate behavior, state, and configuration. | [OOP](intermediate/oop.md) / [Decorators](advanced/decorators.md) |
| **Verify before you trust** | Tests and type checks catch problems early. | [Type Hints](advanced/type-hints.md) / [Testing & Packaging](advanced/testing-packaging.md) |

## Start here

1. **Set up Python.** Follow the [Setup](setup.md) guide to install Python and run your first script.
2. **Read the guide.** The [Course Guide](course-guide.md) explains how this learning path is organized and how to get the most out of it.
3. **Follow the path.** Start at [Getting Started](basics/getting-started.md), or jump to the section you need.
4. **Practice actively.** Run every example, change values, break things on purpose, and fix them.

## Learning path

| # | Topic | You learn | Read |
|---|---|---|---|
| 1 | Getting Started | Install Python, REPL, scripts, style basics | [Open](basics/getting-started.md) |
| 2 | Variables & Data Types | `int`, `float`, `str`, `bool`, `None`, conversion | [Open](basics/variables-data-types.md) |
| 3 | Operators & Input | Arithmetic, comparison, logic, `input()` | [Open](basics/operators-input.md) |
| 4 | Control Flow | `if`, `for`, `while`, `break`, `match` | [Open](basics/control-flow.md) |
| 5 | Functions | `def`, args, return, lambda, docstrings | [Open](basics/functions.md) |
| 6 | Lists & Tuples | Ordered collections, slicing, mutability | [Open](data-structures/lists-tuples.md) |
| 7 | Dictionaries & Sets | Key-value mapping, uniqueness, set operations | [Open](data-structures/dicts-sets.md) |
| 8 | Strings | Formatting, methods, slicing, Unicode text | [Open](data-structures/strings.md) |
| 9 | Comprehensions | List/dict/set comprehensions, generator expressions | [Open](data-structures/comprehensions.md) |
| 10 | Modules & Packages | Imports, stdlib, project structure | [Open](intermediate/modules-packages.md) |
| 11 | File I/O | Read/write files, JSON, `pathlib` | [Open](intermediate/file-io.md) |
| 12 | Errors & Exceptions | `try/except`, raising, custom exceptions | [Open](intermediate/errors-exceptions.md) |
| 13 | OOP | Classes, inheritance, dataclasses, properties | [Open](intermediate/oop.md) |
| 14 | Iterators & Generators | `iter`, `next`, `yield`, `itertools` | [Open](intermediate/iterators-generators.md) |
| 15 | Decorators | Wrappers, `@wraps`, decorator factories | [Open](advanced/decorators.md) |
| 16 | Context Managers | `with`, `__enter__/__exit__`, `contextlib` | [Open](advanced/context-managers.md) |
| 17 | Type Hints | Annotations, generics, `mypy`/`pyright` | [Open](advanced/type-hints.md) |
| 18 | Concurrency | Threads, processes, `asyncio` | [Open](advanced/concurrency.md) |
| 19 | Testing & Packaging | `pytest`, venv, `pyproject.toml` | [Open](advanced/testing-packaging.md) |

## Reference

- [Course Guide](course-guide.md) — how to use this path, learning strategy, and principles.
- [Setup](setup.md) — install Python and prepare your environment.
- [Resources](resources.md) — official docs, practice sites, and tools.

```{note}
This site is built with [MyST Markdown](https://mystmd.org/). You can extend it by adding new pages and updating `myst.yml`.
```
