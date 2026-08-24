---
title: "Python for Beginners - Zero to Confident"
slug: "python-for-beginners"
tags: "python, programming-basics, scripting, automation, beginners"
description: "Learn Python from absolute zero - variables, data types, loops, functions, files, APIs, and real projects. No prior experience needed."
primaryKeyword: "python"
---

## Understanding What Python Is and Why You Should Learn It

### Overview and What You Will Learn

* What Python is and where it is used in the real world
* Why Python is considered one of the most beginner-friendly languages
* How Python compares to Bash and why ops engineers use both
* How to install Python and check your version
* How to use the Python interactive shell
* How to write and run your first Python script file

### Why This Matters

Python is the most popular programming language in the world right now. It runs Netflix recommendation engines, Instagram's backend, NASA's data pipelines, and the automation scripts that keep millions of servers healthy. If you are getting into DevOps, cloud engineering, data work, or AI operations, Python is not optional - it is the language the entire ecosystem is built on. The good news is that Python was designed to be readable. It looks almost like plain English, and you can build genuinely useful things within your first week of learning it.

### What Python Is

Python is a general-purpose programming language - it can be used for almost anything. Web development, data analysis, machine learning, automation, scripting, building tools, writing games. Unlike specialised languages that are good at one thing, Python is the Swiss Army knife of programming.

It was created by Guido van Rossum and first released in 1991. The name comes from Monty Python's Flying Circus, the British comedy group - not the snake. Though the snake logo stuck.

What makes Python different from many languages:

* It reads almost like English. `if age > 18:` means exactly what it says.
* You do not declare variable types. Python figures them out automatically.
* There are no curly braces or semicolons to worry about. Indentation structures the code.
* The standard library is enormous. Most things you want to do already have a built-in solution.

### Where Python Is Used

Python is everywhere once you start looking:

* Web development - Django and Flask power millions of websites
* Data science and machine learning - NumPy, Pandas, TensorFlow, PyTorch are all Python
* DevOps and automation - Ansible, Airflow, and most CI/CD tooling is Python
* Cloud infrastructure - AWS Boto3, Google Cloud SDK, Azure SDK are Python-first
* AIOps and SRE - anomaly detection models, alert routing, log analysis pipelines
* Scripting - replacing long Bash scripts with readable, maintainable Python code

### Python vs Bash - A Quick Comparison

If you work on Linux servers, you already know Bash. A common question is whether to write something in Bash or Python. Both are useful and knowing when to reach for each is a real skill.

Bash is better when you are gluing existing command-line tools together - copy files, restart a service, check if a process is running, pipe one command into another.

Python is better when you need to work with data, handle errors properly, call APIs, build something other people will maintain, or do anything that would turn your Bash script into an unreadable tangle of pipes and dollar signs.

| Scenario | Use |
| :--- | :--- |
| Restart nginx if it is down | Bash |
| Parse a JSON API response | Python |
| Copy files to an archive folder | Bash |
| Read a CSV and find anomalies | Python |
| Chain three CLI tools together | Bash |
| Send a formatted Slack alert | Python |

### Installing Python

Python 3 is what you want. Python 2 is obsolete and was retired in 2020.

```bash
## Check if Python is already installed
python3 --version
## Expected: Python 3.10.x or higher

## Install on Ubuntu or Debian
sudo apt update
sudo apt install python3 python3-pip

## Install on macOS using Homebrew
brew install python3

## Windows: download the installer from python.org
## Make sure to check "Add Python to PATH" during installation
```

### The Python Interactive Shell

The interactive shell lets you type Python and see results immediately. Start it with `python3` and you get a `>>>` prompt.

```bash
python3
```

```python
>>> 2 + 2
4
>>> "hello" + " world"
'hello world'
>>> print("My first Python line")
My first Python line
>>> exit()
```

Think of it as a calculator that understands Python. Great for testing small ideas.

### Your First Python Script File

A script is a text file with a `.py` extension. You write code in it and run the whole file at once.

```python
## hello.py
print("Hello, world!")
print("My name is Priya")
print("I am learning Python")
```

```bash
python3 hello.py
```

```text
Hello, world!
My name is Priya
I am learning Python
```

That is it. Every Python program you will ever write follows this same pattern.

> 💡 **Tip:** `print()` is how Python displays output. Everything inside the parentheses gets printed to the screen. You will use it constantly while learning to check what your code is doing.

---

## Working with Variables and Data Types

### Overview and What You Will Learn

* What a variable is and how to create one
* The four core data types - strings, integers, floats, and booleans
* How Python determines types automatically
* How to check the type of any variable
* How to convert between types

### Why This Matters

Every useful program stores information. A username, a number, a yes or no answer, a list of items. Variables are how you store and label that information so you can use it later. Understanding data types means understanding what kind of information you are working with at any moment - which determines what you can do with it.

### What is a Variable

A variable is a name that points to a value stored in memory. Think of it like a labeled box. You put something in the box, give it a label, and refer to it by that label whenever you need it.

```python
name        = "Priya"
age         = 24
temperature = 36.6
is_raining  = False
```

The `=` sign is the assignment operator - it puts the value on the right into the variable on the left.

Rules for naming variables:
* Start with a letter or underscore, never a number
* Use letters, numbers, and underscores only - no spaces
* Case sensitive: `name`, `Name`, and `NAME` are three different variables
* Cannot use Python keywords like `if`, `for`, `while`, `True`, `False`
* Good names are descriptive: `user_age` is better than `x`

### Strings - Text Data

A string is any sequence of characters. You create one by wrapping text in quotes.

```python
## Single quotes and double quotes both work
first_name = 'Rahul'
last_name  = "Sharma"

## For text containing an apostrophe, use double quotes
message = "It's a great day to learn Python"

## For multiple lines, use triple quotes
paragraph = """This is line one.
This is line two.
This is line three."""
```

### Numbers - Integers and Floats

An integer is a whole number with no decimal point.

```python
age         = 25
year        = 2026
temperature = -3
```

A float is a number with a decimal point.

```python
price     = 499.99
pi        = 3.14159
cpu_usage = 87.4
```

Basic math works exactly as you expect:

```python
a = 10
b = 3

print(a + b)    ## 13
print(a - b)    ## 7
print(a * b)    ## 30
print(a / b)    ## 3.3333 - division always returns float
print(a // b)   ## 3 - floor division, drops the decimal
print(a % b)    ## 1 - modulo, remainder after division
print(a ** b)   ## 1000 - exponentiation, 10 to the power of 3
```

### Booleans - True or False

A boolean holds exactly one of two values: `True` or `False`. The capital first letter matters.

```python
is_logged_in   = True
has_permission = False
is_weekend     = True
```

Booleans power every decision in your program. Every `if` statement ultimately checks a boolean.

### Python Determines Types Automatically

Python figures out the type from what you assign. This is called dynamic typing.

