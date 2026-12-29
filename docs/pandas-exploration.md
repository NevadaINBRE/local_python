# Module 6: Data Exploration with Pandas

*Estimated time: ~35 minutes*

Now that we have a solid foundation in conditionals, loops, functions, and dictionaries, let's download our Spotify 2023 dataset and explore it with **Pandas**.

---

## 1. Download & Inspect the Spotify Dataset

Make sure your VS Code integrated terminal is inside `~/python_workshop` with `(python_workshop)` active, then download `spotify-2023-clean.csv`:

=== "Linux / Windows (WSL)"
    ```bash
    wget https://nevadainbre.github.io/local_python/latest/data/spotify-2023-clean.csv
    ```

=== "macOS"
    ```bash
    curl -LO https://nevadainbre.github.io/local_python/latest/data/spotify-2023-clean.csv
    ```

You can also download it directly in your browser here: [spotify-2023-clean.csv](data/spotify-2023-clean.csv) (save it inside `~/python_workshop`).

??? note "Alternative Download (Google Drive Mirror)"
    If the workshop site mirror is unavailable, you can download from Google Drive instead:

    ```bash
    # Linux / Windows (WSL)
    wget --no-check-certificate 'https://docs.google.com/uc?export=download&id=1hv66NjJSa98UUVsbEppZjtOCInmbbRES' -O spotify-2023-clean.csv

    # macOS
    curl -L 'https://docs.google.com/uc?export=download&id=1hv66NjJSa98UUVsbEppZjtOCInmbbRES' -o spotify-2023-clean.csv
    ```

Verify the download in your terminal:

```bash
ls -lh spotify-2023-clean.csv
head -n 5 spotify-2023-clean.csv
wc -l spotify-2023-clean.csv
```

!!! note "Task: Inspect the Raw CSV in VS Code"
    In the left **Explorer** sidebar of VS Code, click **`spotify-2023-clean.csv`** to see what the raw comma-separated data looks like. Close the tab when you are done previewing it.

---

## 2. Loading & Preparing the DataFrame

Create a new file in `~/python_workshop` called **`06_pandas_exploration.py`** with the following setup block:

```python
# 06_pandas_exploration.py
from datetime import datetime
import numpy as np
import pandas as pd

# Terminal-friendly display settings (avoid flooding the terminal with 900+ rows)
pd.set_option("display.max_columns", None)
pd.set_option("display.max_rows", 20)
pd.options.display.float_format = "{:.1f}".format

spotify = pd.read_csv("spotify-2023-clean.csv")
print("Data imported! Shape:", spotify.shape)

# Add a computed 'age' column (years since release)
current_year = datetime.now().year
spotify.loc[:, "age"] = current_year - spotify["released_year"]

spotify.info()
print(spotify.head())
```

Run `python 06_pandas_exploration.py` in your terminal to confirm the columns, data types, and first 5 rows print cleanly.

---

## 3. Casting Column Data Types

### Exercise 6.1: Convert Columns to String Using a `for` Loop

Converting a single column like `mode` to Pandas' `'string'` dtype looks like:

```python
spotify["mode"] = spotify["mode"].astype("string")
```

We also want to convert 3 other text columns in `spotify` from `object` to `'string'`:

* `artist_name`
* `track_name`
* `key`

!!! note "Task"
    Add a `for` loop to your script that iterates over `col_names` and converts each column to `'string'`, then call `spotify.info()` to verify.

```python
# Skeleton code
spotify["mode"] = spotify["mode"].astype("string")
col_names = [..., ..., ...]

for ... in ...:
    spotify[...] = spotify[...].astype("string")

spotify.info()
```

??? success "Example Solution"
    ```python
    spotify["mode"] = spotify["mode"].astype("string")
    col_names = ["artist_name", "track_name", "key"]

    for c in col_names:
        spotify[c] = spotify[c].astype("string")

    spotify.info()
    ```

---

## 4. Missing Values & Conditional Row Filtering

### Checking Missing Values with `isna()`

[`pd.isna()`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.isna.html) returns `True` for missing values (`NaN`) and `False` otherwise:

```python
print(pd.isna("Python Crash Course"))  # False
print(pd.isna(np.nan))                 # True
print(spotify.isna().sum())            # count NaNs per column
```

Why does `.sum()` work on `True` and `False` values? In Python, `True` equals `1` and `False` equals `0`, so `.sum()` counts how many `True` (`NaN`) values were found in each column!

!!! note "Handling Missing Values (`NaN`)"
    Pandas supports missing values as `NaN`. Many functions (`mean`, `sum`, etc.) offer parameters controlling whether `NaN` values are ignored, treated as zero, or propagated, which is a decision you make based on your scientific question.

### Filtering Rows with Boolean Masks

Each column in a DataFrame holds values of a consistent type, while each row holds a mix of values across columns (strings, numbers, etc.). To filter rows in `pandas`, we create a boolean (`True`/`False`) mask and pass it into `spotify[...]`:

```python
# Boolean Series (True where in_apple_playlists > 50)
print(spotify["in_apple_playlists"] > 50)

# Subset the DataFrame keeping all columns for matching rows
apple_subset = spotify[spotify["in_apple_playlists"] > 50]
print(apple_subset.head())
print("Matching rows:", len(apple_subset))
```

### Exercise 6.2: Filter the Dataset

Choose your own adventure! Pick a column and condition to filter `spotify` and print the matching rows (use `print(spotify.columns)` if you need a reminder of the column names).

