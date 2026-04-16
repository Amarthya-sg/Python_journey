# Python Roadmap — Questions by Difficulty

---

## 01 · 🐍 Python Basics

### 🟢 Easy
| # | Question |
|---|----------|
| 1 | Write a program that takes your name as input and prints "Hello, [name]!" |
| 2 | Declare variables of int, float, string, and bool types. Print each with its type. |
| 3 | Write a program that swaps two variables without using a third variable. |

### 🟡 Medium
| # | Question |
|---|----------|
| 1 | Write a program that converts a temperature from Celsius to both Fahrenheit and Kelvin simultaneously. |
| 2 | Given three sides, determine if it is a valid triangle and classify it as equilateral, isosceles, or scalene. |
| 3 | Calculate simple and compound interest for user-provided principal, rate, and time. |

### 🔴 Hard
| # | Question |
|---|----------|
| 1 | Implement a unit conversion system for length, weight, and temperature using only basic Python constructs (no functions). |
| 2 | Evaluate a simple arithmetic expression entered as a string (e.g. "3 + 5 * 2") using Python's eval safely. |
| 3 | Build a BMI calculator that categorizes the result and provides health advice based on WHO standards. |

---

## 02 · 🔀 Control Flow

### 🟢 Easy
| # | Question |
|---|----------|
| 1 | Print all even numbers from 1 to 50 using a for loop. |
| 2 | Write a while loop that keeps asking for a password until the user enters the correct one. |
| 3 | Print a multiplication table for a number entered by the user. |

### 🟡 Medium
| # | Question |
|---|----------|
| 1 | Write a program that prints a hollow right-angled triangle pattern of asterisks for a given height N. |
| 2 | Implement FizzBuzz from 1–100 with the twist: multiples of 7 print "Bazz". |
| 3 | Find all prime numbers up to 1000 using a nested loop (Sieve concept, without sets). |

### 🔴 Hard
| # | Question |
|---|----------|
| 1 | Print a diamond pattern where the widest row is at the center and both halves are mirrored, for any odd N. |
| 2 | Implement a number guessing game with 3 difficulty modes (easy/medium/hard) affecting attempts and hints. |
| 3 | Simulate an ATM: deposit, withdrawal, balance check with PIN verification and lockout after 3 wrong tries. |

---

## 03 · ⚙️ Functions

### 🟢 Easy
| # | Question |
|---|----------|
| 1 | Write a function that takes two numbers and returns both their sum and product. |
| 2 | Create a function with default parameters that greets a user with a customizable message and punctuation. |
| 3 | Write a lambda that checks if a number is odd and use it with filter() on a list. |

### 🟡 Medium
| # | Question |
|---|----------|
| 1 | Write a recursive Fibonacci function. Add memoization using a dictionary. |
| 2 | Create a function accepting *args of numbers and returning mean, median, and mode in a dictionary. |
| 3 | Implement a decorator that logs the function name, arguments, and return value every time it is called. |

### 🔴 Hard
| # | Question |
|---|----------|
| 1 | Implement the Tower of Hanoi recursively and count the number of moves for N disks. |
| 2 | Write a closure-based counter factory supporting increment, decrement, and reset with a configurable step size. |
| 3 | Build a function pipeline where each function's output is the next function's input, supporting both positional and keyword arguments. |

---

## 04 · 📋 Lists & Tuples

### 🟢 Easy
| # | Question |
|---|----------|
| 1 | Create a list of 10 numbers and find the sum, min, max, and average without using built-in functions. |
| 2 | Write a program to remove all duplicates from a list while preserving the original order. |
| 3 | Slice a list to get every 3rd element starting from index 1, then reverse the result. |

### 🟡 Medium
| # | Question |
|---|----------|
| 1 | Flatten a 2D list (list of lists) into a 1D list using a list comprehension. |
| 2 | Given two lists of equal length, create a list of tuples pairing corresponding elements, then sort by the second element. |
| 3 | Write a function that rotates a list to the right by k positions without using slicing more than once. |

### 🔴 Hard
| # | Question |
|---|----------|
| 1 | Implement your own version of the sorted() function using insertion sort, supporting a key function and reverse flag. |
| 2 | Given a matrix (list of lists), rotate it 90 degrees clockwise in-place using only list operations. |
| 3 | Build a function that takes a list and returns a list of all permutations without using itertools. |

---

