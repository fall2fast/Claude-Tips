# Python Tips & Snippets

My collection of useful Python patterns and solutions.

## Basic Patterns

### Reading a File
```python
# Simple way
with open('file.txt', 'r') as f:
    content = f.read()

# Line by line
with open('file.txt', 'r') as f:
    for line in f:
        print(line.strip())  # strip() removes newline characters
```

### Writing a File
```python
with open('output.txt', 'w') as f:
    f.write('Hello, World!\n')
    f.write('Second line\n')
```

### List Comprehensions
```python
# Instead of this:
numbers = [1, 2, 3, 4, 5]
squares = []
for n in numbers:
    squares.append(n * n)

# Do this:
squares = [n * n for n in numbers]

# With condition:
even_squares = [n * n for n in numbers if n % 2 == 0]
```

## Useful Built-ins

### Working with Lists
```python
my_list = [3, 1, 4, 1, 5, 9, 2, 6]

len(my_list)        # Length: 8
sum(my_list)        # Sum: 31
max(my_list)        # Maximum: 9
min(my_list)        # Minimum: 1
sorted(my_list)     # Returns sorted copy: [1, 1, 2, 3, 4, 5, 6, 9]
my_list.sort()      # Sorts in place
```

### Working with Strings
```python
text = "Hello, World!"

text.lower()            # "hello, world!"
text.upper()            # "HELLO, WORLD!"
text.replace('o', '0')  # "Hell0, W0rld!"
text.split(',')         # ["Hello", " World!"]
''.join(['a', 'b', 'c'])  # "abc"
```

## Common Patterns

### Dictionary Iteration
```python
person = {'name': 'Alice', 'age': 30, 'city': 'NYC'}

# Get keys
for key in person:
    print(key)

# Get values
for value in person.values():
    print(value)

# Get both
for key, value in person.items():
    print(f"{key}: {value}")
```

### Try/Except (Error Handling)
```python
try:
    number = int(input("Enter a number: "))
    result = 10 / number
    print(f"Result: {result}")
except ValueError:
    print("That's not a valid number!")
except ZeroDivisionError:
    print("Can't divide by zero!")
except Exception as e:
    print(f"Something went wrong: {e}")
```

### Check if File Exists
```python
import os

if os.path.exists('myfile.txt'):
    print("File exists!")
else:
    print("File not found")
```

## Functions

### Basic Structure
```python
def greet(name, greeting="Hello"):
    """
    Greets a person with an optional custom greeting.
    
    Args:
        name: The person's name
        greeting: The greeting to use (default: "Hello")
    
    Returns:
        A greeting string
    """
    return f"{greeting}, {name}!"

# Usage
print(greet("Alice"))           # Hello, Alice!
print(greet("Bob", "Hi"))       # Hi, Bob!
```

### Return Multiple Values
```python
def get_stats(numbers):
    return min(numbers), max(numbers), sum(numbers) / len(numbers)

# Usage
minimum, maximum, average = get_stats([1, 2, 3, 4, 5])
```

## Quick Reference

### String Formatting
```python
name = "Alice"
age = 30

# f-strings (modern way, Python 3.6+)
print(f"My name is {name} and I'm {age} years old")

# .format() method
print("My name is {} and I'm {} years old".format(name, age))
```

### List Operations
```python
my_list = [1, 2, 3]

my_list.append(4)       # Add to end: [1, 2, 3, 4]
my_list.insert(0, 0)    # Insert at position: [0, 1, 2, 3, 4]
my_list.remove(2)       # Remove first 2: [0, 1, 3, 4]
my_list.pop()           # Remove and return last: 4
```

## Things I Keep Forgetting

- **Indentation matters!** Python uses 4 spaces (not tabs)
- **Index starts at 0:** First item is `my_list[0]`
- **Negative indexing:** `my_list[-1]` is the last item
- **Range is exclusive:** `range(5)` gives 0, 1, 2, 3, 4 (not 5!)
- **Use `==` for comparison, `=` for assignment**

## Common Mistakes I Made

### Modifying List While Iterating
❌ **Wrong:**
```python
numbers = [1, 2, 3, 4, 5]
for n in numbers:
    if n % 2 == 0:
        numbers.remove(n)  # Don't do this!
```

✅ **Right:**
```python
numbers = [n for n in numbers if n % 2 != 0]
# Or
numbers = [1, 2, 3, 4, 5]
numbers = [n for n in numbers if n % 2 != 0]
```

### Mutable Default Arguments
❌ **Wrong:**
```python
def add_item(item, my_list=[]):  # Don't do this!
    my_list.append(item)
    return my_list
```

✅ **Right:**
```python
def add_item(item, my_list=None):
    if my_list is None:
        my_list = []
    my_list.append(item)
    return my_list
```

## Useful Modules

### os - Operating System
```python
import os
os.path.exists('file.txt')  # Check if file exists
os.makedirs('new_folder')   # Create directory
os.listdir('.')             # List files in directory
```

### datetime - Dates and Times
```python
from datetime import datetime

now = datetime.now()
print(now.strftime('%Y-%m-%d'))  # 2025-11-01
```

### random - Random Numbers
```python
import random

random.randint(1, 10)           # Random integer between 1 and 10
random.choice(['a', 'b', 'c'])  # Random item from list
random.shuffle(my_list)         # Shuffle list in place
```

---

*Add more as I learn!*
