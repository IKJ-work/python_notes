## 1. NumPy Searching Arrays

Searching helps find elements or indices that meet specific conditions.

### `np.where()` - Conditional Searching
```python
import numpy as np

# Find indices where condition is True
arr = np.array([1, 2, 3, 4, 5, 4, 3, 2, 1])

# Find indices where value equals 3
indices = np.where(arr == 3)
print("Indices where value == 3:", indices)  # (array([2, 6]),)

# Find indices where value is greater than 3
indices_gt = np.where(arr > 3)
print("Indices where value > 3:", indices_gt)  # (array([3, 4, 5]),)

# Using with 2D arrays
arr_2d = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
indices_2d = np.where(arr_2d > 5)
print("2D indices where value > 5:", indices_2d)
# (array([1, 2, 2, 2]), array([2, 0, 1, 2]))
```

### `np.searchsorted()` - Find insertion positions
```python
# Works on sorted arrays
arr_sorted = np.array([1, 3, 5, 7, 9])

# Find index where value should be inserted to maintain order
idx1 = np.searchsorted(arr_sorted, 4)
print("Index to insert 4:", idx1)  # 2

idx2 = np.searchsorted(arr_sorted, 6)
print("Index to insert 6:", idx2)  # 3

# Search from right side
idx_right = np.searchsorted(arr_sorted, 4, side='right')
print("Right-side insertion index for 4:", idx_right)  # 2
```

### `np.argwhere()` - Find indices of non-zero/True elements
```python
arr = np.array([0, 1, 0, 1, 1, 0])
indices = np.argwhere(arr != 0)
print("Indices of non-zero elements:")
print(indices)
# [[1]
#  [3]
#  [4]]

# With 2D array
arr_2d = np.array([[0, 1, 0], [1, 0, 1], [0, 0, 1]])
indices_2d = np.argwhere(arr_2d == 1)
print("\n2D indices where value == 1:")
print(indices_2d)
# [[0 1]
#  [1 0]
#  [1 2]
#  [2 2]]
```

### `np.nonzero()` - Find indices of non-zero elements
```python
arr = np.array([0, 5, 0, 3, 0, 8])
indices = np.nonzero(arr)
print("Indices of non-zero elements:", indices)  # (array([1, 3, 5]),)

# Get the actual non-zero values
non_zero_values = arr[np.nonzero(arr)]
print("Non-zero values:", non_zero_values)  # [5 3 8]
```

## 2. NumPy Sorting Arrays

Sorting arranges elements in a specific order.

### `np.sort()` - Return sorted array
```python
# 1D array sorting
arr = np.array([3, 1, 4, 1, 5, 9, 2])
sorted_arr = np.sort(arr)
print("Original:", arr)        # [3 1 4 1 5 9 2]
print("Sorted:", sorted_arr)   # [1 1 2 3 4 5 9]

# 2D array sorting along different axes
arr_2d = np.array([[3, 2, 1], [6, 5, 4], [9, 8, 7]])

print("\nSort along axis 0 (columns):")
print(np.sort(arr_2d, axis=0))
# [[3 2 1]
#  [6 5 4]
#  [9 8 7]]

print("\nSort along axis 1 (rows):")
print(np.sort(arr_2d, axis=1))
# [[1 2 3]
#  [4 5 6]
#  [7 8 9]]
```

### `arr.sort()` - In-place sorting
```python
arr = np.array([3, 1, 4, 1, 5])
print("Before sorting:", arr)  # [3 1 4 1 5]
arr.sort()
print("After in-place sort:", arr)  # [1 1 3 4 5]
```

### `np.argsort()` - Get indices that would sort the array
```python
arr = np.array([3, 1, 4, 1, 5])
indices = np.argsort(arr)
print("Array:", arr)              # [3 1 4 1 5]
print("Sorting indices:", indices) # [1 3 0 2 4]
print("Sorted using indices:", arr[indices])  # [1 1 3 4 5]
```

