# Concurrency

Concurrency lets programs handle multiple tasks efficiently. Python offers threads, processes, and async/await.

## When to use what

| Model | Good for | Notes |
|---|---|---|
| `threading` | I/O-bound tasks | GIL limits CPU-bound parallelism |
| `multiprocessing` | CPU-bound tasks | Separate processes, more overhead |
| `asyncio` | Many I/O-bound tasks | Single-threaded, cooperative |

## Threads

```python
import threading
import time

def worker(name):
    print(f"start {name}")
    time.sleep(1)
    print(f"end {name}")

threads = [threading.Thread(target=worker, args=(i,)) for i in range(3)]
for t in threads: t.start()
for t in threads: t.join()
```

## Processes

```python
from multiprocessing import Process

def compute(n):
    print(n * n)

if __name__ == "__main__":
    p = Process(target=compute, args=(10,))
    p.start()
    p.join()
```

## Async/Await

```python
import asyncio

async def fetch(name, delay):
    await asyncio.sleep(delay)
    return f"{name} done"

async def main():
    results = await asyncio.gather(
        fetch("A", 1),
        fetch("B", 1),
    )
    print(results)

asyncio.run(main())
```

:::{warning}
Don't mix blocking CPU/I-O calls into async code without offloading (`asyncio.to_thread`, executors), or you'll block the event loop.
:::

## Practice

:::{tip} Try it yourself
Write an async function that simulates two I/O tasks with `asyncio.sleep` and runs them with `gather`.
:::
