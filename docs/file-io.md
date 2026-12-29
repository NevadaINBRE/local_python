# Module 9: Reading & Writing Files

*Estimated time: ~20 minutes*

When working locally in VS Code + Terminal, reading and writing files on your hard drive is effortless, and you can immediately inspect any file your script creates right inside VS Code's **Explorer** sidebar or with `cat` in the terminal.

---

## 1. Writing & Appending Text Files

### Writing to a File (`'w'`)

When you open a file in write mode (`'w'`), Python creates a new file or **completely overwrites** an existing one.

Always use the `with` statement (a context manager). It automatically closes the file cleanly when the block ends, even if an error occurs. The `\n` character represents a newline.

```python
# 'w' opens the file in write mode (creates if missing, erases if existing)
with open("my_file.txt", "w") as f:
    f.write("Hello, Python!\n")
    f.write("This is the second line.\n")
```

You can also use `writelines()` to write a list (or joined string) to a file:

```python
my_text = ["Hello, Python!", "This is the second line."]

with open("my_file.txt", "w") as f:
    f.writelines("\n".join(my_text) + "\n")
```

### Appending to a File (`'a'`)

To add content to the end of an existing file without erasing its current contents, open it in append mode (`'a'`):

```python
with open("my_file.txt", "a") as f:
    f.write("This line was appended.\n")
```

Check your result by clicking `my_file.txt` in VS Code's Explorer sidebar, or running `cat my_file.txt` in the terminal!

---

## 2. Reading Text Files (`'r'`)

### Reading the Entire File into Memory (`read()`)

Simple and convenient for small files, `f.read()` loads the entire file as a single string (avoid this for multi-gigabyte bioinformatics files):

```python
with open("my_file.txt", "r") as f:
    content = f.read()
    print(content)
```

### Reading Line by Line (Memory Efficient)

Iterating directly over the file object `for line in f:` reads **one line at a time** and uses almost no memory, making it ideal for large sequencing or annotation files:

```python
with open("my_file.txt", "r") as f:
    for line in f:
        # .strip() removes leading/trailing whitespace including '\n'
        print(line.strip())
```

### Reading All Lines into a List (`readlines()`)

`f.readlines()` reads every line into a Python `list` of strings (best for small/medium files):

```python
with open("my_file.txt", "r") as f:
    lines_list = f.readlines()
    print(lines_list)
```

---

## 3. Working with `csv` and `json`

### Using the `csv` Package

Python's built-in `csv` module handles comma-separated files cleanly without needing `pandas`:

```python
import csv

# Write a CSV file
rows = [["id", "value"], ["A", 10], ["B", 20]]
with open("table.csv", "w", newline="", encoding="utf-8") as f:
    w = csv.writer(f)
    w.writerows(rows)

# Read a CSV file
with open("table.csv", "r", encoding="utf-8") as f:
    for row in csv.reader(f):
        print(row)
```

### Using the `json` Package

The built-in `json` module lets you read and write **JSON (JavaScript Object Notation)**, a lightweight, human-readable text format widely used for configs and web APIs.

Use `json.dump()` to write a Python `dict` or `list` to a JSON file (`indent=4` formats it cleanly for humans):

```python
import json

user_data = {
    "name": "Alex",
    "id": 12345,
    "is_active": True,
    "courses": ["History", "Math", "Science"],
}

with open("user_data.json", "w") as f:
    json.dump(user_data, f, indent=4)
```

Use `json.load()` to read a JSON file back into a Python dictionary or list:

```python
import json

with open("user_data.json", "r") as f:
    data = json.load(f)

print(f"User's name: {data['name']}")
print(f"Courses: {data['courses']}")
```

---

## 4. Coding Exercises

### Exercise 9.1: Create and Read a To-Do List

Write a Python script that creates a file named `todo.txt`, writes three tasks to it (each on a new line), then reads the file back and prints its contents to the terminal.