```python
x = "hello"    ## x is a string
x = 42         ## now x is an integer
x = 3.14       ## now x is a float
x = True       ## now x is a boolean
```

### Checking and Converting Types

```python
name   = "Priya"
age    = 24
height = 5.6

print(type(name))    ## <class 'str'>
print(type(age))     ## <class 'int'>
print(type(height))  ## <class 'float'>
```

```python
## String to number
age_text   = "25"
age_number = int(age_text)
print(age_number + 1)    ## 26

price_text  = "499.99"
price_float = float(price_text)
print(price_float * 2)   ## 999.98

## Number to string
score  = 95
result = "Your score is " + str(score)
print(result)    ## Your score is 95

## int() truncates floats, it does NOT round
print(int(3.9))   ## 3, not 4
print(int(-2.7))  ## -2, not -3
```

> 🔴 **Common Mistake:** Trying to add a string and a number directly. `"Score: " + 95` crashes with a TypeError. Always convert the number to a string first: `"Score: " + str(95)`.

---

## Mastering Strings

### Overview and What You Will Learn

* How to create strings with different quote styles
* How indexing works - accessing individual characters
* How slicing works - getting a portion of a string
* The most useful string methods
* How to format strings with f-strings
* How to check if a string contains something

### Why This Matters

Strings are everywhere. User input is a string. Log file lines are strings. File paths are strings. API responses contain strings. Being comfortable with string operations means you can process text data confidently.

### String Indexing

Every character in a string has a position called an index. Python counts from zero.

```python
name = "Python"
##       P  y  t  h  o  n
##       0  1  2  3  4  5   <- positive indices
##      -6 -5 -4 -3 -2 -1   <- negative indices (count from end)

print(name[0])    ## P
print(name[1])    ## y
print(name[-1])   ## n - last character
print(name[-2])   ## o - second to last
```

### String Slicing

Slicing extracts a substring. The syntax is `string[start:end]` where start is inclusive and end is exclusive.

```python
language = "Python is great"

print(language[0:6])     ## Python
print(language[7:9])     ## is
print(language[10:])     ## great - from position 10 to end
print(language[:6])      ## Python - from start to position 5
print(language[-5:])     ## great - last 5 characters
print(language[::-1])    ## taerg si nohtyP - reversed
```

### Common String Methods

```python
message = "  Hello, World!  "

## Case
print(message.upper())              ## "  HELLO, WORLD!  "
print(message.lower())              ## "  hello, world!  "
print("hello world".title())        ## "Hello World"

## Whitespace
print(message.strip())              ## "Hello, World!" - removes both ends
print(message.lstrip())             ## "Hello, World!  " - left only
print(message.rstrip())             ## "  Hello, World!" - right only

## Finding and replacing
sentence = "The cat sat on the mat"
print(sentence.replace("cat", "dog"))   ## "The dog sat on the mat"
print(sentence.count("at"))             ## 3
print(sentence.find("sat"))             ## 8 - index of first occurrence
print(sentence.find("xyz"))             ## -1 - not found

## Splitting and joining
csv_line = "Rahul,25,Mumbai,Engineer"
parts = csv_line.split(",")
print(parts)         ## ['Rahul', '25', 'Mumbai', 'Engineer']
print(parts[0])      ## Rahul

words  = ["Python", "is", "fun"]
result = " ".join(words)
print(result)        ## Python is fun

## Checking content
email = "rahul@devops.in"
print(email.startswith("rahul"))    ## True
print(email.endswith(".com"))       ## False
print("@" in email)                 ## True
print("12345".isdigit())            ## True
print(len("Python"))                ## 6
```

### f-Strings - The Best Way to Format Output

Put `f` before the opening quote and wrap variables in curly braces.

```python
name  = "Priya"
age   = 24
score = 94.7

print(f"Name: {name}, Age: {age}")
print(f"Score: {score:.1f}%")           ## .1f = 1 decimal place
print(f"Next year you will be {age + 1}")
print(f"Uppercase: {'hello'.upper()}")   ## methods work inside {}
```

f-strings are the standard in modern Python. They are cleaner and faster than older formatting methods.

---

## Working with Lists

### Overview and What You Will Learn

* What a list is and when to use one
* Creating a list and accessing items by index
* Adding and removing items
* Looping through a list
* Slicing a list
* Sorting and reversing
* Useful list methods

### Why This Matters

Lists are one of the most important data structures in Python. Any time you have a collection of things - a group of names, a series of temperatures, a batch of log lines - you store them in a list. Almost every real Python program uses lists constantly.

### Creating and Accessing Lists

```python
fruits  = ["apple", "banana", "mango", "orange"]
numbers = [1, 2, 3, 4, 5]
mixed   = ["hello", 42, True, 3.14]
empty   = []

print(fruits[0])    ## apple - first item
print(fruits[1])    ## banana
print(fruits[-1])   ## orange - last item
print(fruits[-2])   ## mango - second to last
print(len(fruits))  ## 4
```

### Adding Items

```python
colors = ["red", "green", "blue"]

colors.append("yellow")         ## add to end
print(colors)    ## ['red', 'green', 'blue', 'yellow']

colors.insert(1, "purple")      ## add at index 1
print(colors)    ## ['red', 'purple', 'green', 'blue', 'yellow']

more_colors = ["pink", "white"]
colors.extend(more_colors)      ## add all items from another list
```

### Removing Items

```python
animals = ["cat", "dog", "bird", "fish", "dog"]

animals.remove("dog")    ## removes first occurrence
print(animals)    ## ['cat', 'bird', 'fish', 'dog']

last = animals.pop()     ## removes and returns last item
print(last)       ## dog

first = animals.pop(0)   ## removes and returns item at index 0
print(first)      ## cat

numbers = [10, 20, 30, 40]
del numbers[1]
print(numbers)    ## [10, 30, 40]

numbers.clear()   ## removes everything
```

### Looping Through a List

```python
cities = ["Mumbai", "Pune", "Hyderabad", "Chennai", "Bengaluru"]

## Simple loop
for city in cities:
    print(city)

## Loop with index
for index, city in enumerate(cities):
    print(f"{index + 1}. {city}")
## 1. Mumbai
## 2. Pune
## 3. Hyderabad ...
```

### List Slicing

```python
numbers = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

print(numbers[2:5])     ## [2, 3, 4]
print(numbers[:4])      ## [0, 1, 2, 3]
print(numbers[6:])      ## [6, 7, 8, 9]
print(numbers[::2])     ## [0, 2, 4, 6, 8] - every second item
print(numbers[::-1])    ## [9, 8, 7, 6, 5, 4, 3, 2, 1, 0] - reversed
```

### Sorting and Useful Functions

