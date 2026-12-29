# Module 4: Functions

*Estimated time: ~20 minutes*

The commands we have been calling, such as `print()`, `len()`, and `range()`, are **functions**: reusable blocks of code that run only when called. You can pass inputs (**arguments** or **parameters**) into a function, and a function can optionally `return` a result.

---

## 1. Writing a Function

Defining a function in Python always follows this structure:

```python
def function_name(parameter_1, parameter_2):
    # function body (must be indented!)
    result = parameter_1 + parameter_2
    return result
```

* **`def`**: Keyword telling Python you are defining a function (followed by parentheses `()` and a colon `:`).
* **Function name**: The name you will use to call the function later.
* **Arguments** *(optional)*: Input variable names passed into the function.
* **Function body**: Indented lines of code executed whenever the function is called.
* **`return`** *(optional)*: Sends a value back to whoever called the function.

!!! warning "Order Matters in Local Scripts"
    Python reads a `.py` script from top to bottom, so you must define a function with `def` **before** calling it in your script.

Here is a complete example you can test in `04_functions.py`:

```python
def add_ten(x):
    return x + 10


print("5 + 10 =", add_ten(5))
print("22 + 10 =", add_ten(22))
```

---

## 2. Coding Exercises

### Exercise 4.1: Write a GC-Content Function

Create a function called `gc_content(seq)` that takes a DNA sequence string (e.g., `"ATGCGCTA"`), counts how many bases are `"G"` or `"C"`, and returns the **GC percentage** (`0` to `100`).

Test your function on `"ATGCGCTA"` and `"ATATATAT"`, printing each result rounded to 1 decimal place with an f-string.

```python
# Starter code (04_functions.py)
def gc_content(seq):
    ...


print(f"GC% of ATGCGCTA: {gc_content('ATGCGCTA'):.1f}%")
print(f"GC% of ATATATAT: {gc_content('ATATATAT'):.1f}%")
```

??? tip "Hint"
    Loop over `for base in seq.upper():` and increment a counter whenever `base in ("G", "C")` (or `base == "G" or base == "C"`), then return `(gc_count / len(seq)) * 100`.

??? success "Example Solution"
    ```python
    def gc_content(seq):
        gc_count = 0
        for base in seq.upper():
            if base in ("G", "C"):
                gc_count += 1
        return (gc_count / len(seq)) * 100


    print(f"GC% of ATGCGCTA: {gc_content('ATGCGCTA'):.1f}%")
    print(f"GC% of ATATATAT: {gc_content('ATATATAT'):.1f}%")
    ```

---

### Exercise 4.2: Dice Roll Simulation *(Optional / Self-Paced)*

This exercise combines functions, `for` loops, `if` statements, and `numpy`.

Given the `roll_the_dice()` function and a list of sample song `bpm_values` below:

* Loop over every BPM value in `bpm_values`.
* On each iteration, call `roll_the_dice()`.
* If the dice roll is **even** (`dice_roll % 2 == 0`), append the BPM to `evens`; if **odd**, append it to `odds`.
* After the loop finishes, print the average BPM of `evens` and `odds`.

```python
# Starter code
import numpy as np

bpm_values = [120, 95, 140, 108, 132, 88, 115, 126, 99, 150]


def roll_the_dice():
    return np.random.choice([1, 2, 3, 4, 5, 6])


# Write your loop and average calculation below
```

??? success "Example Solution"
    ```python
    import numpy as np

    bpm_values = [120, 95, 140, 108, 132, 88, 115, 126, 99, 150]


    def roll_the_dice():
        return np.random.choice([1, 2, 3, 4, 5, 6])


    evens = []
    odds = []

    for bpm in bpm_values:
        dice_roll = roll_the_dice()
        if dice_roll % 2 == 0:
            evens.append(bpm)
        else:
            odds.append(bpm)

    print("Average of evens:", round(np.mean(evens), 2) if evens else "none")
    print("Average of odds:", round(np.mean(odds), 2) if odds else "none")
    ```

Now that we know conditionals, loops, and functions, let's learn Python's key-value data structure in [Module 5: Dictionaries & Lambdas](dictionaries.md).
