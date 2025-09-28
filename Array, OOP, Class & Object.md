### **1. Python Arrays**

**Important Note:** In Python, the term "array" can be confusing. We usually use **lists**. However, Python has a dedicated `array` module for more efficient storage of basic data types (like numbers).

#### **Lists vs. Arrays from the `array` module**

|Feature|List|Array (`import array`)|
|---|---|---|
|**Data Types**|Can hold **any** data type (heterogeneous)|Can hold **only one** data type (homogeneous)|
|**Performance**|Slower for numerical operations|Faster and more memory-efficient for large numbers|
|**Functionality**|Many built-in methods (`.append()`, `.pop()`, etc.)|Fewer methods, focused on storage|
|**Use Case**|General-purpose collection|Performance-critical numerical data (when not using NumPy)|

#### **Using the `array` module**

You must specify a **type code** when creating an array. Common type codes:

- `'i'`: signed integer (2 bytes)
    
- `'f'`: float (4 bytes)
    
- `'d'`: double/float (8 bytes)
    
- `'I'`: unsigned integer
```python
import array

# Create an array of integers
my_array = array.array('i', [1, 2, 3, 4, 5])
print(my_array) # Output: array('i', [1, 2, 3, 4, 5])
print(type(my_array)) # Output: <class 'array.array'>

# Create an array of floats
float_array = array.array('f', [1.0, 2.5, 3.14])
print(float_array) # Output: array('f', [1.0, 2.5, 3.140000104904175])
```
**Note:** For serious numerical work, everyone uses the **NumPy library** (`numpy.ndarray`), which is far more powerful and efficient than the built-in `array` module.

### **2. Array Methods**

Both lists and arrays from the `array` module share some common methods. Here are the most important ones:

#### **Core Methods for Lists/Arrays**

|Method|Description|Example|
|---|---|---|
|`.append(x)`|Adds an item `x` to the end|`arr.append(6)`|
|`.extend(iterable)`|Adds all items from an iterable (list, array)|`arr.extend([7, 8])`|
|`.insert(i, x)`|Inserts item `x` at position `i`|`arr.insert(0, 0)` // adds 0 at start|
|`.remove(x)`|Removes the first item with value `x`|`arr.remove(3)`|
|`.pop([i])`|Removes & returns item at position `i` (default last)|`x = arr.pop()` or `x = arr.pop(0)`|
|`.index(x)`|Returns index of the first item with value `x`|`i = arr.index(4)`|
|`.count(x)`|Returns the number of times `x` appears|`c = arr.count(2)`|
|`.reverse()`|Reverses the order of items **in place**|`arr.reverse()`|
|`.copy()`|Returns a shallow copy of the list/array|`new_arr = arr.copy()`|

**Example with a List (most common):**
```python
my_list = [1, 2, 3]

my_list.append(4)       # [1, 2, 3, 4]
my_list.insert(1, 1.5)  # [1, 1.5, 2, 3, 4]
my_list.remove(2)       # [1, 1.5, 3, 4]
popped = my_list.pop()  # popped = 4, my_list = [1, 1.5, 3]
index = my_list.index(1.5) # index = 1
my_list.reverse()       # [3, 1.5, 1]

print(my_list)
```

### **3. Python OOP (Object-Oriented Programming)**

OOP is a programming paradigm that uses "objects" to design software. Objects are created from "classes" which act as blueprints.

**The Four Main Principles of OOP:**

1. **Encapsulation:** Bundling of data (attributes) and methods (functions) that operate on that data into a single unit (object). Access can be restricted.
    
2. **Abstraction:** Hiding the complex internal implementation details and showing only the essential features.
    
3. **Inheritance:** Allowing a new class (child) to inherit attributes and methods from an existing class (parent). This promotes code reusability.
    
4. **Polymorphism:** Meaning "many forms." It allows methods to do different things based on the object it is acting upon. (e.g., a `draw()` method will behave differently for a `Circle` object vs. a `Square` object).
    

---

### **4. Python Classes and Objects**

#### **Class: A Blueprint**

A class is a user-defined data type. It defines the attributes (data) and methods (functions) that the objects created from it will have.

**Syntax:**
```python
class ClassName:
    # Class attributes (shared by all objects)
    class_attr = "I am a class attribute"

    # Initializer / Constructor Method
    def __init__(self, param1, param2): # 'self' refers to the instance
        # Instance attributes (unique to each object)
        self.param1 = param1
        self.param2 = param2

    # Instance Method
    def instance_method(self):
        return f"Values: {self.param1}, {self.param2}"
```

#### **Object: An Instance of a Class**

An object is a specific instance created from a class. You can create multiple objects from one class.

**Creating an Object (Instantiation):**
```python
# Create an object of class 'ClassName'
my_object = ClassName("arg1", "arg2")
```

#### **The `__init__()` Method and `self`**

- The `__init__()` method is automatically called when a new object is created. It's used to initialize the object's attributes.
    
- The `self` parameter is a reference to the **current instance** of the class. It must be the first parameter of any instance method. It's how the object accesses its own attributes and methods.
    

#### **Detailed Example: Creating a `Car` Class**
```python
class Car:
    # Class Attribute (shared by all cars)
    wheels = 4

    # The Initializer Method
    def __init__(self, brand, model, year):
        # Instance Attributes (unique to each car)
        self.brand = brand
        self.model = model
        self.year = year
        self.is_running = False # Default value

    # Instance Method
    def start_engine(self):
        self.is_running = True
        return f"The {self.brand} {self.model}'s engine is now running."

    def stop_engine(self):
        self.is_running = False
        return "Engine stopped."

    def car_info(self):
        return f"{self.year} {self.brand} {self.model} with {Car.wheels} wheels." # Note: Using ClassName.attribute for class attr

# Creating Objects (Instances)
car1 = Car("Toyota", "Corolla", 2022)
car2 = Car("Tesla", "Model S", 2023)

# Accessing Attributes
print(car1.brand)   # Output: Toyota (Instance Attribute)
print(Car.wheels)   # Output: 4 (Class Attribute)
print(car1.wheels)  # Output: 4 (Instance can also access class attr)

# Calling Methods
print(car1.start_engine()) # Output: The Toyota Corolla's engine is now running.
print(car1.is_running)     # Output: True
print(car2.car_info())     # Output: 2023 Tesla Model S with 4 wheels.
```

#### **The `__str__()` Method**

This special method returns a readable string representation of the object. It's called by the `print()` function and `str()`.
```python
class Car:
    def __init__(self, brand, model):
        self.brand = brand
        self.model = model

    def __str__(self):
        return f"{self.brand} {self.model}"

my_car = Car("Ford", "Mustang")
print(my_car) # Output: Ford Mustang (calls __str__ automatically)
# Without __str__: <__main__.Car object at 0x7f8b1a0b4d30>
```

#### **Modifying and Deleting Object Properties**
```python
car1 = Car("Nissan", "Altima")
car1.model = "Leaf" # Modify an attribute
print(car1.model)   # Output: Leaf

del car1.model      # Delete the model attribute
# print(car1.model) # This would now cause an AttributeError

del car1            # Delete the entire object
```