```python
scores = [87, 42, 95, 13, 67]

scores.sort()                    ## modifies list in place
print(scores)    ## [13, 42, 67, 87, 95]

scores.sort(reverse=True)
print(scores)    ## [95, 87, 67, 42, 13]

## sorted() returns a new list, original is unchanged
names = ["Zeynep", "Ananya", "Riya", "Mohan"]
sorted_names = sorted(names)
print(sorted_names)    ## ['Ananya', 'Mohan', 'Riya', 'Zeynep']
print(names)           ## unchanged

numbers = [3, 1, 4, 1, 5, 9, 2, 6]
print(min(numbers))     ## 1
print(max(numbers))     ## 9
print(sum(numbers))     ## 31
print(3 in numbers)     ## True
```

---

## Working with Dictionaries

### Overview and What You Will Learn

* What a dictionary is and when to use it
* Creating a dictionary and accessing values by key
* Adding, updating, and deleting keys
* Looping through keys, values, and both
* Nested dictionaries
* Safe key access with .get()

### Why This Matters

Dictionaries store data as key-value pairs. Almost every API response you will ever receive is a dictionary. Config files become dictionaries when you read them. Understanding dictionaries makes working with real-world data feel natural.

### Creating and Accessing

```python
person = {
    "name":   "Ananya",
    "age":    27,
    "city":   "Bengaluru",
    "active": True
}

print(person["name"])    ## Ananya
print(person["age"])     ## 27
```

### Adding, Updating, Deleting

```python
student = {"name": "Rohan", "grade": "A", "score": 92}

student["subject"] = "Mathematics"    ## add new key
student["score"]   = 95              ## update existing value
del student["grade"]                  ## delete a key

score = student.pop("score")          ## delete and return value
print(score)    ## 95
```

### Looping

```python
config = {"host": "localhost", "port": 5432, "timeout": 30}

for key in config:                    ## keys only
    print(key)

for value in config.values():         ## values only
    print(value)

for key, value in config.items():     ## both together
    print(f"{key}: {value}")
```

### Safe Key Access with .get()

Direct access crashes if the key does not exist. `.get()` returns `None` safely.

```python
user = {"name": "Kavya", "email": "kavya@example.com"}

print(user["name"])                       ## Kavya - works
## print(user["phone"])                   ## KeyError - crashes

print(user.get("phone"))                  ## None - safe
print(user.get("phone", "not provided"))  ## not provided - custom default
```

> 📌 **Remember:** Use `.get()` whenever a key might not be present. This is especially important when parsing API responses where you cannot guarantee every field exists.

### Nested Dictionaries

```python
employee = {
    "name": "Mohan",
    "address": {
        "city":    "Pune",
        "pincode": "411001"
    },
    "skills": ["Python", "Linux", "Docker"]
}

print(employee["name"])               ## Mohan
print(employee["address"]["city"])    ## Pune
print(employee["skills"][0])          ## Python

## Safe nested access
city = employee.get("address", {}).get("city", "unknown")
```

---

## Tuples and Sets

### Overview and What You Will Learn

* What makes a tuple different from a list
* When and why to use tuples
* What a set is and what makes it special
* Common set operations
* Real use cases for each

### Tuples - Immutable Sequences

A tuple is like a list but you cannot change it after creating it. Created with parentheses.

```python
coordinates  = (19.0760, 72.8777)
rgb_red      = (255, 0, 0)
days         = ("Monday", "Tuesday", "Wednesday", "Thursday", "Friday")

print(coordinates[0])    ## 19.076
print(days[-1])          ## Friday
print(len(days))         ## 5

## Cannot modify
## days[0] = "Sunday"    ## TypeError

## Tuple unpacking
x, y = coordinates
print(x)    ## 19.076
print(y)    ## 72.8777

## Functions returning multiple values use tuples
def min_max(numbers):
    return min(numbers), max(numbers)

low, high = min_max([3, 1, 7, 2, 9])
print(low, high)    ## 1 9
```

Use tuples when data should not change - coordinates, RGB colors, fixed config values. They also allow a collection to be used as a dictionary key, which lists cannot.

### Sets - Collections of Unique Items

A set stores unordered unique values. Duplicates are removed automatically.

```python
fruits = {"apple", "banana", "mango", "apple", "banana"}
print(fruits)    ## {'mango', 'banana', 'apple'} - duplicates gone

print("apple" in fruits)    ## True - very fast membership check
print("grape" in fruits)    ## False

fruits.add("orange")
fruits.remove("banana")     ## raises KeyError if not present
fruits.discard("xyz")       ## safe - no error if not present
```

```python
## Set operations
set_a = {1, 2, 3, 4, 5}
set_b = {4, 5, 6, 7, 8}

print(set_a | set_b)    ## {1, 2, 3, 4, 5, 6, 7, 8} - union
print(set_a & set_b)    ## {4, 5} - intersection (in both)
print(set_a - set_b)    ## {1, 2, 3} - difference (in a but not b)
```

```python
## Practical use - remove duplicates from a list
items = ["nginx", "app", "nginx", "db", "app", "nginx"]
unique = list(set(items))
print(unique)    ## unique items only
```

---

## Making Decisions with Conditionals

### Overview and What You Will Learn

* How if, elif, and else work
* Comparison operators
* Logical operators - and, or, not
* Nested conditions
* One-line if expressions

### if, elif, and else

```python
temperature = 38

if temperature > 40:
    print("Very hot - stay indoors")
elif temperature > 35:
    print("Hot - drink plenty of water")
elif temperature > 25:
    print("Warm - comfortable outside")
else:
    print("Cool or cold")
```

Python reads these top to bottom and runs the first block that is true. Indentation defines what belongs inside each block - use 4 spaces consistently.

### Comparison Operators

```python
x = 10
y = 20

print(x == y)     ## False - equal to
print(x != y)     ## True  - not equal to
print(x > y)      ## False - greater than
print(x < y)      ## True  - less than
print(x >= 10)    ## True  - greater than or equal to
print(x <= 10)    ## True  - less than or equal to

print("apple" == "apple")    ## True
print("a" == "A")            ## False - case sensitive
```

### Logical Operators

```python
age    = 20
has_id = True

## and - both must be true
if age >= 18 and has_id:
    print("Entry allowed")

## or - at least one must be true
is_member = False
is_vip    = True
if is_member or is_vip:
    print("Welcome to the lounge")

## not - flips True to False
is_banned = False
if not is_banned:
    print("You can proceed")

## Combine them
score       = 75
has_paid    = True
is_eligible = score >= 60 and has_paid and not is_banned
```

### Nested Conditions

```python
username = "rahul"
password = "secure123"
is_admin = True

if username == "rahul":
    if password == "secure123":
        if is_admin:
            print("Welcome, Administrator")
        else:
            print("Welcome, User")
    else:
        print("Wrong password")
else:
    print("User not found")
```

### One-line if Expressions

```python
age    = 20
status = "adult" if age >= 18 else "minor"
print(status)    ## adult

score = 87
grade = "Pass" if score >= 60 else "Fail"
label = "High" if score > 90 else "Medium" if score > 60 else "Low"
```

---

## Repeating Actions with Loops

### Overview and What You Will Learn

