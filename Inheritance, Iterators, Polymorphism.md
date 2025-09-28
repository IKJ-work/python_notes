### **1. Python Inheritance**

Inheritance allows a **child class** (derived class) to inherit attributes and methods from a **parent class** (base class). This promotes code reusability and establishes a logical relationship between classes.

#### **Key Terminology:**

- **Parent Class (Base/Superclass):** The class being inherited from.
    
- **Child Class (Derived/Subclass):** The class that inherits from another class.
    

#### **Basic Syntax:**
```python
class ParentClass:
    # Parent class body
    pass

class ChildClass(ParentClass): # Specify the parent class in parentheses
    # Child class body
    pass
```
#### **Example: Basic Inheritance**
```python
# Parent Class
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return "Some generic animal sound"

# Child Class inheriting from Animal
class Dog(Animal):
    # Dog inherits the __init__ and speak methods from Animal
    pass

# Create a Dog object
my_dog = Dog("Rex")
print(my_dog.name)        # Output: Rex (inherited attribute)
print(my_dog.speak())     # Output: Some generic animal sound (inherited method)
```

#### **Method Overriding**

A child class can provide a specific implementation of a method that is already defined in its parent class. This is called **overriding**.
```python
class Dog(Animal):
    # Override the speak method
    def speak(self):
        return "Woof!"

class Cat(Animal):
    # Override the speak method
    def speak(self):
        return "Meow!"

my_dog = Dog("Rex")
my_cat = Cat("Whiskers")

print(my_dog.speak()) # Output: Woof! (Uses Dog's version)
print(my_cat.speak()) # Output: Meow! (Uses Cat's version)
```

#### **The `super()` Function**

`super()` is used to call a method from the parent class. It's especially useful when you override a method but still want to use the parent's functionality.
```python
class Dog(Animal):
    def __init__(self, name, breed):
        # Call the parent's __init__ method to set the name
        super().__init__(name)
        # Add a new attribute specific to Dog
        self.breed = breed

    def speak(self):
        return "Woof!"

my_dog = Dog("Rex", "German Shepherd")
print(my_dog.name)   # Output: Rex (from Animal)
print(my_dog.breed)  # Output: German Shepherd (from Dog)
```

#### **Types of Inheritance**

- **Single Inheritance:** A child class inherits from one parent class. (Example above)
    
- **Multiple Inheritance:** A child class inherits from more than one parent class.
```python
class LandAnimal:
    def walk(self):
        return "Walking on land"

class WaterAnimal:
    def swim(self):
        return "Swimming in water"

# Multiple Inheritance
class Frog(LandAnimal, WaterAnimal):
    pass

frog = Frog()
print(frog.walk()) # Output: Walking on land
print(frog.swim()) # Output: Swimming in water
```

### **2. Python Polymorphism**

Polymorphism means "many forms." It allows methods to do different things based on the object they are acting upon. In Python, polymorphism is achieved through **method overriding** and **duck typing**.

#### **Polymorphism with Inheritance (Method Overriding)**

This is the most common form. As shown in the inheritance example, the `speak()` method behaves differently for `Dog` and `Cat` objects, even though they are both called the same way.
```python
def animal_sound(animal_obj):
    print(animal_obj.speak())

animal_sound(Dog("Rex"))   # Output: Woof!
animal_sound(Cat("Fluffy")) # Output: Meow!
```

The same function `animal_sound()` works with different object types. This is polymorphism.

#### **Duck Typing**

Python uses "duck typing": _“If it walks like a duck and it quacks like a duck, then it must be a duck.”_ We don't check the type of an object; we only care about what methods or behaviors it has.
```python
class Car:
    def move(self):
        return "Driving on the road"

class Boat:
    def move(self):
        return "Sailing on the water"

class Airplane:
    def move(self):
        return "Flying in the air"

# This function is polymorphic.
# It doesn't care about the class, only that the object has a .move() method.
def travel(vehicle):
    print(vehicle.move())

# Pass different objects to the same function
travel(Car())       # Output: Driving on the road
travel(Boat())      # Output: Sailing on the water
travel(Airplane())  # Output: Flying in the air
```

### **3. Python Iterators**

An iterator is an object that allows you to traverse through all the elements of a collection (like a list, tuple, dictionary, or set), one at a time.

#### **Iterator Protocol**

An object is an iterator if it implements two methods:

1. `__iter__()`: Returns the iterator object itself. This is required for the `iter()` function.
    
2. `__next__()`: Returns the next item from the collection. When no more items are left, it must raise the `StopIteration` exception.
    

#### **How `for` Loops Really Work**

A `for` loop automatically creates an iterator object and calls `next()` on it until `StopIteration` is raised.
```python
my_list = [1, 2, 3]
# This for loop:
for item in my_list:
    print(item)

# Is equivalent to this:
my_iterator = iter(my_list) # Get an iterator object
try:
    while True:
        item = next(my_iterator) # Get the next item
        print(item)
except StopIteration:
    pass # Loop ends when StopIteration is raised
```

#### **Creating Your Own Iterator**

To make a class iterable, you define the `__iter__()` and `__next__()` methods.

**Example: An iterator that returns numbers from 10 down to 0:**
```python
class Countdown:
    def __init__(self, start):
        self.current = start

    def __iter__(self):
        # Must return the iterator object (which is itself)
        return self

    def __next__(self):
        if self.current < 0:
            # Important: Signal that iteration is complete
            raise StopIteration
        else:
            num = self.current
            self.current -= 1
            return num

# Using our custom iterator
countdown = Countdown(5)
for num in countdown:
    print(num) # Output: 5, 4, 3, 2, 1, 0
```

#### **Iterators are Lazy**

They compute the value only when `next()` is called. This makes them very memory efficient, especially for large or infinite sequences.

**Example: An Infinite Iterator**
```python
class InfiniteCounter:
    def __init__(self):
        self.num = 0

    def __iter__(self):
        return self

    def __next__(self):
        num = self.num
        self.num += 1
        return num

# Warning: This will run forever if you don't break out!
counter = InfiniteCounter()
# for num in counter:
#     print(num) # Will print 0, 1, 2, 3, ... forever!
```

### **Summary of the Concepts**

| Concept          | Core Idea                                                                                             | Python Implementation                    |
| ---------------- | ----------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| **Inheritance**  | A class can inherit attributes and methods from another class.                                        | `class Child(Parent):` and `super()`     |
| **Polymorphism** | The same interface (e.g., method name) can be used for different underlying forms (e.g., data types). | Method overriding and duck typing.       |
| **Iterators**    | An object that allows traversal through elements of a collection.                                     | `__iter__()` and `__``next__()` methods. |

