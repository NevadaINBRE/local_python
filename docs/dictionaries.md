# Module 5: Dictionaries & Lambdas

*Estimated time: ~30 minutes*

In this module, we explore **dictionaries**, one of Python's most useful built-in data structures, along with short anonymous **`lambda` functions** used for sorting and filtering.

Create a script in `~/python_workshop` (for example, `05_dictionaries.py`) and run it with `python 05_dictionaries.py` in your terminal to test these examples.

---

## 1. Dictionaries

Dictionaries store data in **`key: value`** pairs using curly braces `{ }`.

```python
new_type = {"Number of petals": [8, 34, 5], "Name": ["lotus", "sunflower", "rose"]}
print(type(new_type))  # <class 'dict'>
```

In this example:

* `'Number of petals': [8, 34, 5]` and `'Name': ['lotus', 'sunflower', 'rose']` are `key: value` pairs.
* The **keys** are strings (like column names), and the **values** are lists of data.

Dictionaries can hold multiple data types. For each unique key, the dictionary stores one value. Keys must be immutable types (such as strings, numbers, or tuples), while values can be any Python object. Unlike lists, you cannot access dictionary values by numeric index; instead, you look them up by **key** (which also means duplicate keys are not allowed). You can also retrieve all keys or values with `.keys()` and `.values()`.

