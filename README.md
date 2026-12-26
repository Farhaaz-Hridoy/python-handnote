# Python Handnote: Beginner to Advanced

Dec 27, 2026 · @Hridoy

## 1. Start here

You can learn Python from zero with this note if you type every example yourself and finish the practice tasks. No earlier programming knowledge is needed.

**How to study each chapter**

1. Read the short explanation.
2. Type the code (do not copy and paste) and run it.
3. Change something and see what happens.
4. Do the practice tasks before checking the solutions in chapter 11.

**Set up in 5 minutes**

1. Download the latest Python 3 from [python.org](https://www.python.org/downloads/). On Windows, tick **Add python.exe to PATH** during installation.
2. Install [Visual Studio Code](https://code.visualstudio.com/) and its Python extension.
3. Create a file named `hello.py`, write the line below, and save.

```python
print("Hello, World!")
```

Run it in the terminal with `python hello.py` (on Mac or Linux, use `python3 hello.py`).

## 2. Basics

A program stores values, works on them, and shows results.

### Variables and comments

A variable is a name for a value. Python finds the type by itself. A line starting with `#` is a comment, which Python ignores.

```python
name = "Rahim"      # str: text
age = 25            # int: whole number
price = 99.50       # float: decimal number
is_active = True    # bool: True or False
nothing = None      # None: no value yet

print(type(price))  # <class 'float'>
```

Name rules: use letters, numbers and `_`; do not start with a number; `Age` and `age` are different. Use `snake_case`, such as `total_price`.

### Operators

| Operator | Meaning | Example | Result |
| --- | --- | --- | --- |
| `+ - *` | add, subtract, multiply | `4 * 3` | `12` |
| `/` | divide | `7 / 2` | `3.5` |
| `//` | floor division | `7 // 2` | `3` |
| `%` | remainder | `7 % 2` | `1` |
| `**` | power | `2 ** 5` | `32` |
| `== != > < >= <=` | compare | `5 != 3` | `True` |
| `and or not` | logic | `5 > 3 and 2 > 4` | `False` |

`x += 5` is short for `x = x + 5`.

### Input and type conversion

`input()` always gives text, so convert it before doing maths.

```python
name = input("Your name: ")
qty = int(input("Quantity: "))
rate = float(input("Price: "))
print(f"{name}, your total is {qty * rate:,.2f} taka")
```

An f-string (`f"..."`) puts values inside text. `:,.2f` means commas and 2 decimal places.

### Strings

```python
s = "Python"
print(s[0])              # P  (counting starts at 0)
print(s[-1])             # n  (last letter)
print(s[0:3])            # Pyt (start included, end excluded)
print(s[::-1])           # nohtyP (reversed)
print(len(s))            # 6
print(s.upper())         # PYTHON
print("  hi  ".strip())  # hi
print("a,b,c".split(","))        # ['a', 'b', 'c']
print("-".join(["a", "b"]))      # a-b
print("cat".replace("c", "b"))   # bat
```

Strings cannot be changed in place. Methods return a new string.

### Practice

1. Take length and width as input and print the area of a rectangle.
2. Convert a temperature from Celsius to Fahrenheit (`F = C * 9/5 + 32`).

## 3. Conditions and loops

Conditions let a program choose; loops let it repeat. Python uses **indentation** (4 spaces) to show which lines belong together.

### if, elif, else

```python
marks = 72

if marks >= 80:
    grade = "A+"
elif marks >= 70:
    grade = "A"
elif marks >= 60:
    grade = "A-"
else:
    grade = "Keep trying"

print(grade)   # A
status = "pass" if marks >= 33 else "fail"   # one-line form
```

These count as false: `False`, `None`, `0`, `""`, `[]`, `{}`. Almost everything else counts as true.

### match (Python 3.10 and later)

```python
command = "start"
match command:
    case "start":
        print("Starting")
    case "stop" | "quit":
        print("Stopping")
    case _:
        print("Unknown")
```

### for and while

Use `for` to go through items. Use `while` to repeat as long as a condition is true.

```python
for i in range(1, 6):        # 1 2 3 4 5
    print(i)

fruits = ["mango", "banana"]
for number, fruit in enumerate(fruits, start=1):
    print(number, fruit)

count = 3
while count > 0:
    print(count)
    count -= 1
```

`break` leaves the loop. `continue` skips to the next round.

```python
for n in range(1, 10):
    if n == 3:
        continue     # skip 3
    if n == 6:
        break        # stop at 6
    print(n)         # 1 2 4 5
```

### Practice

3. Print the multiplication table of any number.
4. Print numbers 1 to 30. For multiples of 3 print `Fizz`, of 5 print `Buzz`, of both print `FizzBuzz`.

## 4. Data structures

Python has four main containers. Choosing the right one makes code simple and fast.

| Type | Written as | Ordered | Can change | Duplicates | Use it for |
| --- | --- | --- | --- | --- | --- |
| list | `[1, 2]` | Yes | Yes | Yes | a collection that grows or changes |
| tuple | `(1, 2)` | Yes | No | Yes | fixed data, such as a location |
| set | `{1, 2}` | No | Yes | No | unique values, fast lookup |
| dict | `{"a": 1}` | Yes (insertion) | Yes | Keys no | name and value pairs |

### List

```python
nums = [5, 2, 9]
nums.append(7)        # [5, 2, 9, 7]
nums.insert(0, 1)     # [1, 5, 2, 9, 7]
nums.remove(9)        # [1, 5, 2, 7]
last = nums.pop()     # last = 7, nums = [1, 5, 2]
nums.sort()           # [1, 2, 5]
print(sum(nums), max(nums), len(nums))   # 8 5 3
```

**Common trap:** `b = a` does not copy a list; both names point to the same list. Use `b = a.copy()`.

### Tuple and set

```python
point = (23.81, 90.41)
lat, lon = point                 # unpacking

a = {1, 2, 3}
b = {3, 4}
print(a | b)   # {1, 2, 3, 4}   union
print(a & b)   # {3}            common
print(a - b)   # {1, 2}         difference
```

An empty set is `set()`; `{}` is an empty dict.

### Dictionary

```python
stock = {"bucket": 120, "mug": 300}
stock["jug"] = 80                # add
stock["mug"] -= 50               # update
print(stock.get("chair", 0))     # 0, no error
for item, qty in stock.items():
    print(item, qty)
```

### Comprehensions

A comprehension builds a container in one readable line.

```python
squares = [n * n for n in range(1, 6)]             # [1, 4, 9, 16, 25]
evens = [n for n in range(10) if n % 2 == 0]       # [0, 2, 4, 6, 8]
lengths = {w: len(w) for w in ["tea", "rice"]}     # {'tea': 3, 'rice': 4}
```

### Practice

5. From `[4, 8, 4, 1, 8]`, make a sorted list without duplicates.
6. Count how many times each word appears in a sentence, using a dict.

## 5. Functions and modules

A function is a named block of code that you write once and use many times.

```python
def total_price(qty, rate, discount=0):
    """Return the price after a percentage discount."""
    amount = qty * rate
    return amount - amount * discount / 100

print(total_price(10, 50))                 # 500.0
print(total_price(10, 50, discount=10))    # 450.0
```

`return` sends a value back. A function without `return` gives `None`.

### Flexible arguments

```python
def show(*args, **kwargs):
    print(args)      # tuple of positional values
    print(kwargs)    # dict of named values

show(1, 2, city="Dhaka")
# (1, 2)
# {'city': 'Dhaka'}
```

### Scope

A variable made inside a function exists only there. Prefer passing values in and returning results over using `global`.

**Common trap:** never use a list as a default value, because it is shared between calls.

```python
def add_item(item, basket=None):
    if basket is None:
        basket = []
    basket.append(item)
    return basket
```

### Lambda, sorted, map, filter

```python
people = [("Karim", 30), ("Mina", 22)]
print(sorted(people, key=lambda p: p[1]))   # [('Mina', 22), ('Karim', 30)]
print(list(map(str.upper, ["a", "b"])))     # ['A', 'B']
print(list(filter(lambda n: n > 2, [1, 2, 3, 4])))   # [3, 4]
```

### Recursion

A recursive function calls itself and must have a stopping condition.

```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

print(factorial(5))   # 120
```

### Modules

A module is a `.py` file whose code you can reuse.

```python
# file: mytools.py
def greet(name):
    return f"Hello, {name}"

if __name__ == "__main__":
    print(greet("test"))   # runs only when this file is run directly
```

```python
# file: main.py (same folder)
import math
from mytools import greet

print(math.sqrt(16))   # 4.0
print(greet("Mina"))
```

### Practice

7. Write `is_prime(n)` that returns `True` for prime numbers.
8. Write a function that accepts any number of values and returns their average.

## 6. Files and errors

Files keep data after the program ends, and error handling stops one bad input from crashing it.

### Read and write text

```python
with open("notes.txt", "w", encoding="utf-8") as f:
    f.write("first line\n")

with open("notes.txt", "a", encoding="utf-8") as f:
    f.write("second line\n")

with open("notes.txt", encoding="utf-8") as f:
    for line in f:
        print(line.strip())
```

Modes: `r` read, `w` overwrite, `a` add to the end. `with` closes the file automatically.

### CSV and JSON

```python
import csv, json

with open("sales.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)
    writer.writerow(["item", "qty"])
    writer.writerow(["mug", 40])

with open("sales.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        print(row["item"], int(row["qty"]))

data = {"name": "Mina", "skills": ["Python"]}
with open("data.json", "w", encoding="utf-8") as f:
    json.dump(data, f, indent=2)
```

### Errors

```python
try:
    n = int(input("Enter a number: "))
    result = 100 / n
except ValueError:
    print("That is not a number.")
except ZeroDivisionError:
    print("Zero is not allowed.")
else:
    print(result)           # runs if there was no error
finally:
    print("Done")           # always runs
```

Raise your own error when data is wrong:

```python
def set_age(age):
    if age < 0:
        raise ValueError("Age cannot be negative")
    return age
```

Catch specific errors. A bare `except:` hides real bugs.

| Error | Usual cause |
| --- | --- |
| `SyntaxError` | missing colon, bracket or quote |
| `IndentationError` | wrong spacing |
| `NameError` | misspelled or undefined name |
| `TypeError` | wrong type, such as `"5" + 5` |
| `IndexError` | list position does not exist |
| `KeyError` | dictionary key does not exist |

Read an error message from the **bottom**: the last line says what went wrong, and the lines above say where.

### Practice

9. Ask for a number again and again until the user types a valid one.

## 7. Object-oriented programming

A **class** is a design, and an **object** is a thing made from that design. An object keeps data (attributes) and actions (methods) together.

```python
class Account:
    bank = "City Bank"                 # class attribute: shared by all

    def __init__(self, owner, balance=0):
        self.owner = owner             # instance attributes
        self._balance = balance        # _ means: internal use

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("Amount must be positive")
        self._balance += amount

    @property
    def balance(self):                 # read like an attribute
        return self._balance

    def __str__(self):                 # used by print()
        return f"{self.owner}: {self._balance}"

acc = Account("Mina", 500)
acc.deposit(200)
print(acc.balance)   # 700
print(acc)           # Mina: 700
```

`self` means the current object. `__init__` runs when the object is created.

### Inheritance and polymorphism

A child class reuses its parent and can change its behaviour.

```python
class SavingsAccount(Account):
    def __init__(self, owner, balance=0, rate=5):
        super().__init__(owner, balance)
        self.rate = rate

    def add_interest(self):
        self.deposit(self.balance * self.rate / 100)

    def __str__(self):
        return "Savings - " + super().__str__()

for a in [Account("Rahim", 100), SavingsAccount("Mina", 1000)]:
    print(a)     # each object uses its own __str__
```

### Class methods, static methods, dataclasses

```python
from dataclasses import dataclass

@dataclass
class Product:
    name: str
    price: float

    @classmethod
    def from_text(cls, text):          # another way to create
        name, price = text.split(":")
        return cls(name, float(price))

    @staticmethod
    def is_valid_price(price):         # needs no object
        return price > 0

p = Product.from_text("mug:45")
print(p)   # Product(name='mug', price=45.0)
```

`@dataclass` writes `__init__`, printing and comparison for you.

### Practice

10. Make a `Rectangle` class with `area()` and `perimeter()` methods.

## 8. Advanced Python

These tools make code shorter, faster and easier to maintain. Learn them after chapters 1 to 7 feel comfortable.

### Iterators and generators

A generator produces one value at a time with `yield`, so it uses very little memory.

```python
def countdown(n):
    while n > 0:
        yield n
        n -= 1

for x in countdown(3):
    print(x)          # 3 2 1

total = sum(n * n for n in range(1_000_000))   # generator expression

it = iter([10, 20])
print(next(it), next(it))   # 10 20
```

### Decorators

A decorator adds behaviour to a function without changing its code.

```python
import time
from functools import wraps

def timer(func):
    @wraps(func)                     # keeps the original name
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        print(f"{func.__name__}: {time.perf_counter() - start:.4f}s")
        return result
    return wrapper

@timer
def slow_add(a, b):
    time.sleep(0.5)
    return a + b

print(slow_add(2, 3))
```

### Context managers

They set something up and always clean it up, even after an error.

```python
from contextlib import contextmanager

@contextmanager
def section(title):
    print(f"--- {title} ---")
    try:
        yield
    finally:
        print("--- end ---")

with section("Report"):
    print("working")
```

### Type hints

Hints document the expected types. Python does not enforce them; tools such as `mypy` check them.

```python
def find_price(name: str, prices: dict[str, float]) -> float | None:
    return prices.get(name)
```

### Doing many things at once

| Your task | Example | Use |
| --- | --- | --- |
| Many waiting tasks, with async libraries | hundreds of web requests | `asyncio` |
| Some waiting tasks, with normal libraries | downloading files | threads |
| Heavy calculation | image processing | processes |

```python
import asyncio

async def fetch(name, seconds):
    await asyncio.sleep(seconds)     # stands for a network call
    return f"{name} done"

async def main():
    results = await asyncio.gather(fetch("A", 1), fetch("B", 1))
    print(results)                   # takes about 1s, not 2s

asyncio.run(main())
```

```python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

def square(n):
    return n * n

if __name__ == "__main__":           # required for processes on Windows and Mac
    with ThreadPoolExecutor() as pool:
        print(list(pool.map(square, [1, 2, 3])))   # [1, 4, 9]
    with ProcessPoolExecutor() as pool:
        print(list(pool.map(square, [1, 2, 3])))   # [1, 4, 9]
```

### Writing fast code

- Use a set or dict for repeated lookups instead of searching a list.
- Build long strings with `"".join(parts)`.
- Measure first with `timeit` or `cProfile`, then improve the slow part.

### Practice

11. Write a generator that gives the first `n` Fibonacci numbers.
12. Write a decorator that prints a function’s arguments before running it.

## 9. Professional tools and libraries

Professionals keep each project separate, test their code and reuse good libraries.

### Virtual environment and pip

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Mac or Linux:
source .venv/bin/activate

pip install requests pytest
pip freeze > requirements.txt
```

### Testing

Save as `test_math.py`, then run `pytest`.

```python
def add(a, b):
    return a + b

def test_add():
    assert add(2, 3) == 5
    assert add(-1, 1) == 0
```

### Useful built-in modules

| Module | Used for |
| --- | --- |
| `pathlib` | files and folders |
| `datetime` | dates and times |
| `collections` | `Counter`, `defaultdict`, `deque` |
| `itertools` | combinations and efficient loops |
| `re` | pattern search in text |
| `sqlite3` | a small database |
| `logging` | recording what a program does |

```python
from collections import Counter
from datetime import date, timedelta
import re, sqlite3

print(Counter("banana").most_common(1))          # [('a', 3)]
print(date.today() + timedelta(days=30))
print(re.findall(r"\d+", "Order 45, qty 12"))    # ['45', '12']

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE item (name TEXT, qty INTEGER)")
db.execute("INSERT INTO item VALUES (?, ?)", ("mug", 40))
print(db.execute("SELECT * FROM item").fetchall())   # [('mug', 40)]
db.close()
```

Always pass values with `?`. Joining user text into SQL allows SQL injection attacks.

### Choose your path

| Goal | Learn |
| --- | --- |
| Web apps and APIs | FastAPI, Django or Flask |
| Data analysis | pandas, NumPy, Matplotlib |
| Automation | requests, openpyxl, Playwright |
| AI and machine learning | scikit-learn, then PyTorch |
| Business software (ERP) | Frappe framework, which ERPNext is built on |

### Good habits

- Follow [PEP 8](https://peps.python.org/pep-0008/), the official style guide.
- Use clear names and small functions.
- Save your work with Git.
- Keep passwords and API keys out of your code.

## 10. Projects, roadmap and cheat sheet

You learn programming by building. Make these projects in order.

| Level | Project | What it teaches |
| --- | --- | --- |
| Beginner | Calculator | input, conditions, functions |
| Beginner | Number guessing game | loops, random numbers |
| Middle | To-do list saved to a file | lists, JSON, errors |
| Middle | Stock and sales tracker | classes, CSV or SQLite |
| Advanced | Excel sales report maker | pandas, automation |
| Advanced | Inventory API | FastAPI, database, tests |

### Sample project: number guessing game

```python
import random

secret = random.randint(1, 100)
tries = 0

while True:
    try:
        guess = int(input("Guess (1-100): "))
    except ValueError:
        print("Type a number.")
        continue
    tries += 1
    if guess < secret:
        print("Too low")
    elif guess > secret:
        print("Too high")
    else:
        print(f"Correct in {tries} tries!")
        break
```

### 12-week roadmap (about 1 hour a day)

| Weeks | Study | Build |
| --- | --- | --- |
| 1–2 | Chapters 1–3 | Calculator, guessing game |
| 3–4 | Chapters 4–5 | To-do list |
| 5–6 | Chapters 6–7 | Stock tracker |
| 7–8 | Chapter 8 | Improve earlier projects |
| 9–12 | Chapter 9 and one path | One advanced project |

### One-page cheat sheet

| Need | Code |
| --- | --- |
| Print with a value | `print(f"Total: {x}")` |
| Number input | `n = int(input())` |
| Loop n times | `for i in range(n):` |
| Index and item | `for i, v in enumerate(items):` |
| Two lists together | `for a, b in zip(x, y):` |
| Sort descending | `sorted(items, reverse=True)` |
| Filter a list | `[x for x in items if x > 0]` |
| Safe dict read | `d.get(key, default)` |
| Swap | `a, b = b, a` |
| Open a file | `with open(path, encoding="utf-8") as f:` |
| Handle an error | `try:` ... `except ValueError:` |
| Get help | `help(str)`, `dir(list)` |

The [official Python tutorial](https://docs.python.org/3/tutorial/) is the best next reference.

## 11. Practice solutions

Try each task yourself first. Your answer can differ and still be correct.

```python
# 1. Rectangle area
length = float(input("Length: "))
width = float(input("Width: "))
print(length * width)

# 2. Celsius to Fahrenheit
c = float(input("Celsius: "))
print(c * 9 / 5 + 32)

# 3. Multiplication table
n = int(input("Number: "))
for i in range(1, 11):
    print(f"{n} x {i} = {n * i}")

# 4. FizzBuzz
for i in range(1, 31):
    if i % 15 == 0:
        print("FizzBuzz")
    elif i % 3 == 0:
        print("Fizz")
    elif i % 5 == 0:
        print("Buzz")
    else:
        print(i)

# 5. Unique and sorted
print(sorted(set([4, 8, 4, 1, 8])))     # [1, 4, 8]

# 6. Word count
counts = {}
for word in "to be or not to be".split():
    counts[word] = counts.get(word, 0) + 1
print(counts)

# 7. Prime check
def is_prime(n):
    if n < 2:
        return False
    for d in range(2, int(n ** 0.5) + 1):
        if n % d == 0:
            return False
    return True

# 8. Average
def average(*values):
    return sum(values) / len(values) if values else 0

# 9. Ask until valid
while True:
    try:
        number = float(input("Number: "))
        break
    except ValueError:
        print("Try again.")

# 10. Rectangle class
class Rectangle:
    def __init__(self, length, width):
        self.length = length
        self.width = width

    def area(self):
        return self.length * self.width

    def perimeter(self):
        return 2 * (self.length + self.width)

# 11. Fibonacci generator
def fibonacci(n):
    a, b = 0, 1
    for _ in range(n):
        yield a
        a, b = b, a + b

print(list(fibonacci(7)))     # [0, 1, 1, 2, 3, 5, 8]

# 12. Argument logger
def log_args(func):
    def wrapper(*args, **kwargs):
        print("args:", args, "kwargs:", kwargs)
        return func(*args, **kwargs)
    return wrapper
```