??? success "Example Solution"
    ```python
    tasks = ["Finish homework\n", "Go grocery shopping\n", "Call mom\n"]

    with open("todo.txt", "w") as f:
        f.writelines(tasks)

    with open("todo.txt", "r") as f:
        print(f.read())
    ```

### Exercise 9.2: Update and Count Log Entries *(Optional / Self-Paced)*

Imagine you have a file named `app.log` that already contains entries. Write a script that appends `"Application restarted."` to the end of `app.log`, then reads the file and prints the total number of log entries (lines).

```python
# Starter setup: create an initial app.log file
with open("app.log", "w") as f:
    f.write("System initialized.\n")
    f.write("User authenticated.\n")
```

??? success "Example Solution"
    ```python
    # First, create a sample log file for the exercise
    with open("app.log", "w") as f:
        f.write("System initialized.\n")
        f.write("User authenticated.\n")

    # Now append and count the lines
    with open("app.log", "a") as f:
        f.write("Application restarted.\n")

    with open("app.log", "r") as f:
        print(f"Total log entries: {len(f.readlines())}")
    ```

### Exercise 9.3: JSON Weather Data

Let's download real weather data in `json` format from `wttr.in` using `curl` in your VS Code integrated terminal, inspect the JSON file in VS Code, and generate a formatted weather report!

First, run this command in your terminal (note the quotes around the URL so `zsh` on macOS does not misinterpret `?`):

```bash
curl -s "https://wttr.in/Reno+NV?format=j1" -o reno.json
```

??? tip "Fallback if `wttr.in` Is Slow or Rate-Limited"
    If `wttr.in` fails to respond or returns an error in class, download our saved sample file [reno_sample.json](data/reno_sample.json) directly as `reno.json`:

    ```bash
    curl -L https://nevadainbre.github.io/local_python/latest/data/reno_sample.json -o reno.json
    ```

Click **`reno.json`** in VS Code's Explorer sidebar to explore its nested fields (`nearest_area`, `current_condition`, `weather`, `astronomy`).

Now create **`weather_report.py`** in VS Code with the following code and run `python weather_report.py`:

```python
# weather_report.py
import datetime
import json

# Load the JSON data
with open("reno.json", "r") as f:
    data = json.load(f)


def get_day_with_suffix(d):
    return str(d) + (
        "th" if 11 <= d <= 13 else {1: "st", 2: "nd", 3: "rd"}.get(d % 10, "th")
    )


now = datetime.datetime.now()

# Parse the city name from the JSON
city_name = data["nearest_area"][0]["areaName"][0]["value"]

# Calculate all date/time values
current_day = now.strftime("%A")
current_time = now.strftime("%I:%M %p")      # e.g., 04:49 PM
month_name = now.strftime("%B")              # e.g., September
day_number = get_day_with_suffix(now.day)    # e.g., 19th

# Extract specific data points into variables
current = data["current_condition"][0]
weather = data["weather"][0]
astronomy = weather["astronomy"][0]

# Build the final report using an f-string
report = f"""
### {city_name} Weather Report

Good afternoon, {city_name}! It's {current_time} on a beautiful {current_day}, {month_name} {day_number}.

Right now, we're enjoying conditions under {current['weatherDesc'][0]['value'].lower()} skies.
The current temperature is {current['temp_F']}°F, though it feels like {current['FeelsLikeF']}°F.
The humidity is sitting at {current['humidity']}%, with precipitation at {current['precipInches']} inches.
The UV index is currently {current['uvIndex']}.

Looking at the full picture for today, we'll see a high of {weather['maxtempF']}°F and a low tonight of {weather['mintempF']}°F.
The sun will be setting this evening at {astronomy['sunset']}.

For you stargazers, the moon is currently in its {astronomy['moon_phase']} phase and will rise at {astronomy['moonrise']}.

Enjoy the rest of your {current_day}!
"""

print(report)
```

Next, let's put everything together (dictionaries, loops, file I/O, functions, and command-line arguments) in [Module 10: Building a GFF3 Parser](gff3-parser.md).
