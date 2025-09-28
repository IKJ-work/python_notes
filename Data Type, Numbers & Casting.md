### **1. Python Data Types**

In programming, a **data type** is a classification that specifies which type of value a variable has and what operations can be performed on it. Python has various built-in data types, which can be grouped into two categories:

**1. Basic / Built-in Types:**

- **Text Type:** `str` (string)
    
- **Numeric Types:** `int`, `float`, `complex`
    
- **Boolean Type:** `bool` (True or False)
    
- **Sequence Types:** `list`, `tuple`, `range`
    
- **Mapping Type:** `dict` (dictionary)
    
- **Set Types:** `set`, `frozenset`
    
- **Binary Types:** `bytes`, `bytearray`, `memoryview` (used for handling raw binary data)
    
- **None Type:** `NoneType` (has only one value: `None`)
    

**2. How to Check a Variable's Type:**  
Use the `type()` function.

```python
x = 5
print(type(x)) # Output: <class 'int'>

name = "Alice"
print(type(name)) # Output: <class 'str'>

my_list = [1, 2, 3]
print(type(my_list)) # Output: <class 'list'>
```

### **2. Python Numbers**

Python has three primary numeric types for handling numbers: **integers**, **floating-point numbers**, and **complex numbers**.

|Type|Keyword|Description|Example|
|---|---|---|---|
|**Integer**|`int`|Whole numbers, positive or negative, without decimals.|`x = 5`, `y = -10`, `z = 0`|
|**Float**|`float`|Numbers, positive or negative, containing one or more decimals.|`x = 5.0`, `y = -3.14`, `z = 2.5e2` (which is 250.0)|
|**Complex**|`complex`|Numbers with a real and imaginary part, denoted by `j`.|`x = 3 + 5j`, `y = 2j`, `z = -1j`|

**Key Points and Operations:**

- You can convert from one type to another (see Casting below).
    
- Integers can be of any length, limited only by your computer's memory.
    
- Floats are approximations of real numbers. Sometimes this leads to precision issues.
```python
print(0.1 + 0.2) # Output: 0.30000000000000004
```

For complex numbers, you can access the `.real` and `.imag` parts.
```python
c = 3 + 5j
print(c.real) # Output: 3.0
print(c.imag) # Output: 5.0
```

**Random Number Generation:**  
While not a data type itself, you often work with numbers from the `random` module.
```python
import random

print(random.randrange(1, 10)) # Prints a random integer between 1 and 9
```

### **3. Python Casting**

**Casting** is the process of converting a variable from one data type to another. You do this using constructor functions: `int()`, `float()`, `str()`, etc.

This is essential when you need to perform operations on data that comes in as a different type (e.g., converting a string of numbers from user input into an integer so you can do math with it).

#### **1. `int()` - Constructs an integer number**

- From a **float**: Truncates (removes the decimals, rounding towards zero).
    
- From a **string**: The string must contain a whole number (e.g., `"10"`). It cannot have a decimal point.
```python
# From float
x = int(3.14)   # x becomes 3
y = int(-2.9)   # y becomes -2 (truncates towards zero)
print(x, y)     # Output: 3 -2

# From string
a = int("123")  # a becomes the integer 123
# b = int("10.5") # This would cause a ValueError
# c = int("hello") # This would cause a ValueError

# From boolean (less common but possible)
d = int(True)   # d becomes 1
e = int(False)  # e becomes 0
```

#### **2. `float()` - Constructs a float number**

- From an **integer**
    
- From a **string**: The string must represent a float or an integer.
```python
# From int
x = float(5)    # x becomes 5.0
print(x)        # Output: 5.0

# From string
a = float("4.2") # a becomes 4.2
b = float("3")   # b becomes 3.0
# c = float("abc") # This would cause a ValueError
```

#### **3. `str()` - Constructs a string**

- Can convert **any** data type into a human-readable string representation.
```python
# From int
x = str(10)     # x becomes the string "10"
print("The number is " + x) # Now you can concatenate

# From float
y = str(3.14)   # y becomes the string "3.14"

# From boolean
z = str(True)   # z becomes the string "True"
```

#### **4. Other Useful Casts**
```python
# bool() - Converts to a boolean (True or False)
# Generally, empty values (0, "", [], None) are False, others are True.
print(bool(0))     # Output: False
print(bool(15))    # Output: True
print(bool("Hi"))  # Output: True
print(bool(""))    # Output: False
print(bool([]))    # Output: False

# list() - Converts to a list
print(list("hello"))     # Output: ['h', 'e', 'l', 'l', 'o']
print(list((1, 2, 3)))   # Output: [1, 2, 3] (from a tuple)

# tuple() - Converts to a tuple
print(tuple([1, 2, 3]))  # Output: (1, 2, 3) (from a list)
```

**Why is Casting Important?**  
A very common use case is handling **user input**. The `input()` function always returns a string.
```python
# This code would cause a TypeError because you can't add a string and an integer.
# age = input("Enter your age: ")
# print("Next year you will be " + (age + 1))

# The correct way using casting:
age = input("Enter your age: ") # e.g., user types "25"
age_next_year = int(age) + 1    # Convert "25" to 25, then add 1
print(f"Next year you will be {age_next_year}") # Output: Next year you will be 26
```
