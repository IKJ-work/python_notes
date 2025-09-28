### **1. Python Lists**

A list is an **ordered, mutable** (changeable), and **indexed** collection of items. It allows duplicate members. Items are enclosed in square brackets `[]`.

**Key Characteristics:**

- **Ordered:** Items have a defined order, and that order will not change.
    
- **Mutable:** Items can be added, removed, or changed after the list is created.
    
- **Indexed:** Items are accessed by their index (position), starting from `0`.
    
- **Heterogeneous:** Can contain items of different data types (integers, strings, other lists, etc.).
    

#### **Creation & Access**
```python
# Creating a List
my_list = ["apple", "banana", "cherry", 42, 3.14, True]
empty_list = []
list_with_constructor = list(("apple", "banana")) # note the double parentheses

# Accessing Items (Zero-based indexing)
print(my_list[0])   # Output: "apple" (first item)
print(my_list[-1])  # Output: True (last item)
print(my_list[2:5]) # Output: ['cherry', 42, 3.14] (Slicing)

# Checking if an item exists
if "banana" in my_list:
    print("Yes, 'banana' is in the list")
```

#### **Modifying a List (Mutability)**
```python
# Change an item
my_list[1] = "blackcurrant" # Changes "banana" to "blackcurrant"

# Add items
my_list.append("orange")     # Adds 'orange' to the end
my_list.insert(1, "mango")   # Inserts 'mango' at index 1
my_list.extend(["grape", "pineapple"]) # Adds multiple items to the end

# Remove items
my_list.remove("cherry")     # Removes the first occurrence of "cherry"
popped_item = my_list.pop()  # Removes and returns the last item
popped_item = my_list.pop(1) # Removes and returns the item at index 1
del my_list[0]               # Removes the item at index 0
# del my_list                # Deletes the entire list
my_list.clear()              # Empties the list, result: []

# Other useful methods
my_list = ["apple", "banana", "cherry"]
copy_list = my_list.copy()   # Creates a shallow copy
new_list = my_list + copy_list # Concatenation
my_list.reverse()            # Reverses the list in place
my_list.sort()               # Sorts the list in place (alphanumerically)
```

#### **List Comprehensions (Elegant Creation)**

A concise way to create lists.
```python
# Traditional way
squares = []
for x in range(10):
    squares.append(x**2)
print(squares) # [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

# Using a list comprehension
squares = [x**2 for x in range(10)]
print(squares) # [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

# With a condition
even_squares = [x**2 for x in range(10) if x % 2 == 0]
print(even_squares) # [0, 4, 16, 36, 64]
```

### **2. Python Tuples**

A tuple is an **ordered, immutable** (unchangeable), and **indexed** collection of items. It allows duplicate members. Items are enclosed in parentheses `()`.

**Key Characteristics:**

- **Ordered & Indexed:** Just like lists.
    
- **Immutable:** Cannot add, remove, or change items after creation. This makes them **faster** than lists.
    
- **Use Case:** Perfect for representing fixed collections of items (e.g., days of the week, coordinates `(x, y)`).
    

#### **Creation & Access**
```python
# Creating a Tuple
my_tuple = ("apple", "banana", "cherry")
single_item_tuple = ("apple",) # COMMA IS REQUIRED for single item
not_a_tuple = ("apple")        # This is just a string
empty_tuple = ()
tuple_with_constructor = tuple(("apple", "banana"))

# Accessing items works exactly like lists.
print(my_tuple[1]) # Output: "banana"

# You cannot change it
# my_tuple[1] = "blackcurrant" # This will raise a TypeError

# But you can reassign the entire variable
my_tuple = ("new", "tuple", "values") # This is allowed
```

#### **Packing and Unpacking**
```python
# Packing: Creating a tuple by assigning values
fruits = ("apple", "banana", "cherry")

# Unpacking: Assigning tuple values to variables
(green, yellow, red) = fruits
print(green)  # Output: "apple"
print(yellow) # Output: "banana"
print(red)    # Output: "cherry"
```

### **3. Python Sets**

A set is an **unordered, unindexed, mutable** collection of items. It does **not allow duplicate** members. Items are enclosed in curly braces `{}`.

**Key Characteristics:**

- **Unordered:** Items have no defined order. You cannot refer to them by index.
    
- **No Duplicates:** If you add a duplicate item, it will be ignored.
    
- **Mutable:** You can add and remove items, but cannot change existing items (as they are hashed).
    
- **Use Case:** Perfect for membership testing, removing duplicates, and mathematical operations like unions and intersections.
    

