### **1. NumPy Introduction**

#### **What is NumPy?**

NumPy (Numerical Python) is a powerful library that provides:

- A high-performance **multidimensional array object** (`ndarray`)
    
- Tools for working with these arrays
    
- Mathematical functions to operate on arrays
    

#### **Why Use NumPy Instead of Python Lists?**

|Feature|Python Lists|NumPy Arrays|
|---|---|---|
|**Speed**|Slow for numerical computations|**Much faster** (written in C)|
|**Memory**|More memory intensive|**Memory efficient**|
|**Functionality**|Basic operations|**Advanced mathematical operations**|
|**Convenience**|Limited vectorization|**Vectorized operations** (no loops needed)|

#### **Key Advantages:**

- **Vectorization:** Perform operations on entire arrays without writing loops
    
- **Broadcasting:** Operations on arrays of different shapes
    
- **Linear algebra, Fourier transforms, random number capabilities**
    
- **Integration with other scientific computing libraries** (Pandas, Scikit-learn, Matplotlib)
    

---

### **2. NumPy Getting Started**

#### **Installation**
```bash
pip install numpy
```

#### **Import Convention**

The standard convention is to import NumPy as `np`:
```python
import numpy as np
```

#### **Checking Installation**
```python
import numpy as np
print(np.__version__)  # Check NumPy version
```

### **3. NumPy Creating Arrays**

The core of NumPy is the `ndarray` (N-dimensional array) object.

#### **1. Creating Arrays from Python Lists**
```python
import numpy as np

# 1D Array (Vector)
arr1d = np.array([1, 2, 3, 4, 5])
print(arr1d)        # Output: [1 2 3 4 5]
print(type(arr1d))  # Output: <class 'numpy.ndarray'>
print(arr1d.ndim)   # Output: 1 (number of dimensions)

# 2D Array (Matrix)
arr2d = np.array([[1, 2, 3], [4, 5, 6]])
print(arr2d)
# Output:
# [[1 2 3]
#  [4 5 6]]
print(arr2d.ndim)   # Output: 2

# 3D Array
arr3d = np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])
print(arr3d.ndim)   # Output: 3
```

#### **2. Special Array Creation Functions**

**Create arrays filled with zeros:**
```python
zeros_1d = np.zeros(5)                    # 1D array of 5 zeros
zeros_2d = np.zeros((3, 4))               # 3x4 matrix of zeros
print(zeros_2d)
# Output:
# [[0. 0. 0. 0.]
#  [0. 0. 0. 0.]
#  [0. 0. 0. 0.]]
```

**Create arrays filled with ones:**
```python
ones_1d = np.ones(5)                      # 1D array of 5 ones
ones_2d = np.ones((2, 3))                 # 2x3 matrix of ones
```

**Create arrays with a range of numbers:**
```python
# Like Python's range(), but returns an array
arr_range = np.arange(0, 10, 2)           # Start, stop, step
print(arr_range)  # Output: [0 2 4 6 8]

# Create evenly spaced numbers
arr_linspace = np.linspace(0, 1, 5)       # Start, stop, num_points
print(arr_linspace)  # Output: [0.   0.25 0.5  0.75 1.  ]
```

**Create identity matrices:**
```python
identity = np.eye(3)                      # 3x3 identity matrix
print(identity)
# Output:
# [[1. 0. 0.]
#  [0. 1. 0.]
#  [0. 0. 1.]]
```

**Create arrays with random values:**
```python
random_arr = np.random.random((2, 3))     # 2x3 array with random values [0, 1)
print(random_arr)
# Output (example):
# [[0.548 0.715 0.603]
#  [0.545 0.424 0.645]]

rand_int = np.random.randint(0, 10, (3, 3)) # 3x3 array of random integers [0, 10)
```

#### **3. Array Attributes**
```python
arr = np.array([[1, 2, 3], [4, 5, 6]])

print("Array:", arr)
print("Shape:", arr.shape)        # Output: (2, 3) - dimensions
print("Dimensions:", arr.ndim)    # Output: 2
print("Size:", arr.size)          # Output: 6 - total elements
print("Data type:", arr.dtype)    # Output: int64
print("Item size:", arr.itemsize) # Output: 8 - bytes per element
```

### **4. NumPy Array Indexing**

Indexing works similarly to Python lists, but with extended capabilities for multidimensional arrays.

#### **1D Array Indexing (Same as Python Lists)**
```python
arr = np.array([10, 20, 30, 40, 50])

print(arr[0])    # Output: 10 (first element)
print(arr[2])    # Output: 30 (third element)
print(arr[-1])   # Output: 50 (last element)
```

