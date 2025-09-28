### **1. Python Functions**

A function is a block of reusable code that performs a specific task. Functions help break our program into smaller, modular chunks, making it more organized and manageable.

#### **Key Concepts:**

- **`def` keyword:** Used to define a function.
    
- **Parameters:** Variables listed inside the parentheses in the function definition.
    
- **Arguments:** Values passed to the function when it is called.
    
- **`return` statement:** Used to exit a function and optionally pass back an expression to the caller. If no `return` is specified, the function returns `None`.
    

#### **Defining and Calling a Function**
```python
# Defining the function
def greet(name):  # 'name' is a parameter
    """This function greets the person passed in."""
    return f"Hello, {name}!"

# Calling the function
message = greet("Alice")  # 'Alice' is an argument
print(message)  # Output: Hello, Alice!
```
#### **Types of Arguments**

1. **Positional Arguments:** Must be in the same order as the parameters.
    
2. **Keyword Arguments:** Identified by the parameter name. Order doesn't matter.
    
3. **Default Arguments:** Assume a default value if no argument is provided.
```python
def describe_pet(animal_type, pet_name): # Positional
    print(f"I have a {animal_type} named {pet_name}.")

describe_pet('hamster', 'Harry') # Correct order
describe_pet('Harry', 'hamster') # Illogical output

# Using Keyword Arguments (order doesn't matter)
describe_pet(animal_type='hamster', pet_name='Harry')
describe_pet(pet_name='Harry', animal_type='hamster')

# Default Parameter Value
def describe_pet(pet_name, animal_type='dog'): # 'dog' is default
    print(f"I have a {animal_type} named {pet_name}.")

describe_pet(pet_name='Willie') # Uses default type 'dog'
describe_pet('Willie')          # Also uses default
describe_pet('Lizzy', 'iguana') # Overrides the default
```

#### **`*args` and `**kwargs` (Variable-Length Arguments)**

- **`*args`** (Non-Keyword Arguments): Allows you to pass a variable number of positional arguments. Inside the function, `args` is a **tuple**.
    
- **`**kwargs`** (Keyword Arguments): Allows you to pass a variable number of keyword arguments. Inside the function, `kwargs` is a **dictionary**.
```python
def variable_length_args(*args, **kwargs):
    print(f"Positional arguments (tuple): {args}")
    print(f"Keyword arguments (dict): {kwargs}")

variable_length_args(1, 2, 3, name='Alice', age=30, city='London')
```
**Output:**
```text
Positional arguments (tuple): (1, 2, 3)
Keyword arguments (dict): {'name': 'Alice', 'age': 30, 'city': 'London'}
```

#### **The `return` Statement**

A function can return any type of object, and you can return multiple values (which are packed into a tuple).
```python
def square_and_cube(x):
    square = x ** 2
    cube = x ** 3
    return square, cube  # Returns a tuple: (square, cube)

result = square_and_cube(3)
print(result)  # Output: (9, 27)

# Unpack the returned tuple
sq, cu = square_and_cube(4)
print(sq, cu)  # Output: 16 64
```

### **2. Python Lambda Functions**

A lambda function is a small, **anonymous** (unnamed) function defined using the `lambda` keyword. It can take any number of arguments but can only have one expression.

#### **Syntax**

`lambda arguments: expression`

#### **Key Characteristics:**

- **Anonymous:** They are not bound to a name unless assigned to a variable.
    
- **Single Expression:** They are restricted to a single expression; they cannot use statements or annotations.
    
- **Typically used for short, simple operations** that are convenient to define at the point where they are called (often with functions like `map()`, `filter()`, `sorted()`).
    