#### **Creation & Modification**
```python
# Creating a Set
my_set = {"apple", "banana", "cherry"}
empty_set = set()  # NOT {} - that creates an empty dictionary!
set_from_list = set([1, 2, 2, 3, 3]) # Converts list to set, removes duplicates -> {1, 2, 3}

# Add items
my_set.add("orange") # Adds one item

# Remove items
my_set.remove("banana") # Removes "banana", raises error if not found
my_set.discard("mango") # Removes "mango", does NOT raise error if not found
popped_item = my_set.pop() # Removes a random item
my_set.clear() # Empties the set

# Check for membership (extremely fast, even on large sets)
print("apple" in my_set) # Output: True
```

#### **Set Operations (Mathematics)**
```python
setA = {1, 2, 3, 4}
setB = {3, 4, 5, 6}

# Union: Items in both A and B (|)
print(setA | setB)        # Output: {1, 2, 3, 4, 5, 6}
print(setA.union(setB))   # Output: {1, 2, 3, 4, 5, 6}

# Intersection: Items common to both A and B (&)
print(setA & setB)             # Output: {3, 4}
print(setA.intersection(setB)) # Output: {3, 4}

# Difference: Items in A but not in B (-)
print(setA - setB)             # Output: {1, 2}
print(setA.difference(setB))   # Output: {1, 2}

# Symmetric Difference: Items in A or B but not both (^)
print(setA ^ setB)                     # Output: {1, 2, 5, 6}
print(setA.symmetric_difference(setB)) # Output: {1, 2, 5, 6}
```

### **4. Python Dictionaries**

A dictionary is an **unordered, mutable, and indexed** collection of **key-value pairs**. Keys must be unique and immutable (strings, numbers, tuples). Items are enclosed in curly braces `{}` with the syntax `key: value`.

**Key Characteristics:**

- **Unordered** (Before Python 3.7, order was not guaranteed. Now, it is preserved, but the primary purpose is still lookups by key, not position).
    
- **Mutable:** You can change, add, and remove key-value pairs.
    
- **Indexed by Key:** You access items by their key, not by a numerical index.
    

#### **Creation & Access**
```python
# Creating a Dictionary
my_dict = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964,
  1: "key is a number"
}
empty_dict = {}
dict_with_constructor = dict(brand="Ford", model="Mustang") # note: no quotes for keys

# Accessing Items
print(my_dict["model"])   # Output: "Mustang" (raises KeyError if not found)
print(my_dict.get("year")) # Output: 1964 (returns None if not found)
print(my_dict.get("color", "Red")) # Output: "Red" (default value if not found)

# Get all keys and values
keys = my_dict.keys()   # dict_keys(['brand', 'model', 'year'])
values = my_dict.values() # dict_values(['Ford', 'Mustang', 1964])
items = my_dict.items()  # dict_items([('brand', 'Ford'), ('model', 'Mustang'), ...])

# Check if key exists
if "model" in my_dict:
    print("Yes, 'model' is one of the keys in this dictionary")
```

#### **Modifying a Dictionary**
```python
# Change a value
my_dict["year"] = 2020 # Changes the value for key "year"

# Add a new key-value pair
my_dict["color"] = "Red"

# Remove items
removed_value = my_dict.pop("model") # Removes the 'model' key and returns its value
removed_item = my_dict.popitem()     # Removes the last inserted key-value pair (Python 3.7+)
del my_dict["year"]                  # Removes the 'year' key
# del my_dict                        # Deletes the entire dictionary
my_dict.clear()                      # Empties the dictionary

# Update dictionary
my_dict.update({"color": "blue", "roof": "convertible"}) # Adds or updates multiple key-value pairs
```

#### **Dictionary Comprehensions**
```python
# Create a dict of numbers and their squares
squares = {x: x**2 for x in (2, 4, 6)}
print(squares) # Output: {2: 4, 4: 16, 6: 36}

# Create a dict from two lists
keys = ['a', 'b', 'c']
values = [1, 2, 3]
new_dict = {k: v for k, v in zip(keys, values)}
print(new_dict) # Output: {'a': 1, 'b': 2, 'c': 3}
```

### **Summary Table**

|Feature|List|Tuple|Set|Dictionary|
|---|---|---|---|---|
|**Syntax**|`[a, b, c]`|`(a, b, c)`|`{a, b, c}`|`{k1: v1, k2: v2}`|
|**Mutable?**|✅ Yes|❌ No|✅ Yes|✅ Yes|
|**Ordered?**|✅ Yes|✅ Yes|❌ No|✅ Yes (insertion order)|
|**Indexed?**|✅ By Number|✅ By Number|❌ No|✅ By Key|
|**Allows Duplicates?**|✅ Yes|✅ Yes|❌ No|❌ No (for keys)|
|**Use Case**|Ordered, changeable collection|Ordered, **un**changeable collection|Unique elements, memb|