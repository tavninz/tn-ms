# Control Flow

Control flow determines which code runs based on conditions and repetition.

## `if`, `elif`, `else`

```python
score = 85

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "Needs improvement"

print(grade)
```

## `for` loops

Iterate over sequences:

```python
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print(fruit)
```

Use `range()` for numeric loops:

```python
for i in range(5):
    print(i)  # 0..4
```

## `while` loops

```python
count = 3
while count > 0:
    print(count)
    count -= 1
print("Go!")
```

## `break` and `continue`

```python
for n in range(10):
    if n == 3:
        continue  # skip 3
    if n == 7:
        break     # stop at 7
    print(n)
```

## `match` statement (Python 3.10+)

```python
status = 404

match status:
    case 200:
        print("OK")
    case 404:
        print("Not Found")
    case _:
        print("Other status")
```

:::{note}
Keep conditions readable. If a condition is complex, extract it into a well-named variable or function.
:::

## Practice

:::{tip} Try it yourself
Write a program that classifies a score (0-100) into grades A/B/C/D/F using `if/elif/else`.
:::
