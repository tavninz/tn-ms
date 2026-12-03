# Getting Started

This page helps you install Python, run your first program, and understand the basic workflow.

## Install Python

- **macOS**: `brew install python` or download from [python.org](https://www.python.org/downloads/).
- **Windows**: download installer from python.org and check "Add Python to PATH".
- **Linux**: use your package manager, e.g. `sudo apt install python3`.

Verify installation:

```bash
python3 --version
```

## Run Python

### Interactive REPL

```bash
python3
```

```python
>>> 2 + 3
5
>>> print("Hello, Python!")
Hello, Python!
```

### Run a script

Create `hello.py`:

```python
print("Hello from a Python file!")
```

Run it:

```bash
python3 hello.py
```

## Python style basics

- Use **4 spaces** for indentation.
- Prefer clear variable names: `total_price` over `tp`.
- Write comments for *why*, not obvious *what*.

```python
# Good: explains intent
# Apply discount for orders over $100
if total > 100:
    total *= 0.9
```

:::{note}
Python uses indentation to define code blocks, not braces `{}`.
:::

## Practice

:::{tip} Try it yourself
Create a file named `practice.py`, print your name and today's goal, then run it from the terminal.
:::
