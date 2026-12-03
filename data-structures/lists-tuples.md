# Lists and Tuples

Lists and tuples store ordered collections. Lists are mutable; tuples are immutable.

## Lists

```python
fruits = ["apple", "banana", "cherry"]
fruits.append("orange")
fruits[1] = "blueberry"
print(fruits)  # ['apple', 'blueberry', 'cherry', 'orange']
```

Common operations:

```python
nums = [3, 1, 4, 1, 5]
nums.sort()
nums.remove(1)      # removes first 1
last = nums.pop()   # removes and returns last
print(len(nums))
print(4 in nums)
```

Slicing:

```python
letters = ["a", "b", "c", "d", "e"]
print(letters[1:4])   # ['b', 'c', 'd']
print(letters[:3])    # ['a', 'b', 'c']
print(letters[::-1])  # reversed copy
```

## Tuples

```python
point = (10, 20)
x, y = point
print(x, y)
```

Tuples are useful for fixed data:

```python
RGB_RED = (255, 0, 0)
```

:::{warning}
A single-element tuple needs a comma: `t = (1,)`, not `(1)`.
:::

## When to use which

- **List**: collection changes over time.
- **Tuple**: fixed structure, can be used as dict keys (if elements are hashable).

## Practice

:::{tip} Try it yourself
Create a list of 5 numbers, print the max/min/sorted list, then store coordinates as a tuple and unpack them.
:::