#### **Examples**
```python
# A regular function
def square(x):
    return x * x

# The equivalent lambda function
square_lambda = lambda x: x * x

print(square(5))          # Output: 25
print(square_lambda(5))   # Output: 25

# Lambda is often used inline, not assigned to a variable
# Example 1: With sorted() to customize sorting
points = [(1, 2), (3, 1), (5, 0)]
# Sort by the second element (index 1) of each tuple
sorted_points = sorted(points, key=lambda point: point[1])
print(sorted_points)  # Output: [(5, 0), (3, 1), (1, 2)]

# Example 2: With filter() to select items from a list
numbers = [1, 2, 3, 4, 5, 6]
even_numbers = list(filter(lambda x: x % 2 == 0, numbers))
print(even_numbers)  # Output: [2, 4, 6]

# Example 3: With map() to apply a function to every item
numbers = [1, 2, 3, 4]
squared = list(map(lambda x: x ** 2, numbers))
print(squared)  # Output: [1, 4, 9, 16]
```

### **3. Python Decorators**

Decorators are one of the most powerful and elegant features in Python. They are functions that **modify the behavior of another function** without permanently changing it. They provide a simple syntax for calling **higher-order functions**.

#### **Core Concept: Functions are Objects**

In Python, functions are **first-class objects**. This means they can be:

- Passed as arguments to other functions.
    
- Returned from other functions.
    
- Assigned to variables.
    

This is the fundamental idea that makes decorators possible.

#### **How a Simple Decorator Works**

A decorator takes a function, adds some functionality to it, and returns it.

```python
# 1. Define a decorator function
def my_decorator(func):
    def wrapper():
        print("Something is happening BEFORE the function is called.")
        func()  # This calls the original function
        print("Something is happening AFTER the function is called.")
    return wrapper  # Return the new, modified function

# 2. Apply the decorator using the @ syntax ("pie syntax")
@my_decorator
def say_hello():
    print("Hello!")

# 3. Call the decorated function
say_hello()
```
**Output:**
```text
Something is happening BEFORE the function is called.
Hello!
Something is happening AFTER the function is called.
```

**What happened?**  
The `@my_decorator` syntax is just **syntactic sugar** for this:  
`say_hello = my_decorator(say_hello)`

It takes the original `say_hello` function, passes it to `my_decorator`, and `my_decorator` returns the `wrapper` function. Now, the name `say_hello` points to the `wrapper` function, which adds extra behavior around the original function call.

#### **Decorators for Functions with Arguments**

The wrapper function inside the decorator must be able to handle any arguments the original function might have. We use `*args` and `**kwargs` for this.
```python
def smart_divide(func):
    def wrapper(*args, **kwargs):
        print("I am going to divide", args[0], "by", args[1])
        if args[1] == 0:
            print("Whoops! Cannot divide by zero!")
            return
        return func(*args, **kwargs) # Call the original function with its arguments
    return wrapper

@smart_divide
def divide(a, b):
    return a / b

print(divide(10, 2))
# Output:
# I am going to divide 10 by 2
# 5.0

print(divide(10, 0))
# Output:
# I am going to divide 10 by 0
# Whoops! Cannot divide by zero!
# None
```

#### **Real-World Use Cases for Decorators**

Decorators are extremely useful for:

- **Logging:** Logging function calls and their arguments.
    
- **Timing:** Measuring the execution time of a function.
    
- **Authentication:** Checking if a user is logged in before executing a function (common in web frameworks like Flask/Django).
    
- **Caching/Memoization:** Storing the results of expensive function calls to avoid repeated calculation.
    

**Example: A Timing Decorator**
```python
import time

def timer(func):
    def wrapper(*args, **kwargs):
        start_time = time.perf_counter()
        result = func(*args, **kwargs)  # Execute the function
        end_time = time.perf_counter()
        run_time = end_time - start_time
        print(f"Finished {func.__name__!r} in {run_time:.4f} secs")
        return result
    return wrapper

@timer
def long_running_function(n):
    for i in range(n):
        sum([i**2 for i in range(10000)])

long_running_function(5)
# Output: Finished 'long_running_function' in 0.0123 secs
```

