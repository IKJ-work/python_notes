### **1. Python Scope**

Scope refers to the region of a program where a variable is recognized and can be accessed. Python has four main types of scope, following the **LEGB rule**.

#### **The LEGB Rule**

Python resolves names in this order:

1. **L:** **Local** - Inside the current function
    
2. **E:** **Enclosing** - In the scope of any enclosing functions (like in nested functions)
    
3. **G:** **Global** - At the top level of the module (script)
    
4. **B:** **Built-in** - In the special built-in module
    

#### **1. Local Scope**

Variables defined inside a function. They are created when the function is called and destroyed when the function exits.
```python
def my_func():
    x = 10  # Local variable
    print(x)

my_func() # Output: 10
# print(x) # This would cause a NameError: name 'x' is not defined
```

#### **2. Enclosing (Nonlocal) Scope**

Variables in the scope of enclosing functions. This occurs with **nested functions**.
```python
def outer_func():
    y = 20  # Enclosing (nonlocal) variable

    def inner_func():
        print(y)  # inner_func can access the variable from outer_func

    inner_func()

outer_func() # Output: 20
```

#### **3. Global Scope**

Variables defined at the top level of a script or declared with the `global` keyword. They are accessible throughout the module.
```python
z = 30  # Global variable

def my_func():
    print(z)  # Function can access the global variable

my_func() # Output: 30
print(z)   # Output: 30
```

#### **4. Built-in Scope**

This is the widest scope. It contains names like `print()`, `len()`, `str()`, `list()`, etc. These are pre-defined and available anywhere.

#### **The `global` and `nonlocal` Keywords**

- **`global`:** Used to modify a global variable from inside a function.
    
- **`nonlocal`:** Used to modify a variable in the enclosing (nonlocal) scope from inside a nested function.
```python
# Using 'global'
counter = 0

def increment():
    global counter  # Now we can modify the global 'counter'
    counter += 1

increment()
print(counter)  # Output: 1

# Using 'nonlocal'
def outer():
    count = 0

    def inner():
        nonlocal count  # Refers to the 'count' in the enclosing (outer) function
        count += 1
        return count

    return inner()

result = outer()
print(result)  # Output: 1
```
**Key Takeaway:** Variables are looked up in the order **Local -> Enclosing -> Global -> Built-in (LEGB)**. You can _read_ from a higher scope, but to _modify_ it, you need to use `global` or `nonlocal`.

### **2. Python Modules**

A module is simply a file containing Python code (functions, classes, variables). It allows you to logically organize your code and promotes reusability.

#### **Creating and Using a Module**

1. **Create a file named `mymodule.py`**
```python
# mymodule.py
def greet(name):
    return f"Hello, {name}!"

pi = 3.14159
```

2. **Import and use it in another file**
```python
# main.py
import mymodule

message = mymodule.greet("Alice")
print(message)        # Output: Hello, Alice!
print(mymodule.pi)    # Output: 3.14159
```

#### **Different Ways to Import**
```python
# 1. Import the whole module (use module_name.thing)
import math
print(math.sqrt(16)) # Output: 4.0

# 2. Import specific things from a module
from math import sqrt, pi
print(sqrt(16)) # No need to use 'math.' prefix
print(pi)

# 3. Import everything from a module (NOT recommended)
# from math import *
# print(sqrt(16))

# 4. Import with an alias (very common for large module names)
import numpy as np
import pandas as pd
from math import sqrt as square_root

print(np.array([1, 2, 3]))
print(square_root(25))
```

#### **The `__name__` Variable**

Every Python module has a built-in attribute called `__name__`. Its value depends on how the file is being run.

- If the module is being run **directly**, `__name__` is set to `'__main__'`.
    
- If the module is being **imported**, `__name__` is set to the **module's name**.
    

This is used to execute code only when the file is run directly, not when it's imported.

**Example:**
```python
# mymodule.py
def my_function():
    print("This is a function.")

if __name__ == "__main__":
    # This code will only run if this file is executed directly
    print("This script is being run directly.")
    my_function()
```

```bash
# If you run: python mymodule.py
# Output:
# This script is being run directly.
# This is a function.

# If you import it in another file, the code under if __name__... does not run.
```

### **3. Python Math Module**

The `math` module provides access to mathematical functions and constants. It is part of Python's standard library, so you don't need to install it separately.

#### **Importing the Module**
```python
import math
```

#### **Important Math Constants**
```python
print(math.pi)   # Output: 3.141592653589793 (π)
print(math.e)    # Output: 2.718281828459045 (Euler's number)
print(math.tau)  # Output: 6.283185307179586 (τ, 2π)
print(math.inf)  # Output: inf (Infinity)
print(math.nan)  # Output: nan (Not a Number)
```

#### **Common Math Functions**

**1. Number Theoretic and Representation Functions:**
```python
# Ceiling and Floor
print(math.ceil(4.2))   # Output: 5 (smallest integer >= x)
print(math.floor(4.9))  # Output: 4 (largest integer <= x)

# Absolute value (always returns a float)
print(math.fabs(-10))   # Output: 10.0

# Factorial
print(math.factorial(5)) # Output: 120 (5*4*3*2*1)

# Square root
print(math.sqrt(25))     # Output: 5.0

# Greatest Common Divisor (GCD)
print(math.gcd(12, 18)) # Output: 6
```

**2. Power and Logarithmic Functions:**
```python
# Power
print(math.pow(2, 3))   # Output: 8.0 (2 raised to the power of 3)

# Exponential (e^x)
print(math.exp(2))      # Output: ~7.389 (e^2)

# Logarithms
print(math.log(100))         # Output: ~4.605 (natural log, base e)
print(math.log(100, 10))     # Output: 2.0 (log base 10 of 100)
print(math.log10(100))       # Output: 2.0 (log base 10)
print(math.log2(8))          # Output: 3.0 (log base 2)
```

**3. Trigonometric Functions:**

- **Note:** These functions take angles in **radians**, not degrees.
    
- Use `math.radians()` to convert degrees to radians.
    
- Use `math.degrees()` to convert radians to degrees.
```python
# Convert degrees to radians
angle_in_degrees = 90
angle_in_radians = math.radians(angle_in_degrees)
print(angle_in_radians) # Output: ~1.5708 (π/2)

# Sine, Cosine, Tangent
print(math.sin(angle_in_radians))  # Output: 1.0 (sin of 90°)
print(math.cos(angle_in_radians))  # Output: ~0.0 (cos of 90°)
print(math.tan(math.radians(45)))  # Output: ~1.0 (tan of 45°)

# Inverse Trigonometric Functions (return result in radians)
print(math.degrees(math.asin(1)))  # Output: 90.0
```

**4. Hyperbolic Functions:**
```python
print(math.sinh(1))  # Hyperbolic sine
print(math.cosh(1))  # Hyperbolic cosine
print(math.tanh(1))  # Hyperbolic tangent
```

**5. Special Functions:**
```python
# Distance between two points (Euclidean distance)
point1 = (1, 1)
point2 = (4, 5)
distance = math.dist(point1, point2)
print(distance) # Output: 5.0

# Hypotenuse (sqrt(x*x + y*y))
print(math.hypot(3, 4)) # Output: 5.0
```


