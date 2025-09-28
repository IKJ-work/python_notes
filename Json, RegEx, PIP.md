### **1. Python JSON**

JSON (JavaScript Object Notation) is a lightweight data interchange format that is easy for humans to read and write and easy for machines to parse and generate. Python has a built-in module called `json` to work with JSON data.

**JSON ↔ Python Conversion Table:**

|JSON|Python|
|---|---|
|`object`|`dict`|
|`array`|`list`|
|`string`|`str`|
|`number` (int)|`int`|
|`number` (real)|`float`|
|`true`|`True`|
|`false`|`False`|
|`null`|`None`|

#### **Import the Module**
```python
import json
```

#### **1. Converting Python Object to JSON String (`json.dumps()`)**

This process is called **serialization** or **encoding**.
```python
# A Python dictionary (could be a list, etc.)
data = {
    "name": "Alice",
    "age": 30,
    "city": "London",
    "has_children": False,
    "titles": ["Engineer", "Developer"]
}

# Convert Python dict to a JSON formatted string
json_string = json.dumps(data)
print(json_string)
# Output: {"name": "Alice", "age": 30, "city": "London", "has_children": false, "titles": ["Engineer", "Developer"]}

# Formatting for readability (indentation)
pretty_json = json.dumps(data, indent=4)
print(pretty_json)
# Output:
# {
#     "name": "Alice",
#     "age": 30,
#     "city": "London",
#     "has_children": false,
#     "titles": [
#         "Engineer",
#         "Developer"
#     ]
# }

# Sorting keys alphabetically
sorted_json = json.dumps(data, indent=4, sort_keys=True)
```

#### **2. Writing JSON to a File (`json.dump()`)**
```python
# Write the JSON string to a file
with open('data.json', 'w') as json_file:
    json.dump(data, json_file, indent=4) # Note: dump (no 's') for files
```

#### **3. Converting JSON String to Python Object (`json.loads()`)**

This process is called **deserialization** or **decoding**.
```python
# A JSON formatted string
json_str = '{"name": "Bob", "age": 25, "city": "New York"}'

# Convert JSON string to a Python dictionary
python_dict = json.loads(json_str)
print(python_dict["name"]) # Output: Bob
print(type(python_dict))   # Output: <class 'dict'>
```

#### **4. Reading JSON from a File (`json.load()`)**
```python
# Read JSON data from a file
with open('data.json', 'r') as json_file:
    data_from_file = json.load(json_file) # Note: load (no 's') for files

print(data_from_file["titles"]) # Output: ['Engineer', 'Developer']
```

### **2. Python RegEx**

A Regular Expression (RegEx) is a sequence of characters that defines a search pattern. Python's `re` module provides functions to work with Regular Expressions.

#### **Import the Module**
```python
import re
```

#### **Common RegEx Functions**

**1. `re.findall()`: Returns a list containing all matches.**
```python
text = "The rain in Spain falls mainly in the plain."
# Find all words that start with 'S' and end with 'n'
x = re.findall(r"S\w*n", text) # The 'r' prefix denotes a raw string
print(x) # Output: ['Spain']
```

**2. `re.search()`: Returns a Match object of the first match.**
```python
text = "The rain in Spain"
x = re.search(r"\bS\w+", text) # Find the first word starting with 'S'
if x:
    print("Match found:", x.group()) # Output: Match found: Spain
    print("Starting index:", x.start()) # Output: 12
    print("Ending index:", x.end())   # Output: 17
else:
    print("No match")
```

**3. `re.split()`: Returns a list where the string has been split at each match.**
```python
text = "The rain in Spain"
# Split at every white-space character
x = re.split(r"\s", text)
print(x) # Output: ['The', 'rain', 'in', 'Spain']

# Split only the first 2 occurrences
x = re.split(r"\s", text, 2)
print(x) # Output: ['The', 'rain', 'in Spain']
```

**4. `re.sub()`: Replaces matches with a specified text.**
```python
text = "The rain in Spain"
# Replace all white-space characters with a hyphen
x = re.sub(r"\s", "-", text)
print(x) # Output: The-rain-in-Spain

# Replace only the first 2 occurrences
x = re.sub(r"\s", "-", text, 2)
print(x) # Output: The-rain-in Spain
```

#### **Common RegEx Metacharacters (Patterns)**

|Pattern|Description|Example|
|---|---|---|
|`[]`|A set of characters|`[a-m]`|
|`\`|Signals a special sequence|`\d` (digit)|
|`.`|Any character (except newline)|`"he..o"`|
|`^`|Starts with|`^hello`|
|`$`|Ends with|`world$`|
|`*`|Zero or more occurrences|`"aix*"`|
|`+`|One or more occurrences|`"aix+"`|
|`{}`|Exactly the specified number of occurrences|`"al{2}"`|
|`|`|Either or|`"falls|stays"`|
|`()`|Capture and group||

#### **Common Special Sequences**

|Sequence|Description|Example|
|---|---|---|
|`\A`|Returns a match if at the beginning|`\AThe`|
|`\b`|Returns a match at the beginning/end of a word|`r"\bain"`, `r"ain\b"`|
|`\d`|Any digit (0-9)|`\d`|
|`\s`|Any whitespace character|`\s`|
|`\w`|Any alphanumeric character (a-z, A-Z, 0-9, _)|`\w`|
|`\D`|Any NON-digit character|`\D`|
|`\S`|Any NON-whitespace character|`\S`|
|`\W`|Any NON-alphanumeric character|`\W`|

### **3. Python PIP**

PIP is the **Package Installer for Python**. It is a command-line tool that allows you to install, manage, and uninstall software packages written in Python from the **Python Package Index (PyPI)** and other repositories.

#### **Checking if PIP is Installed**

Open your terminal (Command Prompt, PowerShell, Bash) and run:
```python
pip --version
# or
pip3 --version
```

This will show the PIP version and the Python version it's associated with.

#### **Basic PIP Commands**

**1. Install a Package**
```bash
pip install package_name
```

Example: Install the popular `requests` library for making HTTP requests.
```bash
pip install requests
```

**2. Install a Specific Version**
```bash
pip install package_name==version_number
```

Example:
```bash
pip install requests==2.25.1
```

**3. Upgrade a Package**
```bash
pip install --upgrade package_name
```

Example:
```bash
pip install --upgrade requests
```

**4. Uninstall a Package**
```bash
pip uninstall package_name
```

Example:
```bash
pip uninstall requests
```

**5. List Installed Packages**
```bash
pip list
```

**6. Show Information About a Package**
```bash
pip show package_name
```

Example:
```bash
pip show requests
```

**7. Save Project Dependencies to a File**  
It's a best practice to list your project's dependencies in a `requirements.txt` file.
```bash
# Create a requirements.txt file from currently installed packages
pip freeze > requirements.txt

# The requirements.txt file will look like this:
# requests==2.28.1
# numpy==1.23.5

# Install all packages from a requirements.txt file
pip install -r requirements.txt
```

#### **Why is PIP Important?**

PIP gives you access to a vast ecosystem of over **400,000 packages** on PyPI, allowing you to easily add functionality to your projects without having to build everything from scratch. Examples:

- **Web Development:** `Django`, `Flask`
    
- **Data Science:** `pandas`, `numpy`, `matplotlib`
    
- **Machine Learning:** `scikit-learn`, `tensorflow`, `pytorch`
    
- **Web Scraping:** `beautifulsoup4`, `scrapy`