## 05 · 📖 Dictionaries & Sets

### 🟢 Easy
| # | Question |
|---|----------|
| 1 | Count the frequency of each character in a string using a dictionary. |
| 2 | Write a program to find all common elements between two lists using sets. |
| 3 | Create a dictionary of squares for numbers 1–10 using a dict comprehension. |

### 🟡 Medium
| # | Question |
|---|----------|
| 1 | Given a list of words, group them by their length using a dictionary where keys are lengths. |
| 2 | Find the two numbers in a list that add up to a target sum using a dictionary for O(n) lookup. |
| 3 | Invert a dictionary (swap keys and values), handling duplicate values by collecting keys in a list. |

### 🔴 Hard
| # | Question |
|---|----------|
| 1 | Implement a simple LRU cache using an OrderedDict that evicts the least recently used item when full. |
| 2 | Find all anagram groups in a list of words: words that share the same sorted letters. |
| 3 | Build a word frequency counter that processes a large text, ignoring stopwords and punctuation, and returns the top-N words. |

---

## 06 · 🔤 Strings

### 🟢 Easy
| # | Question |
|---|----------|
| 1 | Write a function that checks if a string is a palindrome (ignoring case and spaces). |
| 2 | Count vowels, consonants, digits, and special characters in a given string. |
| 3 | Reverse the words in a sentence without reversing the letters within each word. |

### 🟡 Medium
| # | Question |
|---|----------|
| 1 | Write a function that compresses a string using run-length encoding (e.g., "aaabbc" → "a3b2c1"). |
| 2 | Extract all valid email addresses from a multi-line string using regex. |
| 3 | Format a list of names and scores into a right-aligned table with column headers. |

### 🔴 Hard
| # | Question |
|---|----------|
| 1 | Implement a simple template engine that replaces {{variable}} placeholders with dictionary values. |
| 2 | Write a function that validates a password: minimum 8 chars, at least 1 uppercase, 1 lowercase, 1 digit, 1 special character. |
| 3 | Parse a CSV line correctly, handling quoted fields that may contain commas and newlines. |

---

## 07 · 📦 Modules & Packages

### 🟢 Easy
| # | Question |
|---|----------|
| 1 | Use the datetime module to print today's date, current time, and calculate days until New Year. |
| 2 | Use the os and sys modules to print current directory, Python version, and list all .py files in a folder. |
| 3 | Read a JSON file, modify a value, and write it back using the json module. |

### 🟡 Medium
| # | Question |
|---|----------|
| 1 | Create a Python package with two modules, an __init__.py that exposes a unified API, and demonstrate importing it. |
| 2 | Use itertools to generate all combinations and permutations of a list and find the combination with the maximum sum. |
| 3 | Use the collections module to find the top-5 most common words in a text file. |

### 🔴 Hard
| # | Question |
|---|----------|
| 1 | Build a command-line tool using argparse that accepts file path, operation (word-count/line-count/char-count), and an optional --verbose flag. |
| 2 | Create a simple plugin system where Python files in a "plugins/" directory are auto-discovered and loaded. |
| 3 | Write a script that profiles another Python module using cProfile, outputs the top-10 slowest functions, and saves the report to a file. |

---

## 08 · 🏗️ OOP

### 🟢 Easy
| # | Question |
|---|----------|
| 1 | Create a BankAccount class with deposit, withdraw, and get_balance methods. Validate that balance never goes negative. |
| 2 | Implement a Rectangle class with width, height attributes and methods for area, perimeter, and __str__. |
| 3 | Create a Student class and a Classroom class. Classroom holds a list of Students and can compute class average grade. |

### 🟡 Medium
| # | Question |
|---|----------|
| 1 | Build an Animal class hierarchy: Animal → Dog → GuideDog. Each level adds attributes and overrides speak(). |
| 2 | Implement a Stack class using a list with push, pop, peek, is_empty methods and __len__, __str__ dunder methods. |
| 3 | Create a Temperature class with a value in Celsius; use @property to expose it as fahrenheit and kelvin too. |

### 🔴 Hard
| # | Question |
|---|----------|
| 1 | Implement a linked list class with append, prepend, delete, search, and __iter__ methods. |
| 2 | Build a generic Matrix class supporting +, *, transpose, and __repr__ using dunder methods. |
| 3 | Create a metaclass that automatically registers all subclasses and provides a factory method to instantiate them by name. |