* How for loops work and when to use them
* How while loops work and when to use them
* break and continue
* range() - generating number sequences
* enumerate() - index and value together
* Nested loops

### for Loops

A for loop goes through every item in a collection one at a time.

```python
seasons = ["Spring", "Summer", "Monsoon", "Winter"]

for season in seasons:
    print(season)

## Loop through a string
for letter in "Python":
    print(letter)

## Loop through a dictionary
person = {"name": "Aarav", "age": 22, "city": "Delhi"}
for key in person:
    print(f"{key}: {person[key]}")
```

### range() - Number Sequences

```python
for i in range(5):          ## 0, 1, 2, 3, 4
    print(i)

for i in range(2, 7):       ## 2, 3, 4, 5, 6
    print(i)

for i in range(0, 20, 5):   ## 0, 5, 10, 15
    print(i)

for i in range(10, 0, -1):  ## 10, 9, 8, 7, 6, 5, 4, 3, 2, 1
    print(i)
```

### enumerate() - Index and Value Together

```python
fruits = ["apple", "banana", "mango", "orange"]

for index, fruit in enumerate(fruits):
    print(f"{index}: {fruit}")

for number, fruit in enumerate(fruits, start=1):
    print(f"{number}. {fruit}")
## 1. apple
## 2. banana ...
```

### while Loops

A while loop keeps running as long as a condition is true.

```python
count = 1
while count <= 5:
    print(count)
    count += 1
print("Done")
```

```python
## Retry logic - common in scripting
attempts = 0
success  = False

while attempts < 3 and not success:
    result = try_something()
    if result == "ok":
        success = True
    else:
        attempts += 1
        print(f"Attempt {attempts} failed, retrying...")
```

> 🔴 **Common Mistake:** Forgetting to update the condition variable. If `count` never changes, `while count <= 5` stays true forever and the loop never stops. Always make sure something inside the loop eventually makes the condition false.

### break and continue

```python
## break - stop the loop immediately
numbers = [3, 7, 2, 9, 4, 1, 8]
for num in numbers:
    if num == 9:
        print(f"Found 9!")
        break
    print(f"Checking {num}...")
## Checking 3...
## Checking 7...
## Checking 2...
## Found 9!

## continue - skip to next iteration
for num in range(1, 11):
    if num % 2 != 0:    ## if odd
        continue         ## skip it
    print(num)
## 2 4 6 8 10
```

### Nested Loops

```python
for i in range(1, 4):
    for j in range(1, 4):
        print(f"{i} x {j} = {i * j}")
    print("---")
```

The inner loop runs completely for each step of the outer loop.

---

## Writing Reusable Code with Functions

### Overview and What You Will Learn

* What a function is and why to write one
* Defining and calling functions
* Parameters and arguments
* Return values
* Default parameter values
* Variable scope
* Docstrings

### Defining and Calling Functions

```python
def say_hello():
    print("Hello!")
    print("Welcome to Python")

say_hello()
say_hello()
```

### Parameters and Arguments

A parameter is the variable name in the definition. An argument is the actual value you pass when calling.

```python
def greet(name):
    print(f"Hello, {name}!")

greet("Priya")
greet("Rahul")

def introduce(name, age, city):
    print(f"My name is {name}, I am {age}, from {city}.")

introduce("Rohan", 28, "Mumbai")
```

### Return Values

```python
def add(a, b):
    return a + b

result = add(5, 3)
print(result)    ## 8

def celsius_to_fahrenheit(celsius):
    return (celsius * 9/5) + 32

temp_f = celsius_to_fahrenheit(37)
print(f"37 Celsius = {temp_f} Fahrenheit")    ## 98.6
```

A function without `return` implicitly returns `None`.

### Default Parameter Values

```python
def greet(name, greeting="Hello"):
    print(f"{greeting}, {name}!")

greet("Priya")               ## Hello, Priya!
greet("Rahul", "Namaste")    ## Namaste, Rahul!

def create_user(username, role="member", active=True):
    print(f"Created: {username}, role: {role}, active: {active}")

create_user("rahul")
create_user("priya", "admin")
create_user("mohan", active=False)
```

Parameters with defaults must come after parameters without defaults.

### Variable Scope

A variable created inside a function is local - it does not exist outside.

```python
def my_function():
    local_var = "I only exist inside this function"
    print(local_var)    ## works

my_function()
## print(local_var)    ## NameError - does not exist here

global_var = "I exist everywhere"

def another_function():
    print(global_var)    ## can read global variables

another_function()
```

### Docstrings

A docstring is a string at the start of a function that describes what it does.

```python
def calculate_bmi(weight_kg, height_m):
    """
    Calculate Body Mass Index.

    Parameters:
        weight_kg: weight in kilograms
        height_m: height in meters

    Returns:
        float: BMI value rounded to 1 decimal place
    """
    bmi = weight_kg / (height_m ** 2)
    return round(bmi, 1)

print(calculate_bmi(70, 1.75))    ## 22.9
help(calculate_bmi)               ## prints the docstring
```

---

## Using Modules and Packages

### Overview and What You Will Learn

* What a module is and how to import one
* Different import styles
* Useful built-in modules - math, random, os, datetime
* Installing third-party packages with pip
* Creating your own module
* Virtual environments

### Importing Modules

```python
import math
print(math.pi)            ## 3.14159...
print(math.sqrt(16))      ## 4.0
print(math.floor(3.7))    ## 3
print(math.ceil(3.2))     ## 4

## Import specific items
from math import sqrt, pi
print(sqrt(25))    ## no need to write math.sqrt

## Import with alias
import math as m
print(m.sqrt(25))
```

### Useful Built-in Modules

```python
import random

print(random.randint(1, 10))              ## random integer 1-10
print(random.random())                    ## random float 0.0-1.0
print(random.choice(["a", "b", "c"]))    ## pick one randomly

items = [1, 2, 3, 4, 5]
random.shuffle(items)
print(items)
```

```python
import os

print(os.getcwd())                ## current directory
print(os.listdir("."))            ## files in current folder
print(os.path.exists("/tmp"))     ## check if path exists
print(os.environ.get("HOME"))     ## read environment variable

os.makedirs("my-folder", exist_ok=True)    ## create directory safely
```

```python
from datetime import datetime, date, timedelta

now   = datetime.now()
today = date.today()

print(now)                           ## 2026-06-09 14:23:01.234567
print(today)                         ## 2026-06-09
print(now.strftime("%d %B %Y"))      ## 09 June 2026
print(now.strftime("%H:%M:%S"))      ## 14:23:01

tomorrow  = today + timedelta(days=1)
last_week = today - timedelta(weeks=1)
```

### pip - Installing Packages

```bash
pip install requests          ## install one package
pip install requests pandas   ## install multiple
pip list                      ## see installed packages
pip show requests             ## details about one package
pip uninstall requests        ## remove a package
```

### Creating Your Own Module

Any `.py` file is a module.

