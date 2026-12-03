# Dictionaries and Sets

Dictionaries map keys to values. Sets store unique, unordered items.

## Dictionaries

```python
user = {
    "name": "Alice",
    "age": 25,
    "role": "developer",
}

print(user["name"])
user["email"] = "alice@example.com"
user["age"] = 26
```

Safe access:

```python
print(user.get("phone"))         # None
print(user.get("phone", "N/A"))   # N/A
```

Iterating:

```python
for key, value in user.items():
    print(key, value)
```

Useful methods:

```python
print(user.keys())
print(user.values())
user.pop("role")
```

## Sets

```python
tags = {"python", "docs", "python"}
print(tags)  # {'python', 'docs'} (unique)
```

Set operations:

```python
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}
print(a | b)  # union: {1,2,3,4,5,6}
print(a & b)  # intersection: {3,4}
print(a - b)  # difference: {1,2}
```

:::{tip}
Use sets for membership tests on large collections — `x in my_set` is typically faster than `x in my_list`.
:::

## Practice

:::{tip} Try it yourself
Build a dictionary for a student record and a set of completed courses; add a course and check membership.
:::
