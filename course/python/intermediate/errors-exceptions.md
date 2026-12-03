# Errors and Exceptions

Exceptions signal that something went wrong at runtime. Handling them properly makes programs robust.

## Common exceptions

- `ValueError` - wrong value/type of value
- `TypeError` - wrong type operation
- `KeyError` - missing dict key
- `IndexError` - index out of range
- `FileNotFoundError` - file missing

## `try` / `except`

```python
try:
    value = int("abc")
except ValueError:
    print("That wasn't a number")
```

Multiple exceptions:

```python
try:
    result = 10 / 0
except ZeroDivisionError as e:
    print("Cannot divide by zero")
except Exception as e:
    print(f"Unexpected error: {e}")
```

## `else` and `finally`

```python
try:
    f = open("data.txt", "r", encoding="utf-8")
except FileNotFoundError:
    print("Missing file")
else:
    print(f.read())
    f.close()
finally:
    print("Done")
```

## Raising exceptions

```python
def set_age(age: int):
    if age < 0:
        raise ValueError("Age cannot be negative")
    return age
```

## Custom exceptions

```python
class ConfigError(Exception):
    pass

raise ConfigError("Missing API key")
```

:::{tip}
Catch specific exceptions. Avoid bare `except:` unless you re-raise or have a very good reason.
:::

## Practice

:::{tip} Try it yourself
Write a function that converts input to int and handles `ValueError` with a friendly message.
:::
