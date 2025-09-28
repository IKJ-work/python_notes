### **1. Python If ... Else**

The `if` statement is used for conditional execution. It allows your program to make decisions and execute different code blocks based on whether a condition is `True` or `False`.

#### **Basic Syntax**
```python
if condition:
    # code to execute if condition is True
elif another_condition:
    # code to execute if another_condition is True
else:
    # code to execute if none of the above conditions are True
```

- **`if`:** The mandatory starting point. Checks the first condition.
    
- **`elif`** (short for "else if"): Optional. Used to check multiple conditions in sequence. You can have zero, one, or many `elif` statements.
    
- **`else`:** Optional. A catch-all that runs if none of the previous conditions were met.
    

#### **Key Points:**

- **Indentation is crucial.** The colon `:` and the indented code block define what runs conditionally.
    
- Conditions are expressions that evaluate to `True` or `False` (e.g., comparisons `a > b`, checks `x in my_list`, or boolean variables `is_ready`).
    

#### **Examples**
```python
# Basic if
a = 10
if a > 5:
    print("a is greater than 5") # This will print

# if...else
temperature = 30
if temperature > 25:
    print("It's a hot day.")
else:
    print("It's not a hot day.")

# if...elif...else
grade = 85
if grade >= 90:
    print("Grade: A")
elif grade >= 80: # This condition is checked next
    print("Grade: B") # This will print
elif grade >= 70:
    print("Grade: C")
else:
    print("Grade: F")

# Nested if statements
num = 15
if num > 0:
    print("Positive number")
    if num % 2 == 0: # This 'if' is inside the first one
        print("and it's even")
    else:
        print("and it's odd")
else:
    print("Non-positive number")
```
OUTPUT
```text
a is greater than 5
It's a hot day.
Grade: B
Positive number
and it's odd
```

### **2. Python Match (Structural Pattern Matching)**

Introduced in Python 3.10, the `match` statement is a powerful alternative to long `if...elif...else` chains when checking the value of an expression. It's often compared to `switch` statements in other languages but is much more powerful.

#### **Basic Syntax**
```python
match subject:
    case pattern1:
        # action1
    case pattern2:
        # action2
    case _:
        # default action (wildcard)
```
#### **Key Points:**

- The `_` (underscore) is the **wildcard** pattern and acts as the `else` clause. It will match anything.
    
- It can match not just values but also **patterns** and **structures** of data (e.g., unpacking tuples/lists).
    

#### **Examples**
```python
# Simple value matching (like a switch case)
status_code = 404
match status_code:
    case 200:
        print("Success")
    case 404:
        print("Not Found") # This will print
    case 500:
        print("Server Error")
    case _:
        print("Unknown status code")

# Pattern matching with data unpacking
command = ["delete", "file.txt", "force"]
# command = ["move", "a.txt", "b.txt"]

match command:
    case ["exit"]:
        print("Exiting the program.")
    case ["delete", file_name]:
        print(f"Deleting {file_name} normally.")
    case ["delete", file_name, "force"]: # This pattern will match
        print(f"Force deleting {file_name}!") # This will print
    case ["move", source, dest]:
        print(f"Moving {source} to {dest}")
    case _:
        print("Unrecognized command")

# Matching with OR patterns (|)
match status_code:
    case 200 | 201 | 202:
        print("Action was successful")
    case 400 | 401 | 403:
        print("Client error")
    case 500 | 502:
        print("Server error")
    case _:
        print("Something else")
```


### **3. Python While Loops**

A `while` loop executes a set of statements **as long as a condition is true**. It's used when you don't know beforehand how many times you need to loop.

#### **Basic Syntax**
```python
while condition:
    # code to execute repeatedly
    # must eventually make the condition False!
```

**Warning:** It's crucial to include logic inside the loop that eventually makes the condition `False`. Otherwise, you will create an **infinite loop** that will run forever (or until you stop it).

#### **Examples**
```python
# Basic while loop
count = 5
while count > 0:
    print(count)
    count -= 1 # This is the crucial step to avoid an infinite loop
print("Blastoff!")
```
**Output:**
```text
5
4
3
2
1
Blastoff!
```

```python
# Using break and continue
while True: # This looks like an infinite loop!
    user_input = input("Enter 'quit' to exit: ")
    if user_input == 'quit':
        break # 'break' immediately exits the entire loop
    elif user_input == 'skip':
        continue # 'continue' skips the rest of this iteration, jumps back to 'while'
    print(f"You entered: {user_input}")
print("Goodbye!")
```

### **4. Python For Loops**

A `for` loop is used for **iterating over a sequence** (such as a list, tuple, dictionary, set, or string). It's more like an "iterator" in other languages than a classic C-style `for` loop.

#### **Basic Syntax**
```python
for item in sequence:
    # code to execute for each item
```

#### **The `range()` Function**

Often used with `for` loops to execute a block of code a specific number of times.

- `range(stop)`: Generates numbers from `0` to `stop-1`.
    
- `range(start, stop)`: Generates numbers from `start` to `stop-1`.
    
- `range(start, stop, step)`: Generates numbers from `start` to `stop-1`, incrementing by `step`.
    

#### **Examples**
```python
# Iterating over a list (most common)
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print(fruit)
# Output: apple, banana, cherry

# Iterating over a string
for char in "Hello":
    print(char)
# Output: H, e, l, l, o

# Using range() to loop a set number of times
for i in range(5): # i will be 0, 1, 2, 3, 4
    print(i)

for i in range(2, 6): # i will be 2, 3, 4, 5
    print(i)

for i in range(0, 10, 2): # i will be 0, 2, 4, 6, 8
    print(i)

# Iterating over a dictionary
person = {"name": "Alice", "age": 30, "city": "London"}
for key in person: # Iterates over keys
    print(key) # Output: name, age, city

for value in person.values(): # Iterates over values
    print(value) # Output: Alice, 30, London

for key, value in person.items(): # Iterates over key-value pairs
    print(f"{key}: {value}")
# Output: name: Alice, age: 30, city: London

# Using else with a for loop
# The else block runs after the loop finishes normally (not if it was stopped by 'break')
for i in range(3):
    print(i)
else:
    print("Loop finished successfully!") # This will print
```

#### **`break` and `continue` in For Loops**

These work exactly the same as in `while` loops.

- `break`: Exits the loop immediately.
    
- `continue`: Skips the rest of the current iteration and moves to the next item.
```python
for num in range(10):
    if num == 5:
        break # Stops the loop completely when num is 5
    if num % 2 == 0:
        continue # Skips the print() for even numbers
    print(num) # This will only print odd numbers less than 5
# Output: 1, 3
```

