### **1. Python Strings**

Strings in Python are sequences of characters enclosed in single quotes `' '` or double quotes `" "`. They are **immutable**, meaning once created, the characters within them cannot be changed.
```python
my_string = "Hello, World!"
another_string = 'Python is fun!'
```

#### **Multiline Strings**

Use triple quotes (`''' '''` or `""" """`) for strings that span multiple lines.
```python
multi_line_string = """This is a string
that spans across
multiple lines."""
print(multi_line_string)
```

### **2. Slicing Strings**

You can return a **range of characters** (a substring) by using the **slice syntax**. The first character has index `0`.

**Syntax:** `string[start:stop:step]`

- `start`: Index to start extraction (**inclusive**). Default is `0`.
    
- `stop`: Index to end extraction (**exclusive**). Default is end of string.
    
- `step`: The step size/increment. Default is `1`. A step of `-1` reverses the string.
```python
text = "Hello, World!"

print(text[0:5])   # Gets from index 0 up to (but not including) 5 -> "Hello"
print(text[:5])    # Same as above -> "Hello" (start defaults to 0)
print(text[7:])    # Gets from index 7 to the end -> "World!"
print(text[-6:-1]) # Negative indexing: counts from the end -> "World"
print(text[::2])   # Gets every second character -> "Hlo ol!"
print(text[::-1])  # Reverses the string -> "!dlroW ,olleH"
```

### **3. Modify Strings**

Since strings are immutable, you cannot change them in place. Instead, you create **new strings** based on modifications of the original.
```python
original_string = "hello world"

# Convert to uppercase
upper_string = original_string.upper() # "HELLO WORLD"
print(upper_string)

# Convert to lowercase
lower_string = "HELLO".lower() # "hello"
print(lower_string)

# Remove whitespace from the beginning and end
strip_string = "   Hello   ".strip() # "Hello"
print(strip_string)

# Replace a substring
replace_string = original_string.replace("world", "Python") # "hello Python"
print(replace_string)
# The original string remains unchanged: "hello world"
```

### **4. String Concatenation**

To combine two or more strings into one, use the `+` operator.
```python
first_name = "Alice"
last_name = "Smith"

# Using the + operator
full_name = first_name + " " + last_name
print(full_name) # Output: Alice Smith

# Using f-strings (Formatted String Literals) - Modern & Preferred
age = 30
greeting = f"My name is {first_name} {last_name} and I am {age} years old."
print(greeting) # Output: My name is Alice Smith and I am 30 years old.

# You can also embed expressions inside f-strings
a = 5
b = 10
info = f"The sum of {a} and {b} is {a + b}."
print(info) # Output: The sum of 5 and 10 is 15.
```

### **5. Escape Characters**

To insert characters that are illegal in a string, use an escape character: a backslash `\`.

|Code|Result|Example|Output|
|---|---|---|---|
|`\'`|Single Quote|`print('It\'s sunny')`|`It's sunny`|
|`\"`|Double Quote|`print("She said \"Hello\"")`|`She said "Hello"`|
|`\\`|Backslash|`print("C:\\Users\\Name")`|`C:\Users\Name`|
|`\n`|New Line|`print("Hello\nWorld")`|`Hello`  <br>`World`|
|`\t`|Tab|`print("Hello\tWorld")`|`Hello World`|

### **6. String Methods**

Python has a set of built-in methods you can use on strings. They return a new string; they do not change the original.

