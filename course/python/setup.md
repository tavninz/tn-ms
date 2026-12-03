# Setup

You need Python 3 and a code editor. This page covers quick setup for local development and how to run examples from this guide.

## Option A: Local Python (recommended)

### 1. Install Python

- **macOS**: install from [python.org](https://www.python.org/downloads/) or use Homebrew: `brew install python`
- **Windows**: install from [python.org](https://www.python.org/downloads/) and check **"Add Python to PATH"**
- **Linux**: use your package manager, e.g. `sudo apt install python3 python3-pip`

Verify:

```bash
python3 --version
```

Python 3.10+ is recommended.

### 2. Choose an editor

- [VS Code](https://code.visualstudio.com/) with the Python extension — good all-around choice.
- [PyCharm Community](https://www.jetbrains.com/pycharm/) — full-featured Python IDE.
- Any text editor + terminal works fine for learning.

### 3. Run code

Interactive REPL:

```bash
python3
```

Run a file:

```bash
python3 hello.py
```

## Option B: Browser-based (no install)

If you can't install Python locally, you can run examples in:
- [Google Colab](https://colab.research.google.com/) — notebook environment, free with a Google account.
- [Python.org online shell](https://www.python.org/shell/) — simple REPL for quick tests.

:::{note}
Some examples involving files, packages, or multiprocessing behave differently in browser environments. For the full learning path, a local Python install is best.
:::

## Virtual environments (recommended from Intermediate onward)

Create an isolated environment for a project:

```bash
python3 -m venv .venv
source .venv/bin/activate   # macOS/Linux
# .venv\Scripts\activate    # Windows
pip install --upgrade pip
```

Deactivate when done:

```bash
deactivate
```

## Running this documentation site locally

This site is built with MyST Markdown.

```bash
npm install -g mystmd
myst start
```

To build static HTML:

```bash
myst build --html
```

## When something goes wrong

| Problem | What to do |
|---|---|
| `python3: command not found` | Install Python or check PATH; on Windows try `python` instead of `python3`. |
| `ModuleNotFoundError` | Install the package with `pip install <name>` in the active environment. |
| Indentation errors | Python uses 4 spaces for blocks; avoid mixing tabs and spaces. |
| Code runs but gives wrong result | Add `print()` checks, simplify the input, trace line by line. |
| `SyntaxError` | Check quotes, colons, parentheses, and indentation near the reported line. |

Ready? Go to [Getting Started](basics/getting-started.ipynb).
