# Decorators

Decorators wrap functions or classes to modify their behavior without changing their source code.

## Basic decorator

```python
def log_call(func):
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        result = func(*args, **kwargs)
        print(f"Finished {func.__name__}")
        return result
    return wrapper

@log_call
def greet(name):
    return f"Hello, {name}"

print(greet("Alice"))
```

## Preserving metadata with `functools.wraps`

```python
from functools import wraps

def log_call(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        return func(*args, **kwargs)
    return wrapper
```

## Decorators with arguments

```python
from functools import wraps

def repeat(times):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            result = None
            for _ in range(times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(3)
def say_hi():
    print("Hi")
```

## Common uses

- Logging and timing
- Access control/authentication
- Caching (`functools.lru_cache`)
- Validation

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib(n):
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)
```

:::{tip}
Use `@wraps` in custom decorators so function name, docstring, and metadata are preserved.
:::

## Practice

:::{tip} Try it yourself
Write a `timer` decorator that prints how long a function takes to run.
:::