### Sorting with different algorithms
```python
arr = np.array([3, 1, 4, 1, 5, 9, 2, 6])

# Quick sort (default)
quick_sorted = np.sort(arr, kind='quicksort')
print("Quick sort:", quick_sorted)

# Merge sort (stable)
merge_sorted = np.sort(arr, kind='mergesort')
print("Merge sort:", merge_sorted)

# Heap sort
heap_sorted = np.sort(arr, kind='heapsort')
print("Heap sort:", heap_sorted)
```

## 3. NumPy Filter Array

Filtering extracts elements based on conditions.

### Boolean Indexing (Most Common)
```python
arr = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9])

# Create boolean mask
mask = arr > 5
print("Boolean mask:", mask)  # [False False False False False  True  True  True  True]

# Filter using the mask
filtered = arr[mask]
print("Values > 5:", filtered)  # [6 7 8 9]

# Multiple conditions
mask_multiple = (arr > 3) & (arr < 7)
filtered_multiple = arr[mask_multiple]
print("Values between 3 and 7:", filtered_multiple)  # [4 5 6]
```

### Direct Conditional Filtering
```python
# Filter in one line
arr = np.array([10, 20, 30, 40, 50])

# Get elements greater than 25
result = arr[arr > 25]
print("Values > 25:", result)  # [30 40 50]

# Get even numbers
evens = arr[arr % 2 == 0]
print("Even numbers:", evens)  # [10 20 30 40 50]
```

### Using `np.extract()` - Extract elements based on condition
```python
arr = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9])

# Extract elements where condition is True
extracted = np.extract(arr % 2 == 0, arr)  # Even numbers
print("Even numbers:", extracted)  # [2 4 6 8]

# Extract based on complex condition
extracted_complex = np.extract((arr > 2) & (arr < 8), arr)
print("Numbers between 2 and 8:", extracted_complex)  # [3 4 5 6 7]
```

### Filtering 2D Arrays
```python
arr_2d = np.array([[1, 2, 3], 
                   [4, 5, 6], 
                   [7, 8, 9]])

# Filter elements greater than 5
mask_2d = arr_2d > 5
filtered_2d = arr_2d[mask_2d]
print("2D array elements > 5:", filtered_2d)  # [6 7 8 9]

# Filter rows where first element > 2
rows_filtered = arr_2d[arr_2d[:, 0] > 2]
print("\nRows where first element > 2:")
print(rows_filtered)
# [[4 5 6]
#  [7 8 9]]
```

### Practical Examples Combining All Operations
```python
# Real-world example: Student scores analysis
scores = np.array([85, 92, 78, 65, 90, 88, 72, 95, 81, 68])

# SEARCH: Find indices of students who scored above 90
high_scorers_idx = np.where(scores > 90)[0]
print("Indices of scores > 90:", high_scorers_idx)

# SORT: Sort scores in descending order
sorted_indices = np.argsort(scores)[::-1]  # Reverse for descending
sorted_scores = scores[sorted_indices]
print("Scores sorted descending:", sorted_scores)

# FILTER: Get only passing scores (>= 70)
passing_scores = scores[scores >= 70]
print("Passing scores (>= 70):", passing_scores)

# Combined operation: Get top 3 scores
top_3 = np.sort(scores)[-3:][::-1]
print("Top 3 scores:", top_3)
```

### Advanced Filtering with Multiple Conditions
```python
# Using logical operators
arr = np.array([15, 25, 35, 45, 55, 65, 75, 85])

# AND condition: values between 30 and 70
and_filter = arr[(arr >= 30) & (arr <= 70)]
print("Values between 30 and 70:", and_filter)  # [35 45 55 65]

# OR condition: values < 20 or > 60
or_filter = arr[(arr < 20) | (arr > 60)]
print("Values < 20 or > 60:", or_filter)  # [15 65 75 85]

# NOT condition: values not divisible by 5
not_filter = arr[~(arr % 5 == 0)]
print("Values not divisible by 5:", not_filter)  # []
```

## Key Points to Remember:

- **Searching**: Use `where()` for conditional indexing, `searchsorted()` for sorted arrays
    
- **Sorting**: Use `sort()` for sorted arrays, `argsort()` for sorting indices
    
- **Filtering**: Boolean indexing is the most efficient and readable method
    
- All these operations work efficiently on multi-dimensional arrays
    
- Methods return new arrays unless using in-place operations (like `arr.sort()`)