If you aren't sure where to start, filter `spotify` to find all tracks where `artist_name` is `'Queen'`.

??? success "Example Solution"
    ```python
    queen_songs = spotify[spotify["artist_name"] == "Queen"]
    print(queen_songs)
    ```

### Exercise 6.3: Count Songs 20+ Years Old *(Optional / Self-Paced)*

Using a `for` loop and an `if` statement, count how many songs in `spotify` are **20 years old or older** (`age >= 20`) versus **under 20 years old**.

??? success "Example Solution"
    ```python
    over_20 = 0
    under_20 = 0

    for song_age in spotify["age"]:
        if song_age >= 20:
            over_20 += 1
        else:
            under_20 += 1

    print("# of songs 20+ years old:", over_20)
    print("# of songs under 20 years old:", under_20)
    print("Total # of songs:", over_20 + under_20)

    # Tip: In Pandas, you can also count this in one vectorized line!
    print("Vectorized count (age >= 20):", (spotify["age"] >= 20).sum())
    ```

---

## 5. Unique Values & Sorting

### Unique Values

We don't have to scroll through the CSV by eye to see what values exist in a column. Pandas provides [`.unique()`](https://pandas.pydata.org/docs/reference/api/pandas.unique.html), which returns unique values in order of first appearance (unsorted). More examples are also in this [Pandas unique values guide](https://favtutor.com/blogs/pandas-unique-values-in-column).

#### Exercise 6.4

Print the unique numbers contained in the `artist_count` column to see all collaboration sizes in the dataset.

??? success "Example Solution"
    ```python
    print("Counts of artists:", spotify["artist_count"].unique())
    ```

### Sorting

Can you sort the unique `artist_count` values in ascending order?

??? tip "Hint"
    Pass the result of `.unique()` to `np.sort(...)` ([NumPy `sort`](https://numpy.org/doc/stable/reference/generated/numpy.sort.html)) or Python's built-in `sorted(...)`.

??? success "Example Solution"
    ```python
    print("Sorted with np.sort:", np.sort(spotify["artist_count"].unique()))
    print("Sorted with sorted():", sorted(spotify["artist_count"].unique()))
    ```

#### Exercise 6.5: Sort the DataFrame

You can sort an entire DataFrame using [`sort_values()`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.sort_values.html). Sort `spotify` by `released_year` to find the oldest songs in the dataset! (Note: `ascending=True` is the default; set `ascending=False` for newest first.)

```python
# Skeleton code
sorted_year = spotify.sort_values(by=["..."])
print(sorted_year[["track_name", "artist_name", "released_year"]].head(10))
```

??? success "Example Solution"
    ```python
    # Surprising insight: Christmas classics still get huge streaming numbers!
    sorted_year = spotify.sort_values(by=["released_year"])
    print(sorted_year[["track_name", "artist_name", "released_year"]].head(10))
    ```

---

## 6. Descriptive Statistics

### Exercise 6.6

Pandas provides [`describe()`](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.describe.html) to compute counts, means, standard deviations, minimums, quartiles, and maximums across numerical columns.

!!! note "Task"
    Print `spotify.describe()`, and also test `spotify.describe(include="all")` to include text/categorical columns (where non-applicable stats display `NaN`).

??? success "Example Solution"
    ```python
    print(spotify.describe())
    print(spotify.describe(include="all"))
    ```

---

## 7. Grouping & Aggregating (`groupby`)

To create custom summary tables grouped by categories, Pandas provides [`groupby()`](https://pandas.pydata.org/pandas-docs/stable/user_guide/groupby.html). Think of grouping as splitting your DataFrame into **buckets** and running aggregate functions (`count`, `mean`, `sum`, `min`, `max`) on each bucket:

1. Call `.groupby(...)` on one or more categorical columns (for example, `spotify.groupby("mode")`).
2. Apply `.agg(...)` with a dictionary mapping `{column_name: aggregation_function}`.

Here is an example computing the song count plus the mean and standard deviation of `bpm` per artist:

```python
print("Summary statistics:")

summary_stats = (
    spotify.groupby(by=["artist_name"])
    .agg({"artist_name": "count", "bpm": ["mean", "std"]})
    .round(2)
)

print(summary_stats.head(20))
```

Notice `NaN` in `std` whenever an artist has a count of `1` song, because you cannot compute a standard deviation from a single observation! Including `count` alongside `std` is a great sanity check.

### Exercise 6.7: Artist Release Span

Starting from the `groupby` example above, group `spotify` by `artist_name` and aggregate:

* `artist_name`: `'count'`
* `released_year`: `['min', 'max']`

Print the first 20 rows to see which artists released hits across multiple years versus one-hit wonders.

??? success "Example Solution"
    ```python
    print("Summary statistics:")

    summary_stats = spotify.groupby(by=["artist_name"]).agg(
        {"artist_name": "count", "released_year": ["min", "max"]}
    )

    print(summary_stats.head(20))
    ```

### Bonus: Counting Songs per Artist with a `for` Loop *(Optional / Self-Paced)*

Compare how `groupby()` works versus counting manually with a `for` loop and boolean filtering:

```python
nums = []

for artist_name in spotify["artist_name"].unique():
    artist_data = spotify[spotify["artist_name"] == artist_name]
    artist_count = len(artist_data)
    nums.append(artist_count)
    print(f"# of songs for {artist_name}: {artist_count}")

print("Total # of songs in dataset:", sum(nums))
```

Next, let's visualize data by learning Matplotlib fundamentals in [Module 7: Plotting with Matplotlib](plotting-matplotlib.md).
