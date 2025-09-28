## 1. NumPy Array Iterating

Iterating means going through each element of an array one by one.

### Basic Iteration
```python
import numpy as np

# 1D array iteration
arr_1d = np.array([1, 2, 3, 4])
print("1D Array:")
for element in arr_1d:
    print(element)
# Output: 1 2 3 4

# 2D array iteration (iterates through rows)
arr_2d = np.array([[1, 2, 3], [4, 5, 6]])
print("\n2D Array (row-wise):")
for row in arr_2d:
    print(row)
# Output: [1 2 3] [4 5 6]
```

### Multi-dimensional Iteration with `nditer()`
```python
# Iterate through each element in 2D array
arr_2d = np.array([[1, 2], [3, 4]])
print("Element-wise iteration:")
for element in np.nditer(arr_2d):
    print(element)
# Output: 1 2 3 4

# Iterate with different data types
arr = np.array([1, 2, 3])
print("\nWith different flags:")
for x in np.nditer(arr, flags=['buffered'], op_dtypes=['float64']):
    print(x, type(x))
```

### Controlled Iteration
```python
# Control iteration order
arr = np.array([[1, 2, 3], [4, 5, 6]])

print("C-order (row-wise):")
for x in np.nditer(arr, order='C'):
    print(x)

print("\nF-order (column-wise):")
for x in np.nditer(arr, order='F'):
    print(x)
```

## 2. NumPy Joining Array

Joining combines multiple arrays into one.

### `np.concatenate()`
```python
# Basic concatenation
arr1 = np.array([1, 2, 3])
arr2 = np.array([4, 5, 6])

# 1D concatenation
result = np.concatenate((arr1, arr2))
print(result)  # [1 2 3 4 5 6]

# 2D concatenation along axis 0 (rows)
arr1_2d = np.array([[1, 2], [3, 4]])
arr2_2d = np.array([[5, 6], [7, 8]])

result_axis0 = np.concatenate((arr1_2d, arr2_2d), axis=0)
print("\nAxis 0 concatenation:")
print(result_axis0)
# [[1 2]
#  [3 4]
#  [5 6]
#  [7 8]]

# 2D concatenation along axis 1 (columns)
result_axis1 = np.concatenate((arr1_2d, arr2_2d), axis=1)
print("\nAxis 1 concatenation:")
print(result_axis1)
# [[1 2 5 6]
#  [3 4 7 8]]
```

### `np.stack()` - Joining along new axis
```python
arr1 = np.array([1, 2, 3])
arr2 = np.array([4, 5, 6])

# Stack along new axis
stacked = np.stack((arr1, arr2), axis=0)
print("Stacked axis 0:")
print(stacked)
# [[1 2 3]
#  [4 5 6]]

stacked_axis1 = np.stack((arr1, arr2), axis=1)
print("\nStacked axis 1:")
print(stacked_axis1)
# [[1 4]
#  [2 5]
#  [3 6]]
```

### `np.hstack()` and `np.vstack()`
```python
# Horizontal stack (column-wise)
hstacked = np.hstack((arr1, arr2))
print("Horizontal stack:", hstacked)  # [1 2 3 4 5 6]

# Vertical stack (row-wise)
vstacked = np.vstack((arr1, arr2))
print("Vertical stack:")
print(vstacked)
# [[1 2 3]
#  [4 5 6]]
```

## 3. NumPy Splitting Array

Splitting divides an array into multiple sub-arrays.

### `np.split()` - Equal divisions
```python
arr = np.array([1, 2, 3, 4, 5, 6])

# Split into 3 equal parts
result = np.split(arr, 3)
print("Split into 3 equal parts:")
for i, part in enumerate(result):
    print(f"Part {i+1}: {part}")
# Part 1: [1 2]
# Part 2: [3 4]
# Part 3: [5 6]

# Split at specific indices
arr2 = np.array([1, 2, 3, 4, 5, 6])
result_indices = np.split(arr2, [2, 4])  # Split after index 2 and 4
print("\nSplit at indices [2, 4]:")
for i, part in enumerate(result_indices):
    print(f"Part {i+1}: {part}")
# Part 1: [1 2]
# Part 2: [3 4]
# Part 3: [5 6]
```

### `np.array_split()` - Unequal divisions
```python
# Split into unequal parts
arr = np.array([1, 2, 3, 4, 5, 6, 7])
result_unequal = np.array_split(arr, 3)
print("Unequal split:")
for i, part in enumerate(result_unequal):
    print(f"Part {i+1}: {part}")
# Part 1: [1 2 3]
# Part 2: [4 5]
# Part 3: [6 7]
```

### `np.hsplit()` and `np.vsplit()`
```python
# 2D array for splitting examples
arr_2d = np.array([[1, 2, 3, 4], 
                   [5, 6, 7, 8], 
                   [9, 10, 11, 12]])

# Horizontal split (column-wise)
hsplit_result = np.hsplit(arr_2d, 2)
print("Horizontal split:")
for i, part in enumerate(hsplit_result):
    print(f"Part {i+1}:")
    print(part)

# Vertical split (row-wise)
vsplit_result = np.vsplit(arr_2d, 3)
print("\nVertical split:")
for i, part in enumerate(vsplit_result):
    print(f"Part {i+1}:")
    print(part)
```

### Practical Example Combining All Concepts
```python
# Create sample data
data = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])

print("Original array:")
print(data)

# Iterate through elements
print("\nIterating through elements:")
for element in np.nditer(data):
    print(element, end=' ')

# Split the array
split_parts = np.split(data, 3)
print("\n\nSplit parts:")
for part in split_parts:
    print(part)

# Join them back
joined = np.concatenate(split_parts)
print("\nJoined back:")
print(joined)
```

## Key Points to Remember:

- **Iterating**: Use `for` loops for simple iteration, `nditer()` for advanced control
    
- **Joining**: Choose the right method based on desired axis (`concatenate`, `stack`, `hstack`, `vstack`)
    
- **Splitting**: Use `split` for equal divisions, `array_split` for unequal divisions
    
- Always ensure compatible shapes when joining arrays
    
- Splitting indices indicate where to make the cuts
