# Functions

Functions group reusable logic. They make code easier to read, test, and maintain.

## Defining a function

```python
def greet(name):
    return f"Hello, {name}!"

print(greet("Alice"))
```

## Parameters and arguments

```python
def add(a, b=0):
    return a + b

print(add(2, 3))  # 5
print(add(2))     # 2 (default b=0)
```

## Keyword arguments

```python
def describe_pet(name, species="dog"):
    print(f"{name} is a {species}")

describe_pet(species="cat", name="Mimi")
```

## `*args` and `**kwargs`

```python
def total(*args):
    return sum(args)

print(total(1, 2, 3, 4))  # 10

def show_info(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")

show_info(name="Alice", role="Dev")
```

## Return values

```python
def min_max(numbers):
    return min(numbers), max(numbers)

low, high = min_max([3, 1, 9, 2])
```

## Lambda functions

Small anonymous functions:

```python
square = lambda x: x * x
print(square(5))  # 25

nums = [3, 1, 2]
print(sorted(nums, key=lambda x: -x))  # [3, 2, 1]
```

## Docstrings

```python
def area(radius: float) -> float:
    """Return the area of a circle given its radius."""
    import math
    return math.pi * radius ** 2
```

:::{tip}
Prefer normal `def` functions over lambdas when the logic is more than a simple expression.
:::

## Practice

:::{tip} Try it yourself
Write a function `is_even(n)` and another `describe_number(n)` that returns a string using `is_even`.
:::
