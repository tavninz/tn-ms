# Variables and Data Types

Variables are names that refer to values. Python is dynamically typed: you don't declare types explicitly, but values still have types.

## Assigning variables

```python
name = "Alice"
age = 25
height = 1.68
is_student = True
```

## Core data types

| Type | Example | Description |
|---|---|---|
| `int` | `42` | Integer numbers |
| `float` | `3.14` | Decimal numbers |
| `str` | `"hello"` | Text |
| `bool` | `True` / `False` | Boolean values |
| `NoneType` | `None` | Absence of a value |

Check a type with `type()`:

```python
print(type(42))      # <class 'int'>
print(type(3.14))    # <class 'float'>
print(type("hi"))    # <class 'str'>
```

## Type conversion

```python
x = "10"
y = int(x)       # 10
z = float(x)     # 10.0
s = str(123)     # "123"
```

:::{warning}
Invalid conversions raise errors:

```python
int("hello")  # ValueError
```
:::

## Multiple assignment

```python
a, b, c = 1, 2, 3
x = y = z = 0
```

## Naming rules

- Must start with a letter or underscore.
- Can contain letters, numbers, underscores.
- Case-sensitive: `age` and `Age` are different.
- Avoid Python keywords like `class`, `for`, `def`.

```python
user_name = "tnms"   # good
2name = "bad"        # SyntaxError
```

## Practice

:::{tip} Try it yourself
Create variables for a product name, price, quantity, and in-stock flag. Print a summary line and the type of each variable.
:::
