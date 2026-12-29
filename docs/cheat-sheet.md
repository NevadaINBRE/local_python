# Python Quick Reference

Keep this page bookmarked as a quick command and syntax cheat sheet while writing local Python scripts for your research projects.

---

## 1. Conda, VS Code & Terminal Workflow

| Command / Shortcut | Purpose |
|---|---|
| `conda create -n python_workshop python=3.12 numpy pandas matplotlib seaborn -y` | Create the workshop Conda environment |
| `conda activate python_workshop` | Activate the environment in your terminal |
| `code .` | Open the current folder in VS Code |
| `` Ctrl+` `` | Open or toggle VS Code's Integrated Terminal |
| `Ctrl+Shift+P` / `Cmd+Shift+P` | Open VS Code Command Palette (**Python: Select Interpreter**) |
| `python my_script.py` | Run a Python script from the terminal |
| `python my_script.py --help` | Display `argparse` help for a CLI script |
| `head -n 5 file.csv` / `wc -l file.csv` | Preview first 5 lines / count lines in a file |

---

## 2. Conditionals, Loops & Functions

| Pattern | Example |
|---|---|
| Conditional | `if x >= 10: ... elif x >= 5: ... else: ...` |
| Even / odd modulo check | `if n % 2 == 0:` |
| `enumerate()` | `for idx, val in enumerate(items, start=1): ...` |
| `zip()` | `for g, s in zip(genes, symbols): ...` |
| f-string with rounding | `print(f"Average: {avg:.2f}")` |
| List comprehension | `[n * n for n in range(10) if n % 2 == 0]` |
| Define a function | `def add(a, b): return a + b` |

---

## 3. Dictionaries & Lambdas

| Pattern | Example |
|---|---|
| Create dict | `d = {"AT1G01010": 429, "AT1G01020": 245}` |
| Safe lookup with default | `d.get("AT1G99999", 0)` |
| Loop dict items | `for k, v in d.items(): ...` |
| Group with `setdefault` | `by_gene.setdefault(gid, []).append(tid)` |
| Count items with `Counter` | `from collections import Counter; Counter(hits).most_common()` |
| Sort dict by value (desc) | `sorted(d.items(), key=lambda kv: kv[1], reverse=True)` |
| Filter with `lambda` | `list(filter(lambda x: x % 2 == 0, nums))` |
| Dict comprehension | `{k: v / 1000 for k, v in d.items() if v >= 300}` |

---

## 4. Pandas DataFrames

| Operation | Example |
|---|---|
| Load CSV | `df = pd.read_csv("spotify-2023-clean.csv")` |
| Column types & counts | `df.info()` |
| Count missing values | `print(df.isna().sum())` |
| Cast column dtype | `df["mode"] = df["mode"].astype("string")` |
| Filter rows | `df[df["in_apple_playlists"] > 50]` |
| Unique values | `df["artist_count"].unique()` |
| Sort rows | `df.sort_values(by=["released_year"], ascending=True)` |
| Summary statistics | `df.describe()` / `df.describe(include="all")` |
| Group & aggregate | `df.groupby("artist_name").agg({"artist_name": "count", "bpm": ["mean", "std"]})` |

---

## 5. Matplotlib & Seaborn Plotting

| Task | Example |
|---|---|
| Subplots grid | `fig, ax = plt.subplots(nrows=2, ncols=2, figsize=(10, 10))` |
| Scatter plot | `sns.scatterplot(data=df, x="bpm", y="energy_percent", hue="mode")` |
| Bar plot | `sns.barplot(data=df, x="released_month", y="count")` |
| Box plot | `sns.boxplot(data=df, x="released_month", y="streams", hue="mode")` |
| Heatmap | `plt.figure(figsize=(10, 8)); sns.heatmap(corr_matrix, annot=True, fmt=".2f")` |
| Save high-res figure | `plt.savefig("plot.png", dpi=300, bbox_inches="tight")` |
| Close figure cleanly | `plt.close()` |

---

## 6. File I/O (`open`, `csv`, `json`) & `argparse`

| Task | Example |
|---|---|
| Write text file | `with open("out.txt", "w") as f: f.write("line\n")` |
| Append to text file | `with open("app.log", "a") as f: f.write("entry\n")` |
| Stream line-by-line | `with open("big.gff3", "r") as f: for line in f: ...` |
| Read/write CSV | `csv.reader(f)` / `csv.writer(f).writerows(rows)` |
| Read/write JSON | `data = json.load(f)` / `json.dump(obj, f, indent=4)` |
| CLI argument parser | `parser = argparse.ArgumentParser(); parser.add_argument("gff3"); args = parser.parse_args()` |

Continue to the [Workshop Wrap-up](wrapup.md).