```python
## helpers.py
def greet(name):
    return f"Hello, {name}!"

def add(a, b):
    return a + b

PI = 3.14159
```

```python
## main.py
import helpers

print(helpers.greet("Priya"))    ## Hello, Priya!
print(helpers.add(3, 4))         ## 7
print(helpers.PI)                ## 3.14159

## Or import specific items
from helpers import greet
print(greet("Rahul"))
```

### Virtual Environments

A virtual environment is an isolated Python installation for one project. Packages installed in it stay separate from the system and from other projects.

```bash
python3 -m venv venv            ## create
source venv/bin/activate        ## activate (Linux/Mac)
venv\Scripts\activate           ## activate (Windows)

pip install requests pandas     ## install into the environment
pip freeze > requirements.txt   ## save dependency list

deactivate                      ## exit the environment

## Recreate from requirements.txt
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

> 💡 **Tip:** Always create a virtual environment for every project. Add `venv/` to `.gitignore`. Commit `requirements.txt` instead.

---

## Reading and Writing Files

### Overview and What You Will Learn

* How to open, read, and write files
* Reading line by line for large files
* Working with CSV files
* Working with JSON files
* Why the with statement matters

### Opening and Reading Files

```python
## Read entire file
with open("story.txt") as f:
    content = f.read()
    print(content)

## Read line by line - memory efficient for large files
with open("data.txt") as f:
    for line in f:
        print(line.strip())    ## strip() removes the newline character
```

The `with open()` pattern is the correct way. It automatically closes the file when the block ends, even if an error occurs.

### Writing Files

```python
## Write - creates or overwrites
with open("output.txt", "w") as f:
    f.write("First line\n")
    f.write("Second line\n")

## Append - adds to end without deleting existing content
with open("log.txt", "a") as f:
    f.write("New entry\n")
```

### Working with CSV Files

```python
import csv

## Read
with open("students.csv") as f:
    reader = csv.DictReader(f)    ## each row becomes a dictionary
    for row in reader:
        print(f"{row['name']} scored {row['score']}")

## Write
students = [
    {"name": "Priya",  "score": 94, "grade": "A"},
    {"name": "Rahul",  "score": 78, "grade": "B"},
    {"name": "Ananya", "score": 88, "grade": "A"}
]

with open("results.csv", "w", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "score", "grade"])
    writer.writeheader()
    writer.writerows(students)
```

### Working with JSON Files

```python
import json

## Parse a JSON string
json_text = '{"name": "Priya", "age": 24, "hobbies": ["reading", "coding"]}'
data = json.loads(json_text)
print(data["name"])          ## Priya
print(data["hobbies"][0])    ## reading

## Read from a file
with open("config.json") as f:
    config = json.load(f)

## Write to a file
settings = {"theme": "dark", "fontSize": 14, "autoSave": True}
with open("settings.json", "w") as f:
    json.dump(settings, f, indent=2)    ## indent=2 makes it readable

## Dictionary to JSON string
json_str = json.dumps(settings, indent=2)
print(json_str)
```

---

## Handling Errors Gracefully

### Overview and What You Will Learn

* What exceptions are and why they happen
* try, except, else, finally
* Catching specific exception types
* Common built-in exceptions
* Raising your own exceptions

### What Are Exceptions

When Python hits something it cannot do, it raises an exception. If nothing catches it, the program stops.

```python
print(10 / 0)             ## ZeroDivisionError
print(int("hello"))       ## ValueError
print({"a": 1}["b"])      ## KeyError
print(open("gone.txt"))   ## FileNotFoundError
print([1, 2][10])         ## IndexError
print("hi" + 5)           ## TypeError
```

### try, except, else, finally

```python
try:
    result = 10 / 2
except ZeroDivisionError:
    print("Cannot divide by zero")
else:
    print(f"Result: {result}")    ## only if no exception
finally:
    print("This always runs")     ## cleanup code goes here
```

### Catching Specific Exceptions

```python
def load_config(path):
    try:
        with open(path) as f:
            return json.load(f)
    except FileNotFoundError:
        print(f"File not found: {path}")
        return None
    except json.JSONDecodeError:
        print(f"Invalid JSON in: {path}")
        return None
    except PermissionError:
        print(f"No permission to read: {path}")
        return None
```

Always name the exception type. A bare `except:` catches everything including keyboard interrupts, makes the script impossible to stop, and hides the real error.

### Raising Your Own Exceptions

```python
def set_age(age):
    if not isinstance(age, int):
        raise TypeError("Age must be an integer")
    if age < 0:
        raise ValueError("Age cannot be negative")
    if age > 150:
        raise ValueError("Age seems unrealistic")
    return age

try:
    set_age(-5)
except ValueError as e:
    print(f"Invalid age: {e}")
```

### Common Exceptions Reference

| Exception | When It Happens |
| :--- | :--- |
| `ValueError` | Right type but wrong value - `int("hello")` |
| `TypeError` | Wrong type - `"hello" + 5` |
| `KeyError` | Dictionary key does not exist |
| `IndexError` | List index out of range |
| `FileNotFoundError` | File does not exist |
| `ZeroDivisionError` | Dividing by zero |
| `PermissionError` | No permission to access resource |
| `ImportError` | Module not found |

---

## List Comprehensions and Useful Built-ins

### Overview and What You Will Learn

* List comprehensions - the Pythonic shortcut
* Dictionary comprehensions
* Useful built-ins - len, range, zip, map, filter, sorted, min, max, sum
* Lambda functions

### List Comprehensions

A list comprehension creates a new list by applying an expression to each item.

```python
## Regular loop
squares = []
for n in range(1, 6):
    squares.append(n ** 2)

## Same thing as a comprehension
squares = [n ** 2 for n in range(1, 6)]
print(squares)    ## [1, 4, 9, 16, 25]
```

Structure: `[expression for item in iterable]`

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

doubled    = [n * 2 for n in numbers]
fruits     = ["apple", "banana", "mango"]
upper      = [f.upper() for f in fruits]
lengths    = [len(f) for f in fruits]
```

### Filtering in Comprehensions

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

evens        = [n for n in numbers if n % 2 == 0]
even_squares = [n ** 2 for n in numbers if n % 2 == 0]

words      = ["cat", "elephant", "dog", "butterfly"]
long_words = [w for w in words if len(w) > 4]
print(long_words)    ## ['elephant', 'butterfly']
```

### Dictionary Comprehensions

```python
squares   = {n: n ** 2 for n in range(1, 6)}
print(squares)    ## {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}

prices    = {"apple": 40, "mango": 120, "banana": 30, "grape": 200}
expensive = {item: price for item, price in prices.items() if price > 50}
print(expensive)    ## {'mango': 120, 'grape': 200}
```

### Useful Built-in Functions

```python
numbers = [4, 2, 8, 1, 9, 3]

