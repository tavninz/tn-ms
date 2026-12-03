# Strings

Strings are immutable sequences of Unicode characters.

## Creating strings

```python
s1 = 'Hello'
s2 = "World"
multi = """Line 1
Line 2"""
```

## Formatting

```python
name = "Alice"
age = 25
print(f"{name} is {age} years old")  # f-string (preferred)
print("{} is {}".format(name, age))
```

## Common methods

```python
text = "  Hello, Python!  "
print(text.strip())
print(text.lower())
print(text.replace("Python", "World"))
print("a,b,c".split(","))
print("-".join(["2026", "12", "03"]))
```

## Slicing and indexing

```python
s = "Python"
print(s[0])     # P
print(s[-1])    # n
print(s[0:2])   # Py
print(s[::-1])  # nohtyP
```

## Useful checks

```python
print("py" in "python")    # True
print("123".isdigit())     # True
print("hello".isalpha())   # True
```

:::{note}
Since strings are immutable, methods like `replace()` return a new string — they don't modify the original.
:::

## Practice

:::{tip} Try it yourself
Take a sentence, print it uppercased, count words, and replace one word using string methods.
:::
