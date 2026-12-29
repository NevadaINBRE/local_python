# Module 3: Loops & Comprehensions

*Estimated time: ~25 minutes*

A **`for` loop** lets you repeat an action for each item in a collection (a list, string, range, etc.). Python's `for` loops iterate directly over items, not over numeric indexes (unless you explicitly ask for indexes).

* `iterable`: something you can loop over (`list`, `tuple`, `string`, `range`, `dict`, generator, …)
* `item`: each element yielded from the iterable

```python
for item in iterable:
    # do something with item
```

Create a script in `~/python_workshop` (for example, `03_loops.py`) to test these examples:

```python
fruits = ["apple", "banana", "cherry"]
for f in fruits:
    print(f.upper())
```

---

## 1. Useful Loop Helpers

### Looping with `range()`

Use `range()` to generate sequences of numbers:

```python
for i in range(5):
    print(i)

# start, stop (exclusive), step
for i in range(2, 10, 2):  # 2, 4, 6, 8
    print(i)
```

### Getting Both Index and Value: `enumerate()`

```python
letters = ["a", "b", "c"]

for idx, val in enumerate(letters):  # default start=0
    print(idx, val)

for idx, val in enumerate(letters, start=1):  # start index at 1
    print(idx, val)
```

### Looping Over Multiple Lists: `zip()`

If lists differ in length, `zip()` stops at the shortest. (Use `itertools.zip_longest` if you need to keep going.)

```python
genes = ["AT1G01010", "AT1G01020", "AT1G01030"]
symbols = ["NAC001", "ARV1", "NGA3"]

for g, s in zip(genes, symbols):
    print(f"{g}\t{s}")
```

---

## 2. Aside: f-string Printing

In Python, we often mix text and variables together to print useful summaries. **f-strings** (Formatted String Literals) are the cleanest, most readable way to format strings in modern Python.

Put the letter `f` (or `F`) directly before your opening quote, then place variables or Python expressions inside curly braces `{}`:

```python
name = "Ada"
major = "Computer Science"

# The old way using string concatenation (clunky and requires type conversion):
# print("Student " + name + " is majoring in " + major + ".")

# The f-string way
print(f"Student {name} is majoring in {major}.")
```

Python evaluates expressions directly inside `{}`:

```python
apples = 4
bananas = 5

print(f"I have {apples + bananas} pieces of fruit in my basket.")
```

### Formatting Numbers

Inside `{ }`, add a colon `:` followed by `.Nf` (where `N` is the number of decimal places) to format floating-point numbers cleanly:

```python
pi = 3.1415926535
price = 19.9

# Rounding to 2 decimal places:
print(f"Pi rounded to two decimal places is: {pi:.2f}")

# Automatically pads with trailing zeros when needed:
print(f"The total price is: ${price:.2f}")
```

---

## 3. Loop Control, Accumulation & List Comprehensions

### `break`, `continue`, and `pass`

* `break`: stop the loop early
* `continue`: skip to the next iteration
* `pass`: do nothing (placeholder)

```python
nums = [3, 7, 11, 12, 18]
for n in nums:
    if n % 2 == 0:
        print("first even:", n)
        break

for n in range(1, 8):
    if n == 4:
        continue
    print(n)
```

### The `for` / `else` Pattern *(Optional / Self-Paced)*

The `else` block runs **only if** the loop finished without hitting a `break`:

```python
target = "NGA3"
hits = ["NAC001", "ARV1", "LHY", "NGA3"]

for h in hits:
    if h == target:
        print("found:", h)
        break
else:
    print("not found")
```

### Building Results Incrementally (Accumulation)

```python
lengths = [429, 245, 358]
total = 0
for L in lengths:
    total += L
print("sum:", total)
```

### List Comprehensions

Everything you can do with a `for` loop that builds a list can usually be written concisely with a **list comprehension**. Use comprehensions for simple transforms or filters, and full `for` loops for multi-step logic:

```python
# Standard for-loop
squares = []
for n in range(5):
    squares.append(n * n)
print(squares)

# List comprehension (equivalent)
squares = [n * n for n in range(5)]
print(squares)

# Filtering with a condition
evens = [n for n in range(10) if n % 2 == 0]
print(evens)
```

---

## 4. Coding Exercises

### Exercise 3.1: Looping Through Characters

Review the code below that prints individual letters of the word `'music'`. This approach does not scale. It breaks on shorter words and misses letters on longer words (imagine having thousands of rows of data!).

```python
word = "music"
print(word[0])
print(word[1])
print(word[2])
print(word[3])
print(word[4])
```

!!! note "Task"
    1. Write a `for` loop in a local Python script to produce the same output as above.
    2. Test how flexible your `for` loop is by trying another word of a different length!

??? success "Example Solution"
    ```python
    word = "music"
    for char in word:
        print(char)
    ```

#### A Note on Naming

In the solution above, we named the loop variable `char` (short for character). You have the freedom to choose any valid variable name. For instance, `dog` below works just fine as long as the name is consistent:

```python
word = "bananas"
for dog in word:
    print(dog)
```

However, always choose **meaningful** variable names so your future self and collaborators can immediately tell what the loop is doing (and leave helpful comments!).

---

### Exercise 3.2: Build a List of Letters

Use a `for` loop to convert the string `"hello"` into a list of letters: `["h", "e", "l", "l", "o"]`.

??? tip "Hint"
    Create an empty list with `my_list = []`, then use `.append()` inside your loop.

??? success "Example Solution"
    ```python
    my_list = []
    my_string = "hello"
    for char in my_string:
        my_list.append(char)
    print(my_list)
    ```

---

### Exercise 3.3: Count Long Genes *(Optional / Self-Paced)*

Given a list of gene lengths in base pairs, use a `for` loop, an `if` statement, and an integer counter (`long_count = 0`) to count how many genes are at least `500` bp long.

```python
# Starter code
gene_lengths = [429, 245, 1910, 1234, 678, 180]
long_count = 0
```

??? success "Example Solution"
    ```python
    gene_lengths = [429, 245, 1910, 1234, 678, 180]
    long_count = 0

    for length in gene_lengths:
        if length >= 500:
            long_count += 1

    print("Genes >= 500 bp:", long_count)
    ```

Next, let's package reusable logic into our own functions in [Module 4: Functions](functions.md).
