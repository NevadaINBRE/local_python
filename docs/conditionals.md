# Module 2: Conditionals & Logic

*Estimated time: ~20 minutes*

To write **robust** programs that adapt to different inputs, our code needs to make decisions:

* If a condition is `True`, execute code one way.
* If that condition is `False`, execute code a different way.

We implement this logic using a **conditional statement**. Create a script in `~/python_workshop` (for example, `02_conditionals.py`) to test the examples below.

---

## 1. Conditional Syntax (`if`, `elif`, `else`)

```python
if CONDITION:
    DO_SOMETHING
elif ANOTHER_CONDITION:
    DO_ANOTHER_THING
else:
    DO_SOMETHING_ELSE
```

* **`if`**: Keyword starting a conditional check.
* **`CONDITION`**: An expression returning a **boolean** (`True` or `False`).
* **`DO_SOMETHING`**: Indented block that runs when `CONDITION` is `True`.
* **`elif`** *(optional)*: Checks another condition if previous conditions were `False`.
* **`else`** *(optional)*: Fallback block that runs when all preceding conditions are `False`.

---

## 2. Comparison & Logical Operators

We build conditions using comparison and logical operators:

* Equal to: `==`
* Not equal to: `!=`
* Less than / less than or equal: `<`, `<=`
* Greater than / greater than or equal: `>`, `>=`
* Combine or negate conditions: `and`, `or`, `not`

!!! note "Task"
    Predict what Python will print below, run it in `02_conditionals.py`, and then try changing `age` and `day` to test different outcomes.

```python
age = 65
day = "Tuesday"  # Tuesdays are senior nights!

if (age >= 65) and (day == "Tuesday"):
    print("You get a senior discount!")
else:
    print("Sorry, you do not qualify for a senior discount.")
```

!!! tip "Checking Even or Odd with the Modulo Operator (`%`)"
    The modulo operator `%` returns the **remainder** after integer division (for example, `7 % 2` is `1`, and `8 % 2` is `0`). A common Python pattern is checking whether a number is even (`n % 2 == 0`) or odd (`n % 2 == 1`). We will use `%` again in Modules 3 and 4!

---

## 3. Coding Exercises

### Exercise 2.1: Classify Song Tempo (`if` / `elif` / `else`)

Write a conditional script that classifies a song's tempo (`bpm`, beats per minute) into one of three categories:

* Less than `90`: `"Slow"`
* `90` to `129`: `"Medium"`
* `130` or greater: `"Fast"`

```python
# Starter code
bpm = 118

if ...:
    print("Slow")
elif ...:
    print("Medium")
else:
    print("Fast")
```

??? success "Example Solution"
    ```python
    bpm = 118

    if bpm < 90:
        print("Slow")
    elif bpm < 130:
        print("Medium")
    else:
        print("Fast")
    ```

### Exercise 2.2: Even or Odd Check *(Optional / Self-Paced)*

Using the modulo operator `%` and an `if`/`else` statement, write code that checks whether `number` is even or odd and prints `"Even"` or `"Odd"`.

```python
# Starter code
number = 42
```

??? success "Example Solution"
    ```python
    number = 42

    if number % 2 == 0:
        print("Even")
    else:
        print("Odd")
    ```

Next, let's combine conditionals with repetition in [Module 3: Loops & Comprehensions](loops.md).
