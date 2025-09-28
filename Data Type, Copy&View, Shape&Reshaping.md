### **1. NumPy Data Types**

NumPy has its own data types that are more specific and memory-efficient than Python's built-in types. This is crucial for performance and memory optimization in scientific computing.

#### **Why NumPy Data Types?**

- **Memory efficiency:** Choose the exact size needed
    
- **Performance:** Smaller data types process faster
    
- **Precision control:** Specify integer sizes, floating-point precision
    
- **Compatibility:** Interface with other systems (C, Fortran)
    

#### **Common NumPy Data Types**

|Data Type|Description|Character Code|
|---|---|---|
|`int8`, `int16`, `int32`, `int64`|Signed integers (8, 16, 32, 64 bits)|`i1`, `i2`, `i4`, `i8`|
|`uint8`, `uint16`, `uint32`, `uint64`|Unsigned integers (positive only)|`u1`, `u2`, `u4`, `u8`|
|`float16`, `float32`, `float64`|Floating-point numbers|`f2`, `f4`, `f8`|
|`complex64`, `complex128`|Complex numbers|`c8`, `c16`|
|`bool_`|Boolean (True/False)|`?`|
|`string_`|Fixed-length string|`S`|
|`unicode_`|Fixed-length Unicode|`U`|

#### **Specifying Data Types**
```python
import numpy as np

# During array creation
arr_int32 = np.array([1, 2, 3], dtype=np.int32)
arr_float64 = np.array([1.1, 2.2, 3.3], dtype=np.float64)
arr_bool = np.array([True, False, True], dtype=np.bool_)

print("int32 array:", arr_int32.dtype)    # Output: int32
print("float64 array:", arr_float64.dtype) # Output: float64
print("bool array:", arr_bool.dtype)      # Output: bool

# Using character codes (shorthand)
arr_float32 = np.array([1, 2, 3], dtype='f4')  # float32
arr_uint16 = np.array([1, 2, 3], dtype='u2')   # unsigned int16
```

#### **Checking and Converting Data Types**
```python
arr = np.array([1.5, 2.7, 3.9])
print("Original dtype:", arr.dtype)  # Output: float64

# Check data type
print("Is float64?", np.issubdtype(arr.dtype, np.floating))  # Output: True

# Convert to different type
arr_int = arr.astype(np.int32)      # Truncates decimal part
print("Converted to int32:", arr_int)        # Output: [1 2 3]
print("New dtype:", arr_int.dtype)           # Output: int32

# Convert to boolean (non-zero becomes True)
arr_bool = arr.astype(np.bool_)
print("Converted to bool:", arr_bool)        # Output: [True True True]
```

#### **Memory Size Comparison**
```python
# Compare memory usage
arr_int64 = np.array([1, 2, 3], dtype=np.int64)
arr_int16 = np.array([1, 2, 3], dtype=np.int16)

print("int64 array size:", arr_int64.itemsize, "bytes per element")  # 8 bytes
print("int16 array size:", arr_int16.itemsize, "bytes per element")  # 2 bytes
print("Total memory saved:", (8-2)*3, "bytes for 3 elements")        # 18 bytes
```

### **2. NumPy Array Copy vs View**

This is a **critical concept** in NumPy that affects memory usage and can lead to bugs if misunderstood.

#### **View: A Different Way to Look at the Same Data**

A view is a new array object that looks at the same data as the original array.
```python
# Original array
arr = np.array([1, 2, 3, 4, 5])
print("Original array:", arr)  # Output: [1 2 3 4 5]

# Create a view (slicing creates a view by default)
arr_view = arr[1:4]  # This is a VIEW
print("View:", arr_view)       # Output: [2 3 4]

# Modifying the view affects the original!
arr_view[0] = 99
print("After modifying view:")
print("Original array:", arr)  # Output: [1 99 3 4 5] ← CHANGED!
print("View:", arr_view)       # Output: [99 3 4]

# Check if it's a view
print("Is view?", arr_view.base is arr)  # Output: True
```

#### **Copy: A Completely New Array**

A copy is a new array with its own data. Changes to the copy don't affect the original.
```python
# Original array
arr = np.array([1, 2, 3, 4, 5])
print("Original array:", arr)  # Output: [1 2 3 4 5]

# Create a copy
arr_copy = arr[1:4].copy()  # This is a COPY
print("Copy:", arr_copy)         # Output: [2 3 4]

# Modifying the copy does NOT affect the original
arr_copy[0] = 99
print("After modifying copy:")
print("Original array:", arr)  # Output: [1 2 3 4 5] ← UNCHANGED!
print("Copy:", arr_copy)       # Output: [99 3 4]

# Check if it's a copy
print("Is copy?", arr_copy.base is None)  # Output: True
```

#### **When are Copies Created?**
```python
arr = np.array([1, 2, 3, 4, 5])

# Operations that create VIEWS:
view1 = arr[:]           # Full slice
view2 = arr[1:4]         # Partial slice  
view3 = arr.reshape(5, 1) # Reshape (usually)

# Operations that create COPIES:
copy1 = arr.copy()       # Explicit copy
copy2 = arr[[0, 2, 4]]   # Fancy indexing (list of indices)
copy3 = arr[arr > 2]     # Boolean indexing

print("View base is arr?", view1.base is arr)  # Output: True
print("Copy base is None?", copy1.base is None) # Output: True
```

### **3. NumPy Array Shape**

