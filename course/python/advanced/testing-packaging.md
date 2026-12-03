# Testing and Packaging

Testing ensures your code behaves as expected. Packaging makes it distributable.

## Testing with `pytest`

Install:

```bash
pip install pytest
```

`test_math_utils.py`:

```python
def add(a, b):
    return a + b

def test_add():
    assert add(2, 3) == 5
```

Run:

```bash
pytest -q
```

## Basic test patterns

- **Arrange**: set up inputs
- **Act**: call the code
- **Assert**: verify result

```python
def test_upper():
    text = "python"
    result = text.upper()
    assert result == "PYTHON"
```

## Virtual environments

```bash
python3 -m venv .venv
source .venv/bin/activate  # macOS/Linux
pip install -r requirements.txt
```

## Packaging basics

Modern Python packaging uses `pyproject.toml`:

```toml
[project]
name = "my-package"
version = "0.1.0"
description = "Example package"
requires-python = ">=3.10"

[build-system]
requires = ["setuptools>=61"]
build-backend = "setuptools.build_meta"
```

Build and install locally:

```bash
pip install -e .
```

:::{tip}
Add tests early. Small tests around core logic save time as the project grows.
:::

## Practice

:::{tip} Try it yourself
Create a small function, write a `pytest` test for it, and run `pytest -q`.
:::