#### **2D Array Indexing (Matrix)**
```python
arr = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])

print("Full array:")
print(arr)
# Output:
# [[1 2 3]
#  [4 5 6]
#  [7 8 9]]

print(arr[0, 0])   # Output: 1 (row 0, column 0)
print(arr[1, 2])   # Output: 6 (row 1, column 2)
print(arr[2, 1])   # Output: 8 (row 2, column 1)

# Get entire row
print(arr[1])      # Output: [4 5 6] (second row)
print(arr[1, :])   # Same as above (using slice notation)

# Get entire column
print(arr[:, 1])   # Output: [2 5 8] (second column)
```

#### **3D Array Indexing**
```python
arr_3d = np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])

print("3D array shape:", arr_3d.shape)  # Output: (2, 2, 2)

print(arr_3d[0, 1, 1])  # Output: 4 (block 0, row 1, column 1)
print(arr_3d[1, 0, 0])  # Output: 5 (block 1, row 0, column 0)
```

#### **Boolean Indexing (Powerful Filtering)**
```python
arr = np.array([1, 2, 3, 4, 5, 6])

# Create a boolean mask
mask = arr > 3
print(mask)  # Output: [False False False True True True]

# Apply the mask to get filtered elements
filtered = arr[mask]
print(filtered)  # Output: [4 5 6]

# More complex conditions
even_numbers = arr[arr % 2 == 0]
print(even_numbers)  # Output: [2 4 6]
```

### **5. NumPy Array Slicing**

Slicing creates views of the original array (not copies), making it very memory efficient.

#### **Basic Slicing Syntax**

`array[start:stop:step]`

#### **1D Array Slicing**
```python
arr = np.array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])

print(arr[2:7])        # Output: [2 3 4 5 6] (index 2 to 6)
print(arr[:5])         # Output: [0 1 2 3 4] (start to index 4)
print(arr[5:])         # Output: [5 6 7 8 9] (index 5 to end)
print(arr[::2])        # Output: [0 2 4 6 8] (every 2nd element)
print(arr[::-1])       # Output: [9 8 7 6 5 4 3 2 1 0] (reverse)
```

#### **2D Array Slicing**
```python
arr = np.array([[1, 2, 3, 4], 
                [5, 6, 7, 8], 
                [9, 10, 11, 12]])

print("Original:")
print(arr)
# Output:
# [[ 1  2  3  4]
#  [ 5  6  7  8]
#  [ 9 10 11 12]]

# Get first two rows and first three columns
print(arr[:2, :3])
# Output:
# [[1 2 3]
#  [5 6 7]]

# Get all rows, every second column
print(arr[:, ::2])
# Output:
# [[ 1  3]
#  [ 5  7]
#  [ 9 11]]

# Get second row, all columns
print(arr[1, :])    # Output: [5 6 7 8]

# Get second column, all rows  
print(arr[:, 1])    # Output: [ 2  6 10]
```

#### **Slicing with Steps**
```python
arr = np.array([[1, 2, 3, 4, 5],
                [6, 7, 8, 9, 10],
                [11, 12, 13, 14, 15]])

# Every other row, every other column
print(arr[::2, ::2])
# Output:
# [[ 1  3  5]
#  [11 13 15]]

# Reverse rows, keep columns normal
print(arr[::-1, :])
# Output:
# [[11 12 13 14 15]
#  [ 6  7  8  9 10]
#  [ 1  2  3  4  5]]
```

#### **Important: Slices are Views, Not Copies!**
```python
arr = np.array([1, 2, 3, 4, 5])
slice_view = arr[1:4]  # This is a VIEW of the original array

print("Original:", arr)        # Output: [1 2 3 4 5]
print("Slice:", slice_view)    # Output: [2 3 4]

# Modifying the slice affects the original!
slice_view[0] = 99

print("After modification:")
print("Original:", arr)        # Output: [1 99 3 4 5]
print("Slice:", slice_view)    # Output: [99 3 4]

# To create an actual copy, use copy()
arr_copy = arr[1:4].copy()
arr_copy[0] = 100
print("After copy modification:")
print("Original:", arr)        # Output: [1 99 3 4 5] (unchanged)
print("Copy:", arr_copy)       # Output: [100 3 4]
```

### **Key Takeaways**

1. **NumPy arrays are faster and more memory-efficient** than Python lists
    
2. **Use `np.array()`** to create arrays from Python lists
    
3. **Special functions like `np.zeros()`, `np.ones()`, `np.arange()`** create arrays quickly
    
4. **Indexing uses `arr[row, col]` syntax** for 2D arrays
    
5. **Boolean indexing** allows powerful filtering without loops
    
6. **Slicing creates views** (modifying slices affects the original)
    
7. **Use `.copy()`** when you need an independent copy
    

NumPy is the foundation for most data science and machine learning in Python. Mastering these basics will make working with libraries like Pandas and Scikit-learn much easier!