The shape of an array is a tuple indicating the size of each dimension.

#### **Understanding Shape**
```python
import numpy as np

# 1D array (vector)
arr1d = np.array([1, 2, 3, 4, 5])
print("1D shape:", arr1d.shape)  # Output: (5,) - 5 elements

# 2D array (matrix)
arr2d = np.array([[1, 2, 3], [4, 5, 6]])
print("2D shape:", arr2d.shape)  # Output: (2, 3) - 2 rows, 3 columns

# 3D array
arr3d = np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])
print("3D shape:", arr3d.shape)  # Output: (2, 2, 2) - 2 blocks, 2 rows, 2 columns
```

#### **Shape Manipulation**
```python
arr = np.array([[1, 2, 3], [4, 5, 6]])
print("Original shape:", arr.shape)  # Output: (2, 3)

# Get specific dimensions
print("Number of rows:", arr.shape[0])    # Output: 2
print("Number of columns:", arr.shape[1]) # Output: 3

# Total number of elements
print("Size:", arr.size)                  # Output: 6

# Number of dimensions
print("Dimensions:", arr.ndim)            # Output: 2
```

### **4. NumPy Array Reshaping**

Reshaping changes the shape of an array without changing its data. The total number of elements must remain the same.

#### **Basic Reshaping with `reshape()`**
```python
arr = np.array([1, 2, 3, 4, 5, 6])
print("Original shape:", arr.shape)  # Output: (6,)

# Reshape to 2x3 matrix
arr_2d = arr.reshape(2, 3)
print("Reshaped to 2x3:")
print(arr_2d)
# Output:
# [[1 2 3]
#  [4 5 6]]

# Reshape to 3x2 matrix
arr_3x2 = arr.reshape(3, 2)
print("Reshaped to 3x2:")
print(arr_3x2)
# Output:
# [[1 2]
#  [3 4]
#  [5 6]]
```

#### **Using -1 for Automatic Dimension Calculation**

NumPy can calculate one dimension automatically if you use `-1`.
```python
arr = np.array([1, 2, 3, 4, 5, 6, 7, 8])

# Reshape to 2 rows, auto-calculate columns
arr_auto = arr.reshape(2, -1)
print("Shape (2, -1):", arr_auto.shape)  # Output: (2, 4)
print(arr_auto)
# Output:
# [[1 2 3 4]
#  [5 6 7 8]]

# Reshape to 4 columns, auto-calculate rows
arr_auto2 = arr.reshape(-1, 4)
print("Shape (-1, 4):", arr_auto2.shape)  # Output: (2, 4)

# Flatten to 1D using -1
arr_flat = arr_auto.reshape(-1)
print("Flattened:", arr_flat)  # Output: [1 2 3 4 5 6 7 8]
```

#### **Reshaping to Higher Dimensions**
```python
arr = np.arange(24)  # Create array [0, 1, 2, ..., 23]
print("Original:", arr.shape)  # Output: (24,)

# Reshape to 3D: 2x3x4
arr_3d = arr.reshape(2, 3, 4)
print("3D shape:", arr_3d.shape)  # Output: (2, 3, 4)
print(arr_3d)
# Output:
# [[[ 0  1  2  3]
#   [ 4  5  6  7]
#   [ 8  9 10 11]]
#  [[12 13 14 15]
#   [16 17 18 19]
#   [20 21 22 23]]]
```

#### **In-place Reshaping with `resize()`**

Unlike `reshape()`, `resize()` can change the total number of elements.
```python
arr = np.array([1, 2, 3, 4, 5, 6])

# Resize to smaller array (data truncated)
arr_small = np.resize(arr, (2, 2))
print("Resized to 2x2:")
print(arr_small)
# Output:
# [[1 2]
#  [3 4]]

# Resize to larger array (data repeated)
arr_large = np.resize(arr, (3, 3))
print("Resized to 3x3:")
print(arr_large)
# Output:
# [[1 2 3]
#  [4 5 6]
#  [1 2 3]]  # Data repeats
```

#### **Flattening Arrays**
```python
arr_2d = np.array([[1, 2, 3], [4, 5, 6]])

# Method 1: reshape(-1)
flat1 = arr_2d.reshape(-1)
print("Using reshape(-1):", flat1)  # Output: [1 2 3 4 5 6]

# Method 2: flatten() (always returns a copy)
flat2 = arr_2d.flatten()
print("Using flatten():", flat2)    # Output: [1 2 3 4 5 6]

# Method 3: ravel() (returns a view when possible)
flat3 = arr_2d.ravel()
print("Using ravel():", flat3)      # Output: [1 2 3 4 5 6]

# Check if it's a view
flat3[0] = 99
print("After modifying ravel result:")
print("Original:", arr_2d)  # Output: [[99 2 3] [4 5 6]] ← CHANGED if view!
```

### **Key Takeaways**

1. **Data Types:** Choose appropriate `dtype` for memory efficiency and performance
    
2. **Copy vs View:**
    
    - **Views** share data with original (slicing, reshape)
        
    - **Copies** have independent data (explicit `.copy()`, fancy indexing)
        
    - Modifying a view affects the original!
        
3. **Shape:** Tuple representing dimensions `(rows, columns, depth, ...)`
    
4. **Reshaping:**
    
    - Use `reshape()` to change shape while keeping same data
        
    - Use `-1` to auto-calculate one dimension
        
    - Total elements must remain the same (unlike `resize()`)
    