print(len(numbers))      ## 6
print(min(numbers))      ## 1
print(max(numbers))      ## 9
print(sum(numbers))      ## 27
print(sorted(numbers))   ## [1, 2, 3, 4, 8, 9]
print(sorted(numbers, reverse=True))
```

```python
## zip - pair items from two lists
names  = ["Priya", "Rahul", "Ananya"]
scores = [94, 78, 88]

for name, score in zip(names, scores):
    print(f"{name}: {score}")

result = dict(zip(names, scores))
print(result)    ## {'Priya': 94, 'Rahul': 78, 'Ananya': 88}
```

```python
## map - apply function to every item
def square(n):
    return n ** 2

squared = list(map(square, [1, 2, 3, 4, 5]))
print(squared)    ## [1, 4, 9, 16, 25]

## filter - keep items where function returns True
def is_even(n):
    return n % 2 == 0

evens = list(filter(is_even, [1, 2, 3, 4, 5, 6]))
print(evens)    ## [2, 4, 6]
```

### Lambda Functions

A lambda is a small anonymous function written in one line.

```python
## Regular function
def square(n):
    return n ** 2

## Same as lambda
square = lambda n: n ** 2
print(square(5))    ## 25

## Most useful as arguments to other functions
people = [
    {"name": "Rahul",  "age": 28},
    {"name": "Priya",  "age": 24},
    {"name": "Ananya", "age": 31}
]

sorted_by_age = sorted(people, key=lambda p: p["age"])
for person in sorted_by_age:
    print(person["name"], person["age"])
## Priya 24
## Rahul 28
## Ananya 31
```

---

## Pattern Matching with Regular Expressions

### Overview and What You Will Learn

* What regular expressions are and when to use them
* The re module - search, findall, sub
* Common patterns
* Extracting groups from text
* Practical examples

### What Are Regular Expressions

A regular expression is a pattern that describes text. Instead of looking for an exact word, you describe a structure - "ten digits", "something that looks like an email", "a date in YYYY-MM-DD format". The Python `re` module provides all regex functionality.

```python
import re

text = "My phone is 9876543210 and email is rahul@devops.in"

## Search for first match
match = re.search(r"\d{10}", text)    ## \d = digit, {10} = exactly 10 of them
if match:
    print(match.group())    ## 9876543210

## Find all matches
all_numbers = re.findall(r"\d+", text)    ## \d+ = one or more digits
print(all_numbers)    ## ['9876543210']
```

### Common Pattern Building Blocks

```text
\d    any digit 0-9
\D    any non-digit
\w    any word character (letters, digits, underscore)
\s    any whitespace
.     any character except newline
^     start of string
$     end of string
*     zero or more
+     one or more
?     zero or one
{n}   exactly n times
{n,m} between n and m times
[abc] any one of a, b, c
[a-z] any lowercase letter
[^a]  anything except a
```

### Practical Examples

```python
import re

## Find email addresses
text   = "Contact: support@company.com or sales@company.co.in"
emails = re.findall(r"[\w.-]+@[\w.-]+\.\w+", text)
print(emails)    ## ['support@company.com', 'sales@company.co.in']

## Validate Indian phone number
def is_valid_phone(number):
    return bool(re.match(r"^[6-9]\d{9}$", number))

print(is_valid_phone("9876543210"))    ## True
print(is_valid_phone("1234567890"))    ## False - starts with 1
print(is_valid_phone("98765"))         ## False - too short

## Extract date from text
log   = "Error on 2026-06-09 at 14:23:01"
match = re.search(r"(\d{4}-\d{2}-\d{2})", log)
if match:
    print(f"Date: {match.group(1)}")    ## 2026-06-09
```

### Capture Groups

Parentheses create capture groups that extract specific parts of a match.

```python
import re

log     = "2026-06-09 14:23:01 ERROR Database connection failed"
pattern = r"(\d{4}-\d{2}-\d{2}) (\d{2}:\d{2}:\d{2}) (\w+) (.+)"

match = re.search(pattern, log)
if match:
    date    = match.group(1)    ## 2026-06-09
    time    = match.group(2)    ## 14:23:01
    level   = match.group(3)    ## ERROR
    message = match.group(4)    ## Database connection failed
```

### Replacing Text

```python
import re

## Replace all digits with X
text    = "Call 9876543210 or 9123456789"
cleaned = re.sub(r"\d", "X", text)
print(cleaned)    ## Call XXXXXXXXXX or XXXXXXXXXX

## Collapse multiple spaces into one
messy = "This   has    too   many   spaces"
clean = re.sub(r"\s+", " ", messy)
print(clean)    ## This has too many spaces
```

---

## Making HTTP Requests and Working with APIs

### Overview and What You Will Learn

* What an API is and how HTTP works
* GET and POST requests with the requests library
* Reading and parsing JSON responses
* Authentication with tokens
* Handling errors in API responses

### What is an API

An API (Application Programming Interface) is how programs talk to each other over the internet. Think of it like a waiter. You tell the waiter what you want. The waiter goes to the kitchen and brings you the food. You never go into the kitchen directly.

When a weather app shows the temperature, it called a weather API. The API returned JSON data. The app displayed it.

HTTP methods:
* GET - retrieve data
* POST - send data to create something
* PUT/PATCH - update existing data
* DELETE - remove something

Status codes:
* 200 - success
* 201 - created
* 400 - bad request (your error)
* 401 - unauthorized (wrong credentials)
* 404 - not found
* 500 - server error (their problem)

### Making GET Requests

```bash
pip install requests
```

```python
import requests

response = requests.get("https://api.github.com/users/torvalds", timeout=10)

print(response.status_code)    ## 200
data = response.json()
print(data["name"])             ## Linus Torvalds
print(data["public_repos"])
print(data["location"])
```

```python
## GET with query parameters
response = requests.get(
    "https://api.github.com/search/repositories",
    params={"q": "python beginners", "sort": "stars", "per_page": 5},
    timeout=10
)

data = response.json()
for repo in data["items"]:
    print(f"{repo['name']} - {repo['stargazers_count']} stars")
```

> 📌 **Remember:** Always add `timeout=10`. Without it, if the server stops responding, your script waits forever.

### Authentication

```python
import requests
import os

token = os.environ.get("GITHUB_TOKEN")

response = requests.get(
    "https://api.github.com/user",
    headers={"Authorization": f"Bearer {token}"},
    timeout=10
)

if response.status_code == 200:
    user = response.json()
    print(f"Logged in as: {user['login']}")
elif response.status_code == 401:
    print("Authentication failed")
```

> ⚠️ **Security:** Never write API tokens directly in your code. Read them from environment variables: `os.environ.get("MY_TOKEN")`.

### POST Requests

```python
response = requests.post(
    "https://httpbin.org/post",
    json={"name": "Priya", "score": 94},
    timeout=10
)

print(response.status_code)
print(response.json()["json"])    ## echoes back what you sent
```

### Handling Errors Properly

```python
import requests