For more background, see the [Python Dictionaries Documentation](https://docs.python.org/3/tutorial/datastructures.html#dictionaries) and [W3Schools Python Dictionaries](https://www.w3schools.com/python/python_dictionaries.asp).

### Create and Read Dictionaries

```python
# Literal dictionary
gene_len = {"AT1G01010": 429, "AT1G01020": 245, "AT1G01030": 358}

# From (key, value) pairs
pairs = [("AT1G01010", 429), ("AT1G01020", 245)]
d = dict(pairs)

# Start empty, then add entries
meta = {}
meta["sample"] = "S1"
meta["species"] = "Arabidopsis"

print(gene_len)
print(d)
print(meta)
```

### Access Values

Using `.get()` is safer than `[]` when a key might not exist, because it returns `None` (or a default value you specify) instead of raising a `KeyError`:

```python
gene_len = {"AT1G01010": 429, "AT1G01020": 245, "AT1G01030": 358}

print(gene_len["AT1G01010"])        # 429
print(gene_len.get("AT1G99999"))    # None
print(gene_len.get("AT1G99999", 0)) # 0
```

### Add, Update, Delete, or Merge

```python
gene_len = {"AT1G01010": 429, "AT1G01020": 245, "AT1G01030": 358}
print(gene_len)

# Add a new entry
gene_len["AT1G01040"] = 1910
print(gene_len)

# Update an existing entry
gene_len["AT1G01020"] = 246
print(gene_len)

# Delete and return the removed value
removed = gene_len.pop("AT1G01030")
print(gene_len)
print("We removed:", removed)

# Delete without returning a value
del gene_len["AT1G01040"]
print(gene_len)
```

You can also merge two dictionaries with `|` (Python 3.9+); on key conflicts, the dictionary on the right wins:

```python
a = {"A": 1, "B": 2}
b = {"B": 20, "C": 3}
c = a | b
print(c)  # {'A': 1, 'B': 20, 'C': 3}
```

Check key membership with `in` and the number of entries with `len()`:

```python
print("AT1G01010" in gene_len)
print(len(gene_len))
```

### Looping Over Dictionaries

Using what we learned in Module 3, we can loop over keys directly or unpack `(key, value)` pairs with `.items()`:

```python
gene_lengths = {"AT1G01010": 429, "AT1G01020": 245, "AT1G01030": 358}

# Keys (default)
for gid in gene_lengths:
    print(gid, gene_lengths[gid])

# Key/value pairs
for gid, length in gene_lengths.items():
    print(gid, length)
```

### Sorting Dictionaries

```python
gene_len = {
    "AT1G01010": 429,
    "AT1G01020": 246,
    "AT1G02040": 1910,
    "AT1G01080": 1234,
    "AT1G01050": 678,
}

# Sort by key
for gid in sorted(gene_len):
    print(gid, gene_len[gid])

# Sort by value (ascending) using a lambda function
for gid, length in sorted(gene_len.items(), key=lambda kv: kv[1]):
    print(gid, length)

# Top-2 longest by value
top2 = sorted(gene_len.items(), key=lambda kv: kv[1], reverse=True)[:2]
print(top2)
```

---

## 2. Aside: `lambda` Functions *(Optional / Self-Paced)*

In Module 4, we defined functions using the `def` keyword. But what if you need a tiny, throwaway function just for a brief moment, like `key=lambda kv: kv[1]` above? That is what a **`lambda` function** is for: a small, anonymous function (anonymous because it doesn't need a name).

**Syntax:**

```python
lambda arguments: expression
```

* **`lambda`**: The keyword that tells Python you are making a quick inline function.
* **`arguments`**: The inputs (you can have multiple, separated by commas).
* **`expression`**: The single operation the function performs and automatically returns.

### `def` vs. `lambda`

Both functions below do the exact same thing: they add 10 to a number:

```python
# The traditional way using 'def'
def add_ten(x):
    return x + 10

print("Using def:", add_ten(5))

# The lambda way (no 'return' keyword needed)
lambda_add_ten = lambda x: x + 10
print("Using lambda:", lambda_add_ten(5))
```

### Where `lambda` Really Shines

Lambdas are rarely assigned to a variable like above. Their real strength is being passed directly into higher-order functions such as `sorted()`, `map()`, and `filter()`.

**Example: Sorting a list of tuples by grade**

```python
students = [("Alice", 85), ("Bob", 92), ("Charlie", 78)]

# Sort by the second item in each tuple (index 1, the grade)
sorted_students = sorted(students, key=lambda student: student[1])
print("Sorted by grade:", sorted_students)
```

**Example: Filtering a list for even numbers**

```python
numbers = [1, 2, 3, 4, 5, 6]

# filter() takes a function returning True/False and an iterable
even_numbers = list(filter(lambda x: x % 2 == 0, numbers))
print("Even numbers:", even_numbers)
```

### Lambda Exercises *(Optional / Self-Paced)*

#### Exercise 5.1

Write a `lambda` function that takes two arguments, `a` and `b`, and returns their product. Assign it to a variable called `multiply` and test it.

```python
# Starter code
multiply = lambda ...

print("4 multiplied by 5 is:", multiply(4, 5))
```

??? success "Example Solution"
    ```python
    multiply = lambda a, b: a * b
    print("4 multiplied by 5 is:", multiply(4, 5))
    ```

#### Exercise 5.2

Use Python's `sorted()` function and a `lambda` to sort this list of words by their length (from shortest to longest), rather than alphabetically.

??? tip "Hint"
    The `len()` function will be useful here.

```python
# Starter code
words = ["python", "data", "algorithm", "ai", "code"]
```

??? success "Example Solution"
    ```python
    words = ["python", "data", "algorithm", "ai", "code"]
    sorted_by_length = sorted(words, key=lambda word: len(word))
    print("Sorted by length:", sorted_by_length)
    ```

#### Exercise 5.3

Use the `filter()` function and a `lambda` to extract only the names that start with the letter `"A"`.

??? tip "Hint"
    You can access the first letter of a string using index `[0]`.

```python
# Starter code
names = ["Amanda", "Brian", "Alex", "Chloe", "Arthur", "Zack"]
```

??? success "Example Solution"
    ```python
    names = ["Amanda", "Brian", "Alex", "Chloe", "Arthur", "Zack"]
    a_names = list(filter(lambda name: name[0] == "A", names))
    print("Names starting with A:", a_names)
    ```

---

## 3. More Dictionary Patterns

### Defaults with `setdefault`

`setdefault(key, default)` fetches `key` if it exists, or inserts `default` and returns it if missing, which is handy for grouping items into lists:

```python
# Group transcripts by gene prefix (drop isoform like .1/.2)
rows = ["AT1G01010.1", "AT1G01020.2", "AT1G01010.2"]
by_gene = {}
for tid in rows:
    gid = tid.split(".")[0]
    by_gene.setdefault(gid, []).append(tid)

print(by_gene)
```

### Counting with a `dict` (and with `Counter`)

```python
counts = {}
hits = ["A", "B", "A", "C", "A", "B"]
for h in hits:
    counts[h] = counts.get(h, 0) + 1

print(counts)
```

Python's standard-library `Counter` does this in one line:

```python
from collections import Counter

hits = ["A", "B", "A", "C", "A", "B"]
print(Counter(hits).most_common())  # [('A', 3), ('B', 2), ('C', 1)]
```

### Dictionary Comprehensions

Just like list comprehensions from Module 3, **dictionary comprehensions** build a dictionary in one concise expression:

```python
gene_len = {
    "AT1G01010": 429,
    "AT1G01020": 246,
    "AT1G02040": 1910,
    "AT1G01080": 1234,
    "AT1G01050": 678,
}

# Transform values (bp -> kb)
kb = {gid: length / 1000 for gid, length in gene_len.items()}
print(kb)

# Filter + transform
long_genes = {gid: L for gid, L in gene_len.items() if L >= 500}
print(long_genes)
```

### Nested Dictionaries

Dictionaries can hold other dictionaries as values, which is great for structured metadata:

```python
samples = {
    "S1": {"reads": 1200000, "gc": 0.41},
    "S2": {"reads": 980000, "gc": 0.43},
}
print(samples["S1"]["reads"])
```

---

## 4. Coding Exercises: Dictionaries

### Exercise 5.4: Build a Lookup Dictionary

Build a dictionary lookup for the following list so that `status["S2"] == "FAIL"`.

```python
# Starter code
rows = [("S1", "OK"), ("S2", "FAIL"), ("S3", "OK")]
```

??? success "Example Solution"
    ```python
    rows = [("S1", "OK"), ("S2", "FAIL"), ("S3", "OK")]
    status = dict(rows)
    print(status)
    print(status["S2"] == "FAIL")
    ```

### Exercise 5.5: Invert a Dictionary

Invert the following dictionary so that `gene_to_symbol` becomes `symbol_to_gene`.

```python
# Starter code
gene_to_symbol = {"AT1G01010": "NAC001", "AT1G01020": "ARV1"}
```

??? success "Example Solution"
    ```python
    gene_to_symbol = {"AT1G01010": "NAC001", "AT1G01020": "ARV1"}
    symbol_to_gene = {v: k for k, v in gene_to_symbol.items()}
    print(symbol_to_gene)
    ```

### Exercise 5.6: Filter a Dictionary

Keep only entries in `gene_len` with length ≥ 300.

```python
# Starter code
gene_len = {
    "AT1G01010": 429,
    "AT1G01020": 246,
    "AT1G02040": 1910,
    "AT1G01080": 1234,
    "AT1G01050": 678,
}
```

??? success "Example Solution"
    ```python
    gene_len = {
        "AT1G01010": 429,
        "AT1G01020": 246,
        "AT1G02040": 1910,
        "AT1G01080": 1234,
        "AT1G01050": 678,
    }
    filtered = {gid: L for gid, L in gene_len.items() if L >= 300}
    print(filtered)
    ```

### Exercise 5.7: Top 3 Longest Genes *(Optional / Self-Paced)*

Print the top 3 longest genes (ID and length) from `gene_len`.

```python
# Starter code
gene_len = {
    "AT1G01010": 429,
    "AT1G01020": 246,
    "AT1G02040": 1910,
    "AT1G01080": 1234,
    "AT1G01050": 678,
}
```

??? success "Example Solution"
    ```python
    gene_len = {
        "AT1G01010": 429,
        "AT1G01020": 246,
        "AT1G02040": 1910,
        "AT1G01080": 1234,
        "AT1G01050": 678,
    }
    top3 = sorted(gene_len.items(), key=lambda kv: kv[1], reverse=True)[:3]
    for gid, L in top3:
        print(gid, L)
    ```

Next, let's apply everything we've learned to real data in [Module 6: Data Exploration with Pandas](pandas-exploration.md).
