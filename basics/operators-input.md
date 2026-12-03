# Operators and Input

Operators let you perform computations and comparisons. Input lets your program interact with users.

## Arithmetic operators

```python
a, b = 10, 3
print(a + b)   # 13
print(a - b)   # 7
print(a * b)   # 30
print(a / b)   # 3.333...
print(a // b)  # 3  (floor division)
print(a % b)   # 1  (modulo)
print(a ** b)  # 1000 (power)
```

## Comparison operators

```python
x = 5
print(x == 5)  # True
print(x != 3)  # True
print(x > 3)   # True
print(x <= 5)  # True
```

## Logical operators

```python
age = 20
has_id = True
print(age >= 18 and has_id)  # True
print(age < 18 or has_id)    # True
print(not has_id)            # False
```

## Assignment operators

```python
n = 10
n += 5   # n = 15
n *= 2   # n = 30
```

## User input

`input()` returns a string:

```python
name = input("Your name: ")
print(f"Hello, {name}")
```

Convert when you need numbers:

```python
age = int(input("Your age: "))
print(age + 1)
```

:::{tip}
When handling user input in real programs, validate it before converting to avoid `ValueError`.
:::

## Practice

:::{tip} Try it yourself
Ask the user for two numbers and print their sum, difference, product, and whether the first is greater than the second.
:::