def fetch_user(username):
    try:
        response = requests.get(
            f"https://api.github.com/users/{username}",
            timeout=10
        )
        if response.status_code == 200:
            return response.json()
        elif response.status_code == 404:
            print(f"User '{username}' not found")
            return None
        else:
            print(f"API error: {response.status_code}")
            return None
    except requests.exceptions.Timeout:
        print("Request timed out")
        return None
    except requests.exceptions.ConnectionError:
        print("No internet connection")
        return None

user = fetch_user("torvalds")
if user:
    print(user["name"])
```

---

## Hands-on Projects

### Overview

Three complete working programs that combine everything you have learned. Type each one yourself - do not copy paste. The act of typing forces you to read carefully and builds real understanding.

### Project 1 - Number Guessing Game

```python
## number_guess.py
import random

def play_game():
    secret       = random.randint(1, 100)
    attempts     = 0
    max_attempts = 7

    print("I have picked a number between 1 and 100.")
    print(f"You have {max_attempts} attempts. Good luck!\n")

    while attempts < max_attempts:
        try:
            guess = int(input(f"Attempt {attempts + 1}/{max_attempts} - Your guess: "))
        except ValueError:
            print("Please enter a valid number\n")
            continue

        attempts += 1

        if guess == secret:
            print(f"\nCorrect! You got it in {attempts} attempt(s)!")
            return True
        elif guess < secret:
            diff = secret - guess
            print("Too low - much higher!\n" if diff > 20 else "Too low - a bit higher!\n")
        else:
            diff = guess - secret
            print("Too high - much lower!\n" if diff > 20 else "Too high - a bit lower!\n")

    print(f"\nGame over! The number was {secret}.")
    return False

def main():
    print("=" * 40)
    print("   NUMBER GUESSING GAME")
    print("=" * 40)

    while True:
        play_game()
        play_again = input("\nPlay again? (yes/no): ").lower().strip()
        if play_again not in ("yes", "y"):
            print("Thanks for playing!")
            break
        print()

if __name__ == "__main__":
    main()
```

Covers: random, while loops, try-except, functions, f-strings, conditionals, user input.

### Project 2 - Student Grade Calculator

```python
## grade_calculator.py
import json

def calculate_grade(score):
    if score >= 90:   return "A"
    elif score >= 80: return "B"
    elif score >= 70: return "C"
    elif score >= 60: return "D"
    else:             return "F"

def calculate_average(scores):
    return sum(scores) / len(scores) if scores else 0

def process_students(students):
    results = []
    for student in students:
        avg     = calculate_average(student["scores"])
        results.append({
            "name":    student["name"],
            "scores":  student["scores"],
            "average": round(avg, 1),
            "grade":   calculate_grade(avg),
            "passed":  avg >= 60
        })
    return results

def print_report(results):
    print("\n" + "=" * 55)
    print(f"{'Name':<15} {'Scores':<20} {'Avg':>5} {'Grade':>6} {'Status':>8}")
    print("=" * 55)

    for r in results:
        scores_str = ", ".join(str(s) for s in r["scores"])
        status     = "PASS" if r["passed"] else "FAIL"
        print(f"{r['name']:<15} {scores_str:<20} {r['average']:>5} {r['grade']:>6} {status:>8}")

    print("=" * 55)
    passed     = sum(1 for r in results if r["passed"])
    class_avg  = calculate_average([r["average"] for r in results])
    print(f"\nTotal: {len(results)} | Passed: {passed} | Failed: {len(results) - passed}")
    print(f"Class average: {class_avg:.1f}")

def main():
    students = [
        {"name": "Priya Sharma",  "scores": [92, 88, 95, 91, 87]},
        {"name": "Rahul Gupta",   "scores": [74, 68, 79, 71, 82]},
        {"name": "Ananya Reddy",  "scores": [55, 62, 48, 59, 67]},
        {"name": "Mohan Kumar",   "scores": [98, 95, 92, 97, 99]},
        {"name": "Kavya Iyer",    "scores": [83, 79, 88, 85, 91]},
        {"name": "Rohan Joshi",   "scores": [45, 52, 41, 58, 49]}
    ]

    results = process_students(students)
    print_report(results)

    with open("grade_report.json", "w") as f:
        json.dump(results, f, indent=2)
    print("\nReport saved to grade_report.json")

if __name__ == "__main__":
    main()
```

Covers: functions, lists of dicts, list comprehensions, file writing, string formatting, conditionals, json.

### Project 3 - Log File Analyser (Python Meets Ops)

This is the kind of script ops engineers write regularly. Parse a log file, count errors by type, produce a summary. This is exactly how AIOps pipelines start - turning raw log text into structured insights.

```python
## log_analyser.py
import re
from collections import defaultdict

SAMPLE_LOGS = """2026-06-09 10:01:23 INFO  Application started
2026-06-09 10:02:45 INFO  User Priya logged in from 192.168.1.10
2026-06-09 10:05:12 ERROR Database query timeout after 30 seconds
2026-06-09 10:07:33 WARN  Memory usage at 78 percent
2026-06-09 10:09:01 INFO  Processed 142 requests in last minute
2026-06-09 10:11:44 ERROR Connection refused: service payment-api unreachable
2026-06-09 10:14:22 INFO  User Rahul logged in from 192.168.1.25
2026-06-09 10:16:55 ERROR Database query timeout after 30 seconds
2026-06-09 10:19:08 WARN  CPU usage at 89 percent
2026-06-09 10:21:30 ERROR Disk write failed: partition full
2026-06-09 10:23:17 INFO  Backup completed successfully
2026-06-09 10:25:44 ERROR Connection refused: service payment-api unreachable
2026-06-09 10:27:01 INFO  Cache cleared: 2847 entries removed"""

def parse_line(line):
    pattern = r"(\d{4}-\d{2}-\d{2}) (\d{2}:\d{2}:\d{2}) (\w+)\s+(.+)"
    match   = re.match(pattern, line.strip())
    if match:
        return {
            "date":    match.group(1),
            "time":    match.group(2),
            "level":   match.group(3),
            "message": match.group(4)
        }
    return None

def analyse(log_text):
    entries       = []
    level_counts  = defaultdict(int)
    error_counts  = defaultdict(int)

    for line in log_text.strip().split("\n"):
        entry = parse_line(line)
        if entry:
            entries.append(entry)
            level_counts[entry["level"]] += 1
            if entry["level"] == "ERROR":
                words      = entry["message"].split()
                error_type = " ".join(words[:3])
                error_counts[error_type] += 1

    return entries, dict(level_counts), dict(error_counts)