---

## 09 · 🚨 Error Handling

### 🟢 Easy
| # | Question |
|---|----------|
| 1 | Write a function that safely divides two numbers, handling ZeroDivisionError and ValueError. |
| 2 | Create a program that reads an integer from the user, re-prompting until valid input is given. |
| 3 | Write a function to safely open and read a file, returning None if the file doesn't exist. |

### 🟡 Medium
| # | Question |
|---|----------|
| 1 | Create a custom exception hierarchy for a banking system: BankError → InsufficientFundsError and InvalidAmountError. |
| 2 | Implement a retry decorator that re-runs a function up to N times on exception, with exponential backoff. |
| 3 | Write a context manager class that times a code block and prints elapsed time on exit. |

### 🔴 Hard
| # | Question |
|---|----------|
| 1 | Build a robust CSV parser that handles missing files, malformed rows, encoding issues, and logs all errors. |
| 2 | Implement a connection pool context manager that limits concurrent connections and queues waiting requests. |
| 3 | Create a decorator that catches specified exceptions, logs them with full traceback, and returns a fallback value. |

---

## 10 · 📂 File I/O

### 🟢 Easy
| # | Question |
|---|----------|
| 1 | Write a program to count the number of lines, words, and characters in a text file. |
| 2 | Read a CSV file of student names and grades, compute the average, and write results to a new file. |
| 3 | Create a contact book that saves and loads contacts as JSON. |

### 🟡 Medium
| # | Question |
|---|----------|
| 1 | Build a log file parser that extracts ERROR lines, counts them by hour, and exports a summary CSV. |
| 2 | Use pathlib to recursively find all Python files in a directory, count lines of code (excluding comments/blanks), and display results. |
| 3 | Implement a file backup utility that copies files modified in the last N days to a backup folder, preserving directory structure. |

### 🔴 Hard
| # | Question |
|---|----------|
| 1 | Build a configuration manager that merges JSON config files (defaults < environment < user), supports nested keys via dot notation. |
| 2 | Create a CSV data processing pipeline: read large file in chunks, filter rows, transform columns, aggregate, write output. |
| 3 | Implement a file watcher that detects changes (create/modify/delete) in a directory and logs events with timestamps. |

---

## 11 · ⚡ Iterators & Generators

### 🟢 Easy
| # | Question |
|---|----------|
| 1 | Write a generator function that yields Fibonacci numbers indefinitely. |
| 2 | Create an iterator class for a countdown from N to 0. |
| 3 | Write a generator expression to compute the running sum of a list lazily. |

### 🟡 Medium
| # | Question |
|---|----------|
| 1 | Implement a generator pipeline: read lines from a file, filter blanks, strip whitespace, yield parsed CSV rows. |
| 2 | Create a generator that traverses a binary tree in level-order (BFS) without using a queue explicitly. |
| 3 | Use itertools.groupby to group a list of transactions by date and compute daily totals. |

### 🔴 Hard
| # | Question |
|---|----------|
| 1 | Build a lazy data processing pipeline using generators that can handle a CSV file too large to fit in memory. |
| 2 | Implement your own version of itertools.chain, islice, and takewhile from scratch using generators. |
| 3 | Write a coroutine-based pipeline using generator send() to push values through a chain of processing stages. |

---

## 12 · 🔁 Decorators & Context Managers

### 🟢 Easy
| # | Question |
|---|----------|
| 1 | Write a simple decorator that prints "before" and "after" around any function call. |
| 2 | Create a timer decorator using functools.wraps that measures and prints function execution time. |
| 3 | Implement a context manager using @contextlib.contextmanager that temporarily changes the working directory. |

### 🟡 Medium
| # | Question |
|---|----------|
| 1 | Build a decorator factory @validate that checks function arguments against type annotations before calling. |
| 2 | Implement a @memoize decorator that caches results in a dictionary, with an optional max_size argument. |
| 3 | Create a context manager that captures all print() output to a string instead of stdout. |

### 🔴 Hard
| # | Question |
|---|----------|
| 1 | Build a @singleton decorator that ensures only one instance of a class ever exists. |
| 2 | Implement a @rate_limit(calls, period) decorator that raises an error if the function is called too many times in a given period. |
| 3 | Create a plugin registry using a class decorator that auto-registers classes, supports categories, and provides a lookup API. |
