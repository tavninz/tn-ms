# Context Managers

Context managers manage setup and cleanup reliably, most commonly with the `with` statement.

## Using `with`

```python
with open("data.txt", "r", encoding="utf-8") as f:
    data = f.read()
# file is closed automatically here
```

## Creating a context manager with `contextlib`

```python
from contextlib import contextmanager
import time

@contextmanager
def timer(label: str):
    start = time.perf_counter()
    try:
        yield
    finally:
        elapsed = time.perf_counter() - start
        print(f"{label}: {elapsed:.3f}s")

with timer("work"):
    sum(range(1_000_000))
```

## Class-based context manager

```python
class ManagedResource:
    def __enter__(self):
        print("Acquire resource")
        return self

    def __exit__(self, exc_type, exc, tb):
        print("Release resource")
        return False  # don't suppress exceptions

with ManagedResource():
    print("Using resource")
```

## Multiple context managers

```python
with open("in.txt", "r", encoding="utf-8") as src, \
     open("out.txt", "w", encoding="utf-8") as dst:
    dst.write(src.read())
```

:::{note}
`__exit__` receives exception info if an error occurred inside the `with` block. Returning `True` suppresses the exception (use carefully).
:::

## Practice

:::{tip} Try it yourself
Create a context manager that prints 'start'/'end' around a block and use it with `with`.
:::
