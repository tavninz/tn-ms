# Comprehensions

Comprehensions provide a concise way to build collections from iterables.

## List comprehensions

```python
squares = [x * x for x in range(6)]
print(squares)  # [0, 1, 4, 9, 16, 25]
```

With a condition:

```python
evens = [x for x in range(10) if x % 2 == 0]
print(evens)  # [0, 2, 4, 6, 8]
```

## Dict comprehensions

```python
names = ["alice", "bob"]
lengths = {name: len(name) for name in names}
print(lengths)  # {'alice': 5, 'bob': 3}
```

## Set comprehensions

```python
nums = [1, 2, 2, 3, 3]
unique_squares = {x * x for x in nums}
print(unique_squares)  # {1, 4, 9}
```

## Generator expressions

```python
total = sum(x * x for x in range(1000000))
print(total)
```

Generator expressions are memory-efficient because they produce values lazily.

:::{warning}
Avoid overly complex comprehensions. If it's hard to read, use a regular loop instead.
:::

## Practice

:::{tip} Try it yourself
Use a list comprehension to get squares of odd numbers 1-20, and a dict comprehension mapping numbers to their cubes.
:::