|Method|Description|Example|Result|
|---|---|---|---|
|`.upper()`|Converts to uppercase|`"hello".upper()`|`"HELLO"`|
|`.lower()`|Converts to lowercase|`"HELLO".lower()`|`"hello"`|
|`.strip()`|Removes leading/trailing whitespace|`" hi ".strip()`|`"hi"`|
|`.replace(a, b)`|Replaces substring `a` with `b`|`"car".replace("c", "b")`|`"bar"`|
|`.split()`|Splits string into a list|`"hello world".split()`|`['hello', 'world']`|
|`.startswith(x)`|Returns `True` if string starts with `x`|`"hello".startswith("he")`|`True`|
|`.endswith(x)`|Returns `True` if string ends with `x`|`"world".endswith("ld")`|`True`|
|`.find(x)`|Returns index of first occurrence of `x`|`"hello".find("l")`|`2`|
|`.count(x)`|Counts occurrences of `x`|`"hello".count("l")`|`2`|`
```python
text = "Python Programming"
print(text.lower())        # python programming
print(text.find("Pro"))    # 7
print(text.count("m"))     # 2
```

### **7. Python Booleans**

Booleans represent one of two values: `True` or `False`. They are the result of **comparison** or **logical** operations.

**Boolean from Comparison (Evaluation):**
```python
print(10 > 9)   # True
print(10 == 9)  # False
print(10 < 9)   # False
```

**The `bool()` Function:**  
Any value can be evaluated to a Boolean context. Most values are `True`.

- **`False`** values: `None`, `False`, `0`, `""` (empty string), `[]` (empty list), `{}` (empty dict), `()` (empty tuple).
    
- **`True`** values: Almost anything else that is not empty or zero.
```python
print(bool("Hello")) # True
print(bool(15))      # True
print(bool([]))      # False
print(bool(0))       # False
```

### **8. Python Operators**

Operators are used to perform operations on variables and values.

#### **1. Arithmetic Operators**

|Operator|Name|Example|Result|
|---|---|---|---|
|`+`|Addition|`5 + 3`|`8`|
|`-`|Subtraction|`5 - 3`|`2`|
|`*`|Multiplication|`5 * 3`|`15`|
|`/`|Division|`15 / 3`|`5.0` (float)|
|`%`|Modulus (Remainder)|`5 % 2`|`1`|
|`**`|Exponentiation (Power)|`2 ** 3`|`8`|
|`//`|Floor Division (Rounds down)|`15 // 2`|`7`|

#### **2. Assignment Operators**

Assign values to variables. `x = 5` is a simple assignment.

|Operator|Example|Same As|
|---|---|---|
|`+=`|`x += 3`|`x = x + 3`|
|`-=`|`x -= 3`|`x = x - 3`|
|`*=`|`x *= 3`|`x = x * 3`|
|`/=`|`x /= 3`|`x = x / 3`|

#### **3. Comparison Operators**

Compare two values. **Return a Boolean (`True` or `False`)**.

|Operator|Name|Example|
|---|---|---|
|`==`|Equal|`5 == 3` -> `False`|
|`!=`|Not equal|`5 != 3` -> `True`|
|`>`|Greater than|`5 > 3` -> `True`|
|`<`|Less than|`5 < 3` -> `False`|
|`>=`|Greater than or equal|`5 >= 5` -> `True`|
|`<=`|Less than or equal|`5 <= 3` -> `False`|

#### **4. Logical Operators**

Combine conditional statements.

|Operator|Description|Example|
|---|---|---|
|`and`|Returns `True` if **both** statements are true|`x < 5 and x > 3`|
|`or`|Returns `True` if **one** of the statements is true|`x < 5 or x > 10`|
|`not`|Reverse the result, returns `False` if the result is true|`not(5 > 3)` -> `False`|

**Example:**
```python
x = 5
print(x > 3 and x < 10) # True (both are True)
print(x > 3 or x < 4)   # True (one is True)
print(not(x > 3))       # False (reverses the True result)
```

#### **5. Identity Operators (`is` / `is not`)**

Compare the **memory locations** of two objects (if they are the exact same object). Not the same as `==` which compares values.
```python
a = [1, 2, 3]
b = [1, 2, 3]
c = a

print(a == b) # True (values are the same)
print(a is b) # False (they are two different objects in memory)
print(a is c) # True (c points to the exact same object as a)
```

#### **6. Membership Operators (`in` / `not in`)**

Check if a sequence (like a string, list, or tuple) is present in an object.
```python
fruits = ["apple", "banana"]
print("banana" in fruits)    # True
print("orange" not in fruits) # True

text = "Hello World"
print("Hello" in text) # True
```

