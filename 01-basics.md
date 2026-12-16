# Python Basics

My notes from Kaggle Learn: Python, written in my own words.

## 1. Data types

A **variable** is a name that stores a value. Every value has a **data type**
that defines what kind of data it is and what we can do with it.

| Type | Meaning | Examples |
|------|---------|----------|
| `int` | Whole number | `age = 19`, `level = 1`, `total = 0`, `students_count = 38` |
| `float` | Real (decimal) number | `average = 15.20` |
| `str` | Text (string of characters) | `first_name = "Fatma"`, `city = "Kairouan"` |
| `bool` | Logical value: `True` or `False` | `test = True`, `ok = False` |

```python
age = 19
average = 15.20
first_name = "Fatma"
is_student = True

print(type(age))  # <class 'int'>
```

Choosing the right type helps me store data correctly and solve problems step by step.

## 2. Lists, tuples, dicts

### `list`
An ordered collection of values, usually related to each other.
It is **mutable**: I can add, remove or change items.

```python
colors = ["blue", "red", "green"]
colors.append("yellow")   # add
colors.remove("red")      # remove
colors[0] = "black"       # change
```

### `tuple`
Like a list, but **immutable**: it cannot be changed after creation.
I use it for fixed values.

```python
point = (10, 20)
```

### `dict`
A collection of **key: value** pairs, like a register.
I use it to describe one thing with several properties.

```python
student = {
    "name": "Fatma",
    "city": "Sousse",
    "age": 19
}
print(student["name"])  # Fatma
```

| Type | Syntax | Changeable? | Use when |
|------|--------|-------------|----------|
| `list` | `[ ]` | Yes | Ordered items that change |
| `tuple` | `( )` | No | Fixed values |
| `dict` | `{ }` | Yes | Data with named keys |

## 3. `for` loop

A `for` loop repeats a block of code a **known number of times**.
If I don't know how many times to repeat, I use `while` instead.

Without a loop, I would repeat the same line again and again:

```python
print("hello")
print("hello")
print("hello")
```

With a loop, the code is shorter and easier to change:

```python
for i in range(5):
    print("hello")   # prints 5 times
```

Squares of the numbers from 1 to 5:

```python
for i in range(1, 6):
    print(i * i)
# 1 4 9 16 25
```

Note: `range(5)` gives `0, 1, 2, 3, 4`, and `range(1, 6)` gives `1, 2, 3, 4, 5`
(the last number is not included).

## 4. Conditions: `if`, `elif`, `else`

- `if`: runs a block only when a condition is true.
- `elif` (else if): checks another condition when the previous ones are false.
- `else`: runs when none of the conditions is true.

Example: a game forbidden for children under 10.

```python
age = 8
if age < 10:
    print("Sorry, it is dangerous to play this game")
else:
    print("You can play")
```

Example: student marks.

```python
note = 14
if note < 10:
    print("Redoublant")
elif note <= 15:
    print("Mention bien")
else:
    print("Mention très bien")
```

### `match / case` (Python 3.10+)
Python has no `switch`, but `match / case` works in a similar way:
I compare **one variable** with several **fixed values**
without rewriting the variable each time.

```python
day = 3
match day:
    case 1:
        print("Monday")
    case 2:
        print("Tuesday")
    case 3:
        print("Wednesday")
    case _:
        print("Other day")
```

For ranges (like marks), I use `if / elif / else`.

## Next

- [ ] Functions (`def` and `return`)
- [ ] `while` loop
- [ ] List comprehension
- [ ] Error handling (`try / except`)
