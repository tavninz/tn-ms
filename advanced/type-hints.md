# Type Hints

Type hints document expected types and enable better tooling (autocomplete, static analysis, refactoring).

## Basic annotations

```python
def greet(name: str) -> str:
    return f"Hello, {name}"

age: int = 25
pi: float = 3.14159
```

## Collections

```python
from typing import Optional

def average(values: list[float]) -> float:
    return sum(values) / len(values)

def find_user(user_id: int) -> Optional[dict[str, str]]:
    return None
```

Modern Python (3.10+) also supports `|` unions:

```python
def parse_id(value: str | int) -> int:
    return int(value)
```

## Dataclasses and TypedDict

```python
from dataclasses import dataclass
from typing import TypedDict

@dataclass
class Point:
    x: float
    y: float

class UserDict(TypedDict):
    name: str
    age: int
```

## Static checking

Type hints are not enforced at runtime by default. Use tools like:

- `mypy`
- `pyright`
- editor integrations (Pylance, etc.)

```bash
pip install mypy
mypy your_script.py
```

:::{tip}
Add type hints gradually. Start at public function boundaries and data models.
:::

## Practice

:::{tip} Try it yourself
Add type hints to 3 functions and run `mypy` or `pyright` on them.
:::
