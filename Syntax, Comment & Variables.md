### **1. Python Syntax: The Basic Rules**

Python syntax refers to the set of rules that define how a Python program is written and interpreted. It's known for being very clean and readable.

**Key Characteristics:**

- **No Semicolons:** Lines of code do not end with a semicolon `;`. A newline character marks the end of a statement.
    
- **Indentation for Blocks:** Instead of curly braces `{}`, Python uses indentation (whitespace) to define blocks of code (like for functions, loops, and conditionals).
    
- **Case Sensitivity:** The language is case-sensitive. `myVariable`, `myvariable`, and `MYVARIABLE` are three different identifiers.
    

**Example:**

```python
# This is a correct code block
if 5 > 2:
    print("Five is greater than two!") # This indentation defines the block

# This will cause an error (IndentationError)
if 5 > 2:
print("Five is greater than two!")
```

### **2. Python Indentation**

Indentation is **not just for style** in Python; it is **mandatory** and **syntactically significant**. It tells Python which group of statements belongs to which code block.

- The number of spaces is up to you, but the **same block must use the same number of spaces**.
    
- The convention, and what is recommended by the style guide (PEP 8), is to use **4 spaces** per indentation level.
    
- **Never mix tabs and spaces.** This can cause errors that are hard to see. Most modern code editors are set to automatically insert 4 spaces when you press the Tab key.
    

**Example:**
```python
if True:
    print("This is inside the if block")
    print("This is also inside")
print("This is outside the if block") # This is not part of the 'if' block
```
**Output:**
```Text
This is inside the if block
This is also inside
This is outside the if block
```
### **3. Python Comments**

Comments are lines in your code that are ignored by the Python interpreter. They are used to explain code, make notes, or temporarily disable code.

- **Single-line comments:** Start with a hash symbol `#`.
    
- **Multi-line comments:** Python doesn't have a specific syntax for multi-line comments. Instead, you use a `#` on each line. Alternatively, you can use a **multi-line string** (triple quotes `"""` or `'''`). If it's not assigned to a variable, it will be ignored and act as a comment.
    

**Example:**

```python
# This is a single-line comment
print("Hello, World!") # This comment is after code

# This is a way to write
# a multi-line comment

"""
This is a multi-line string.
Since it's not assigned to a variable,
Python will read it but ignore it.
It acts as a comment.
"""
print("Program continues...")
```

### **4. Python Variables**

Variables are containers for storing data values. Unlike other languages like Java or C++, you do **not** need to declare a variable's type. A variable is created the moment you first assign a value to it.

- **Dynamic Typing:** Python figures out the data type (integer, string, etc.) automatically based on the value you assign.
    
- **Assignment:** Done using a single equals sign `=`.
    

**Example:**

```python
x = 5           # x is now an integer (int)
name = "John"   # name is now a string (str)
is_valid = True # is_valid is now a boolean (bool)
pi = 3.14       # pi is now a floating-point number (float)

print(x)
print(name)
```

### **5. Variable Names (Identifiers)**

Rules for naming variables (also called identifiers):

1. **Must start** with a letter (a-z, A-Z) or an underscore `_`.
    
2. **Cannot start** with a number.
    
3. **Can only contain** alpha-numeric characters (A-Z, a-z, 0-9) and underscores (A-z, 0-9, _).
    
4. **Case-sensitive** (`age`, `Age`, and `AGE` are three different variables).
    
5. **Cannot be** one of Python's [keywords](https://docs.python.org/3/reference/lexical_analysis.html#keywords) (e.g., `if`, `while`, `for`, `class`).
    

**Good vs. Bad Examples:**

```python
# Good variable names (clear and descriptive)
my_variable = "John"
age = 25
_user_input = "data"
camelCase = "also acceptable" # but snake_case is the Python standard

# Bad variable names (will cause errors)
2nd_name = "Smith"   # Error: starts with a number
my-variable = "John" # Error: contains a hyphen
class = "Math"       # Error: 'class' is a keyword
```
**Naming Conventions:**

- Use **snake_case**: Words are separated by underscores (e.g., `user_age`, `total_count`). This is the standard style for Python.
    
- Make names **meaningful** (e.g., `first_name` is better than `fn`).

### **6. Many Values to Multiple Variables**

Python allows you to assign values to multiple variables in one line.

```python
# Assign single values to multiple variables
a, b, c = "Apple", "Banana", "Cherry"
print(a) # Output: Apple
print(b) # Output: Banana

# Assign the same value to multiple variables
x = y = z = "Orange"
print(y) # Output: Orange
print(z) # Output: Orange
```

### **7. Output Variables**

The `print()` function is used to output variables. You can combine text and variables using commas `,` or more elegantly with **f-strings** (formatted string literals).

**Using Commas:**

```python
x = "awesome"
print("Python is " + x) # Using the + operator
# Output: Python is awesome

name = "John"
age = 36
print("My name is", name, "and I am", age, "years old.")
# Output: My name is John and I am 36 years old.
```
**Using f-strings (Recommended, modern way):**  
Preface the string with `f` or `F` and put variables inside curly braces `{}`.

```python
name = "John"
age = 36
print(f"My name is {name} and I am {age} years old.")
# Output: My name is John and I am 36 years old.

# You can also do operations inside the braces!
a = 5
b = 10
print(f"The sum of {a} and {b} is {a + b}.")
# Output: The sum of 5 and 10 is 15.
```

### **8. Global Variables**

- **Global Variable:** A variable created **outside** of a function. It belongs to the global scope and can be used by everyone, both inside and outside of functions.
    
- **Local Variable:** A variable created **inside** a function. It belongs to the local scope of that function and can only be used inside that function.
    

**Accessing a Global Variable Inside a Function:**  
You can _read_ a global variable from inside a function.

```python
x = "awesome" # This is a global variable

def my_func():
    print("Python is " + x) # We can access the global 'x'

my_func()
# Output: Python is awesome
```

**Creating a Local Variable with the Same Name:**  
If you create a variable inside a function with the same name, it becomes a local variable. The global variable remains unchanged

```python
x = "awesome" # Global

def my_func():
    x = "fantastic" # This is a new local variable
    print("Python is " + x) # Uses the local 'x'

my_func() # Output: Python is fantastic
print("Python is " + x) # Output: Python is awesome (global unchanged)
```

**The `global` Keyword:**  
If you want to **modify** a global variable from inside a function, use the `global` keyword.

```python
x = "awesome" # Global

def my_func():
    global x # Use the 'global' keyword to modify the global 'x'
    x = "fantastic" # Now this changes the global variable

my_func()
print("Python is " + x) # Output: Python is fantastic (global was changed)
```

