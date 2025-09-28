### **1. File Handling Overview**

File handling is a crucial part of any programming language. Python makes it easy to work with files using built-in functions. The key operations are:

- **Open** a file
    
- **Read** or **Write** to the file
    
- **Close** the file

### **2. Python File Open**

The `open()` function is used to open a file. It returns a file object.

#### **Syntax**
```python
file_object = open(filename, mode)
```

#### **File Modes**

|Mode|Description|
|---|---|
|`'r'`|**Read** - Default mode. Opens file for reading. **File must exist.**|
|`'w'`|**Write** - Opens file for writing. **Creates the file** if it doesn't exist. **Overwrites** existing content.|
|`'a'`|**Append** - Opens file for appending. **Creates the file** if it doesn't exist. **Adds to the end** of existing content.|
|`'x'`|**Create** - Creates the specified file. **Returns error** if file exists.|
|`'b'`|**Binary** - Binary mode (e.g., `'rb'`, `'wb'`) for images, executables, etc.|
|`'t'`|**Text** - Text mode (default)|
|`'+'`|**Update** - Open for both reading and writing (e.g., `'r+'`, `'w+'`)|

#### **Opening a File - The Basic Way**
```python
# Open a file for reading
file = open("example.txt", "r")  # or just open("example.txt") since 'r' is default

# Do something with the file...

# IMPORTANT: Always close the file!
file.close()
```

#### **The `with` Statement (Recommended)**

The **`with`** statement automatically closes the file, even if an exception occurs. This is the **safest and most recommended** way.
```python
with open("example.txt", "r") as file:
    # File operations here
    content = file.read()
# File is automatically closed when the block ends
```

### **3. Python File Read Methods**

Once a file is opened in read mode (`'r'`), you can use these methods:

#### **1. `read()` - Reads the entire file**
```python
with open("example.txt", "r") as file:
    content = file.read()  # Reads entire content as a single string
    print(content)
```

#### **2. `readline()` - Reads one line at a time**
```python
with open("example.txt", "r") as file:
    line1 = file.readline()  # Reads first line
    line2 = file.readline()  # Reads second line
    print(line1, end='')     # end='' prevents extra newlines
    print(line2, end='')
```

#### **3. `readlines()` - Reads all lines into a list**
```python
with open("example.txt", "r") as file:
    lines = file.readlines()  # Returns a list where each element is a line
    for line in lines:
        print(line, end='')
```

#### **4. Iterating through the file object (Most Memory Efficient)**
```python
with open("example.txt", "r") as file:
    for line in file:  # Reads one line at a time without loading entire file
        print(line, end='')
```

#### **Example: Reading Different Parts of a File**
```python
with open("sample.txt", "r") as file:
    first_10_chars = file.read(10)  # Read first 10 characters
    next_line = file.readline()     # Read the next line
    remaining_content = file.read()  # Read the rest of the file
    
    print("First 10 chars:", first_10_chars)
    print("Next line:", next_line)
    print("Remaining:", remaining_content)
```

### **4. Python File Write**

#### **Write Mode (`'w'`) - Overwrites the file**
```python
# WARNING: This will delete existing content!
with open("example.txt", "w") as file:
    file.write("Hello, World!\n")        # Write a string
    file.write("This is a new line.\n")  # Write another line
    file.writelines(["Line 3\n", "Line 4\n"])  # Write a list of lines

# File content after execution:
# Hello, World!
# This is a new line.
# Line 3
# Line 4
```

#### **Append Mode (`'a'`) - Adds to the end**
```python
# This preserves existing content and adds new content at the end
with open("example.txt", "a") as file:
    file.write("This line was appended.\n")
    file.write("So was this one!\n")
```

#### **Create Mode (`'x'`) - Creates a new file**
```python
try:
    with open("newfile.txt", "x") as file:
        file.write("This is a brand new file!\n")
except FileExistsError:
    print("File already exists!")
```

#### **Read and Write Mode (`'r+'`, `'w+'`, `'a+'`)**
```python
# 'r+' - Read and write (file must exist)
with open("example.txt", "r+") as file:
    content = file.read()  # Read existing content
    file.write("\nAdded with r+ mode")  # Write at the end

# 'w+' - Write and read (overwrites file)
with open("example.txt", "w+") as file:
    file.write("New content\n")  # Write first
    file.seek(0)  # Move cursor to beginning
    content = file.read()  # Then read
```

### **5. Python Delete File**

To delete files, you need the `os` module.

#### **Deleting a File using `os.remove()`**
```python
import os

# Check if file exists before deleting
if os.path.exists("file_to_delete.txt"):
    os.remove("file_to_delete.txt")
    print("File deleted successfully!")
else:
    print("The file does not exist!")
```

#### **Deleting an Empty Directory using `os.rmdir()`**
```python
import os

# Delete an empty directory
if os.path.exists("empty_folder"):
    os.rmdir("empty_folder")
    print("Directory deleted successfully!")
```

#### **Deleting a Directory and All Its Contents using `shutil.rmtree()`**
```python
import shutil

# Delete a directory and all its contents (BE CAREFUL!)
if os.path.exists("folder_with_files"):
    shutil.rmtree("folder_with_files")
    print("Directory and all contents deleted!")
```

### **6. Complete File Handling Examples**

#### **Example 1: Copying a File**
```python
def copy_file(source, destination):
    try:
        with open(source, 'r') as src_file:
            content = src_file.read()
        
        with open(destination, 'w') as dest_file:
            dest_file.write(content)
        
        print(f"File copied from {source} to {destination}")
    except FileNotFoundError:
        print("Source file not found!")
    except Exception as e:
        print(f"An error occurred: {e}")

copy_file("original.txt", "copy.txt")
```

#### **Example 2: Counting Words in a File**
```python
def count_words(filename):
    try:
        with open(filename, 'r') as file:
            content = file.read()
            words = content.split()
            return len(words)
    except FileNotFoundError:
        print(f"File '{filename}' not found!")
        return 0

word_count = count_words("sample.txt")
print(f"Number of words: {word_count}")
```

#### **Example 3: Logging System with Append**
```python
import datetime

def log_message(message):
    timestamp = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    log_entry = f"[{timestamp}] {message}\n"
    
    with open("application.log", "a") as log_file:
        log_file.write(log_entry)
    
    print("Log entry added!")

log_message("Application started")
log_message("User logged in")
log_message("Database connection established")
```

#### **Example 4: Reading CSV-like Data**
```python
def read_student_grades(filename):
    students = []
    try:
        with open(filename, 'r') as file:
            for line in file:
                # Skip empty lines
                if line.strip():
                    name, grade = line.strip().split(',')
                    students.append({'name': name, 'grade': int(grade)})
        return students
    except FileNotFoundError:
        print("Grades file not found!")
        return []

# File content (grades.txt):
# Alice,95
# Bob,87
# Charlie,92

students = read_student_grades("grades.txt")
for student in students:
    print(f"{student['name']}: {student['grade']}")
```

### **Key Points to Remember**

1. **Always use the `with` statement** - it ensures files are properly closed
    
2. **Choose the right mode** - `'r'` for reading, `'w'` for writing (overwrites), `'a'` for appending
    
3. **Handle exceptions** - files might not exist or you might not have permission
    
4. **Be careful with `'w'` mode** - it will delete existing content
    
5. **Use binary mode (`'b'`)** for non-text files like images or executables
    
6. **Check if files exist** before deleting them
    

File handling is essential for data processing, configuration files, logging, and many other real-world applications!



