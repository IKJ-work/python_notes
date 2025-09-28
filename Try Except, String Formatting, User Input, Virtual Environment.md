### **1. Python Try Except (Error Handling)**

The `try...except` block is used to handle exceptions (errors) gracefully. It prevents your program from crashing when an error occurs and allows you to define custom behavior for different error types.

#### **Basic Syntax**
```python
try:
    # Code that might cause an exception
    risky_operation()
except ExceptionType:
    # Code to execute if that specific exception occurs
    handle_error()
```

#### **Handling Specific Exceptions**

Always try to catch specific exceptions rather than using a general `except:`.
```python
try:
    numerator = int(input("Enter a numerator: "))
    denominator = int(input("Enter a denominator: "))
    result = numerator / denominator
    print(f"Result: {result}")

except ValueError:
    print("Error: Please enter valid integers!")
except ZeroDivisionError:
    print("Error: Cannot divide by zero!")
except Exception as e:
    print(f"An unexpected error occurred: {e}")
```

#### **The `else` and `finally` Clauses**

- **`else`:** Runs only if the `try` block **does not** raise an exception.
    
- **`finally`:** Runs **always**, whether an exception occurred or not. Perfect for cleanup code (like closing files).
```python
try:
    file = open("example.txt", "r")
    content = file.read()
    number = int(content)
except FileNotFoundError:
    print("File not found!")
except ValueError:
    print("File content is not a number!")
else:
    print(f"Success! The number is {number}")
finally:
    print("This always executes")
    file.close()  # Ensure file is always closed
```

#### **Raising Exceptions**

You can manually raise exceptions using the `raise` keyword.
```python
def validate_age(age):
    if age < 0:
        raise ValueError("Age cannot be negative!")
    elif age < 18:
        raise ValueError("Must be 18 or older!")
    else:
        print("Age is valid")

try:
    validate_age(-5)
except ValueError as e:
    print(e)  # Output: Age cannot be negative!
```

### **2. Python String Formatting**

String formatting lets you inject variables into strings. Python has several ways to do this.

#### **1. f-Strings (Formatted String Literals) - Modern & Preferred**

Introduced in Python 3.6. Prefix the string with `f` or `F` and embed expressions inside `{}`.
```python
name = "Alice"
age = 30
height = 1.65

# Basic f-string
greeting = f"Hello, my name is {name}."
print(greeting) # Output: Hello, my name is Alice.

# Expressions inside braces
info = f"{name} is {age} years old and {height:.2f} meters tall."
print(info) # Output: Alice is 30 years old and 1.65 meters tall.

# You can even call functions!
print(f"Name in uppercase: {name.upper()}") # Output: Name in uppercase: ALICE
```

#### **2. `str.format()` Method - Older, but still common**

Use `{}` as placeholders and pass variables to the `.format()` method.
```python
name = "Bob"
age = 25

# Basic formatting
text = "Hello, my name is {} and I am {} years old.".format(name, age)
print(text)

# Positional arguments
text = "Hello, {0}! You are {1} years old. Goodbye, {0}!".format(name, age)
print(text)

# Keyword arguments
text = "Hello, {name}! You are {age} years old.".format(name="Charlie", age=40)
print(text)
```

#### **3. %-formatting - Old Style (Avoid for new code)**

Similar to C's `printf()`.
```python
name = "David"
percent = 95.5
text = "Hello, %s! You scored %.1f percent." % (name, percent)
print(text) # Output: Hello, David! You scored 95.5 percent.
```

### **3. Python User Input**

The `input()` function is used to get data from the user. It always returns the input as a **string**.

#### **Basic Usage**
```python
name = input("Please enter your name: ")
print(f"Hello, {name}!")

# Example run:
# Please enter your name: Alice
# Hello, Alice!
```

#### **Converting Input**

Since `input()` returns a string, you often need to convert it to other data types.
```python
# Converting to an integer
age = int(input("How old are you? "))
print(f"Next year you will be {age + 1} years old.")

# Converting to a float
height = float(input("Enter your height in meters: "))
print(f"Your height is {height} meters.")

# This will cause a ValueError if the user doesn't enter a number!
# try:
#     age = int(input("How old are you? "))
# except ValueError:
#     print("Please enter a valid number!")
```

### **4. Python Virtual Environment**

A Virtual Environment is an isolated Python environment that allows you to manage dependencies for different projects separately. This prevents version conflicts between packages.

#### **Why Use a Virtual Environment?**

Imagine:

- **Project A** needs `Django==3.2`
    
- **Project B** needs `Django==4.0`
    

Without virtual environments, you can only have one version installed globally. With virtual environments, each project can have its own isolated version.

#### **Creating a Virtual Environment**

Python 3.3+ comes with the `venv` module.

1. **Navigate to your project directory:**
```bash
cd my_project
```

2.**Create the virtual environment:**
```bash
# On macOS/Linux
python3 -m venv myenv

# On Windows
python -m venv myenv
```

1. This creates a folder called `myenv` (you can name it anything) containing a clean Python installation.
    

#### **Activating the Virtual Environment**

- **On macOS/Linux:**
```bash
source myenv/bin/activate
```

- Your terminal prompt will change to show the environment name: `(myenv) $`
    
- **On Windows (Command Prompt):**
```
myenv\Scripts\activate.bat
```

- Prompt will change: `(myenv) C:\path\to\project>`
    
- **On Windows (PowerShell):**
```bash
myenv\Scripts\Activate.ps1
```

#### **Using the Virtual Environment**

Once activated, any Python or PIP commands will use the isolated environment.
```bash
# Install packages only for this project
(myenv) $ pip install django==3.2
(myenv) $ pip install requests

# See packages installed in this environment
(myenv) $ pip list

# Freeze dependencies to a requirements.txt file
(myenv) $ pip freeze > requirements.txt
```

The `requirements.txt` file will contain:
```bash
Django==3.2
requests==2.28.1
```

#### **Deactivating the Virtual Environment**

When you're done working on the project, simply run:
```bash
deactivate
```

Your terminal prompt will return to normal.

#### **Sharing Your Project**

You share the `requirements.txt` file, not the `myenv` folder. Others can create their own virtual environment and install the exact same dependencies with:
```bash
pip install -r requirements.txt
```

### **Summary**

|Concept|Purpose|Key Syntax/Command|
|---|---|---|
|**Try Except**|Handle errors gracefully|`try:`, `except ValueError:`, `finally:`|
|**String Formatting**|Inject variables into strings|`f"Hello {name}"` (f-strings)|
|**User Input**|Get data from the user|`input("Prompt: ")`|
|**Virtual Environment**|Isolate project dependencies|`python -m venv myenv`, `source myenv/bin/activate`|
