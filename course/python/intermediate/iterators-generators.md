# Iterators and Generators

Iterators produce values one at a time. Generators are an easy way to create iterators.

## Iterables and iterators

```python
nums = [1, 2, 3]
it = iter(nums)
print(next(it))  # 1
print(next(it))  # 2
```

## Generator functions

Use `yield` to produce values lazily:

```python
def countdown(n):
    while n > 0:
        yield n
        n -= 1

for value in countdown(3):
    print(value)
```

## Why generators?

- Memory efficient for large or infinite sequences.
- Useful for streaming/pipelines.

```python
def read_large(path):
    with open(path, "r", encoding="utf-8") as f:
        for line in f:
            yield line.strip()
```

## Generator expressions

```python
squares = (x * x for x in range(1_000_000))
print(next(squares))
```

## `itertools`

```python
from itertools import islice, count

for n in islice(count(10, 2), 5):
    print(n)  # 10,12,14,16,18
```

:::{tip}
Use generators when you don't need all values in memory at once.
:::

## Practice

:::{tip} Try it yourself
Write a generator that yields Fibonacci numbers up to n and iterate over it with a `for` loop.
:::