def print_summary(entries, level_counts, error_counts):
    print("\n" + "=" * 50)
    print("  LOG ANALYSIS SUMMARY")
    print("=" * 50)
    print(f"\nTotal entries: {len(entries)}")

    print("\nBy level:")
    for level, count in sorted(level_counts.items()):
        bar = "#" * count
        print(f"  {level:<8} {count:>3}  {bar}")

    if error_counts:
        print("\nError types:")
        for error, count in sorted(error_counts.items(), key=lambda x: -x[1]):
            print(f"  ({count}x) {error}...")

    errors = [e for e in entries if e["level"] == "ERROR"]
    print(f"\nAll errors ({len(errors)}):")
    for e in errors:
        print(f"  [{e['time']}] {e['message']}")

    total      = len(entries)
    error_rate = (len(errors) / total * 100) if total > 0 else 0
    print(f"\nError rate: {error_rate:.1f}%")
    if error_rate > 20:
        print("Status: CRITICAL - too many errors")
    elif error_rate > 10:
        print("Status: WARNING - elevated error rate")
    else:
        print("Status: OK")

def main():
    ## In real ops work, replace SAMPLE_LOGS with:
    ## with open("/var/log/app.log") as f:
    ##     log_text = f.read()
    entries, level_counts, error_counts = analyse(SAMPLE_LOGS)
    print_summary(entries, level_counts, error_counts)

    ## Save report
    with open("log_report.txt", "w") as f:
        f.write("LOG ANALYSIS REPORT\n")
        f.write("=" * 40 + "\n\n")
        f.write(f"Total entries: {len(entries)}\n\n")
        f.write("Errors:\n")
        for e in entries:
            if e["level"] == "ERROR":
                f.write(f"  [{e['date']} {e['time']}] {e['message']}\n")

    print("\nReport saved to log_report.txt")

if __name__ == "__main__":
    main()
```

Covers: regex, file handling, defaultdict, list comprehensions, functions, string formatting, and the ops pattern of turning raw logs into actionable data.

---

## Quick Reference and Interview Questions

### Python Cheat Sheet

**Variables and Types**
```python
name    = "Priya"      ## str
age     = 24           ## int
height  = 5.6          ## float
active  = True         ## bool
nothing = None         ## NoneType

int("42")     ## "42" -> 42
float("3.14") ## "3.14" -> 3.14
str(42)       ## 42 -> "42"
```

**Strings**
```python
s = "Hello, World!"
s.upper()        s.lower()       s.strip()
s.split(", ")    " ".join(lst)   s.replace("a","b")
s.startswith("H")  s.endswith("!")  "x" in s
len(s)           s[0]  s[-1]  s[0:5]
f"Value: {42}"
```

**Lists**
```python
lst = [1, 2, 3]
lst.append(4)    lst.insert(0, 0)   lst.extend([5,6])
lst.remove(2)    lst.pop()          del lst[0]
lst.sort()       lst.reverse()
lst[0]  lst[-1]  lst[1:4]
len(lst)  min(lst)  max(lst)  sum(lst)
3 in lst
```

**Dictionaries**
```python
d = {"key": "value"}
d["key"]                     ## direct access - crashes if missing
d.get("key")                 ## safe - returns None if missing
d.get("key", "default")      ## safe with default
d["new"] = "hello"           ## add or update
del d["key"]                 ## delete
d.keys()  d.values()  d.items()
"key" in d
```

**Conditionals**
```python
if x > 0:
    print("positive")
elif x < 0:
    print("negative")
else:
    print("zero")

label = "yes" if condition else "no"
```

**Loops**
```python
for item in collection:  print(item)
for i in range(10):      print(i)
for i, item in enumerate(lst): print(i, item)

while condition:
    do_something()

break     ## exit loop
continue  ## skip to next iteration
```

**Functions**
```python
def my_func(a, b, optional="default"):
    return a + b

result = my_func(1, 2)
```

**Files**
```python
with open("file.txt") as f:        content = f.read()
with open("file.txt", "w") as f:   f.write("text\n")
with open("file.txt", "a") as f:   f.write("more\n")

import json
with open("f.json") as f:     data = json.load(f)
with open("f.json", "w") as f: json.dump(data, f, indent=2)

import csv
with open("f.csv") as f:
    for row in csv.DictReader(f): print(row)
```

**Error Handling**
```python
try:
    risky()
except SpecificError as e:
    handle(e)
else:
    success()
finally:
    cleanup()
```

### Common Beginner Mistakes

Using `dict["key"]` when the key might not exist causes a `KeyError` crash. Use `dict.get("key")` instead - it returns `None` safely.

Using a bare `except:` with no exception type catches everything including keyboard interrupts, hides the real error, and makes the script impossible to stop with Ctrl+C. Always name the exception.

Forgetting to update the loop variable in a `while` loop creates an infinite loop. Every while loop needs something inside it that eventually makes the condition false.

Mixing tabs and spaces causes `IndentationError`. Use 4 spaces consistently. Never mix.

Comparing with `==` between mismatched types. `"42" == 42` is `False`. Convert types before comparing.

Trying to modify a list while looping through it leads to skipped items or crashes. Loop through a copy: `for item in list.copy():` or build a new list with a comprehension.

### Interview Questions

**Q: What is the difference between a list and a tuple?**

A list is mutable - you can change, add, or remove items after creation. A tuple is immutable - once created it cannot be modified. Use lists for collections that need to change. Use tuples for fixed data like coordinates, or when returning multiple values from a function.

**Q: What does `.get()` do that direct key access does not?**

Direct access `d["key"]` raises a `KeyError` and crashes if the key does not exist. `d.get("key")` returns `None` safely. You can also provide a fallback: `d.get("key", "default")`. Always use `.get()` when a key might be absent.

**Q: What is the difference between `is` and `==`?**

`==` checks if two values are equal. `is` checks if two variables point to the same object in memory. `[1,2] == [1,2]` is `True`. `[1,2] is [1,2]` is `False` - two different objects. Use `==` for value comparisons. Use `is` only for checking `None`: `if value is None`.

**Q: What is a list comprehension?**

A compact way to create a list from another collection. `[x * 2 for x in range(5)]` creates `[0, 2, 4, 6, 8]`. With filtering: `[x for x in numbers if x > 0]` keeps only positive numbers. More readable and usually faster than an equivalent loop.

**Q: What is a virtual environment?**

An isolated Python installation for one project. Packages installed in it stay separate from the system and from other projects. This prevents version conflicts and makes projects reproducible. Anyone can recreate your exact environment from `requirements.txt`.

**Q: How do you read a value from an environment variable?**

Use `os.environ.get("VAR_NAME")` which returns `None` if not set. For a default: `os.environ.get("VAR_NAME", "default")`. For required variables that must be set, check the result and call `sys.exit(1)` with a clear message if it is missing.

**Q: What is the purpose of `if __name__ == "__main__"`?**

When Python runs a file directly, `__name__` is set to `"__main__"`. When imported as a module, `__name__` is the filename. Wrapping main code in this check means the code only runs when you execute the file directly, not when someone imports your functions in another script.

**Q: How do you process a very large file without running out of memory?**

Read it line by line with a `for` loop inside `with open()`. Python reads one line at a time so memory stays constant. Never use `f.readlines()` or `f.read()` on large files - these load everything into memory at once.

