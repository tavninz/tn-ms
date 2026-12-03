# Object-Oriented Programming

OOP organizes code around objects that combine data (attributes) and behavior (methods).

## Classes and objects

```python
class Dog:
    def __init__(self, name: str):
        self.name = name

    def speak(self) -> str:
        return f"{self.name} says woof!"

dog = Dog("Milo")
print(dog.speak())
```

## Instance vs class attributes

```python
class Counter:
    total = 0  # class attribute

    def __init__(self):
        Counter.total += 1
```

## Inheritance

```python
class Animal:
    def __init__(self, name: str):
        self.name = name

    def speak(self) -> str:
        return "..."

class Cat(Animal):
    def speak(self) -> str:
        return f"{self.name} says meow!"

print(Cat("Luna").speak())
```

## Dataclasses

```python
from dataclasses import dataclass

@dataclass
class User:
    name: str
    age: int
    active: bool = True

u = User("Alice", 25)
print(u)
```

## Encapsulation conventions

- `_name`: internal use (convention).
- `__name`: name mangling for class-private attributes.
- Use properties for controlled access.

```python
class Account:
    def __init__(self, balance: float):
        self._balance = balance

    @property
    def balance(self) -> float:
        return self._balance
```

:::{note}
Prefer composition over inheritance when it makes the design simpler.
:::

## Practice

:::{tip} Try it yourself
Create a `BankAccount` class with deposit/withdraw methods and a property for balance; test invalid withdrawals.
:::
