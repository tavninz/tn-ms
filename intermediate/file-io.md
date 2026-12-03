# File I/O

Python makes reading and writing files straightforward with built-in `open()`.

## Reading a file

```python
with open("notes.txt", "r", encoding="utf-8") as f:
    content = f.read()
    print(content)
```

Read line by line:

```python
with open("notes.txt", "r", encoding="utf-8") as f:
    for line in f:
        print(line.strip())
```

## Writing a file

```python
with open("output.txt", "w", encoding="utf-8") as f:
    f.write("Hello\n")
    f.write("Python\n")
```

Append mode:

```python
with open("output.txt", "a", encoding="utf-8") as f:
    f.write("Another line\n")
```

## Working with JSON

```python
import json

data = {"name": "Alice", "age": 25}

with open("data.json", "w", encoding="utf-8") as f:
    json.dump(data, f, indent=2)

with open("data.json", "r", encoding="utf-8") as f:
    loaded = json.load(f)
    print(loaded["name"])
```

## Paths with `pathlib`

```python
from pathlib import Path

p = Path("data") / "notes.txt"
if p.exists():
    print(p.read_text(encoding="utf-8"))
```

:::{warning}
Always use `with open(...)` so files are closed automatically, even when errors occur.
:::

## Practice

:::{tip} Try it yourself
Write a list of names to a file, read it back, and save/load the same data as JSON.
:::
