# Modules and Packages

Modules help you organize code into reusable files. Packages organize modules into directories.

## Importing modules

```python
import math
print(math.sqrt(16))  # 4.0

from math import pi, ceil
print(pi)
print(ceil(3.2))
```

Alias imports:

```python
import numpy as np  # if installed
```

## Creating your own module

`utils.py`:

```python
def add(a, b):
    return a + b
```

`main.py`:

```python
from utils import add
print(add(2, 3))
```

## Packages

A package is a directory containing modules (and often `__init__.py`):

```text
my_package/
  __init__.py
  math_utils.py
  string_utils.py
```

```python
from my_package.math_utils import add
```

## Standard library highlights

- `pathlib` - file paths
- `datetime` - dates and times
- `json` - JSON data
- `collections` - specialized containers
- `itertools` - iterator tools
- `subprocess` - run external commands

:::{tip}
Prefer the standard library before adding third-party dependencies.
:::

## Practice

:::{tip} Try it yourself
Create a `utils.py` with a function, import it from another file, and also try one standard library module like `datetime`.
:::
