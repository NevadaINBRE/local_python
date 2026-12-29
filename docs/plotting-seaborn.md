# Module 8: Plotting with Seaborn

*Estimated time: ~25 minutes*

<img src="https://upload.wikimedia.org/wikipedia/commons/8/87/Beauty_in_magic_square.png" alt="Data visualization example" width="800">

[Seaborn](https://seaborn.pydata.org/) is a Python library for statistical data visualization. It integrates seamlessly with `pandas` DataFrames and builds directly on top of `matplotlib` from Module 7, so you can customize axes, labels, titles, and saved `.png` files using the exact same `plt` functions.

In `seaborn`, the standard pattern is:

1. Pick a plotting function (`sns.scatterplot`, `sns.boxplot`, `sns.barplot`, etc.).
2. Pass your **full DataFrame** (`data=...`).
3. Specify which column names map to `x`, `y`, `hue` (color), etc.
4. Customize labels/titles and save the figure with `plt.savefig(...)` and `plt.close()`.

```python
sns.PLOT_FUNCTION(
    data=YOUR_DATA,
    x="COL_TO_USE_FOR_X",
    y="COL_TO_USE_FOR_Y",
    hue="COL_TO_SET_COLOR_BY",
    # additional parameters...
)
```

---

## Script Setup

Create a script in `~/python_workshop` called **`08_seaborn_plots.py`** with this setup block:

```python
import matplotlib.pyplot as plt
import pandas as pd
import seaborn as sns

spotify = pd.read_csv("spotify-2023-clean.csv")
```

Remember to click any generated `.png` file in VS Code's **Explorer** sidebar after running `python 08_seaborn_plots.py` to inspect your plot!

---

## 1. Scatter Plot & Boxplot Examples

### Scatter Plot: `bpm` vs. `energy_percent` by `mode`

```python
# Set labels and filename up front so they are easy to edit
x_label_name = "Beats per minute (bpm)"
y_label_name = "Energy %"
leg_title = "Mode"
plot_title = "Relationship between BPM and Energy % by Mode"
fig_name_scatter1 = "Scatter_BPM_Energy_Mode.png"

sp = sns.scatterplot(
    data=spotify,
    x="bpm",
    y="energy_percent",
    hue="mode",
)

# Aesthetics and sizing
sp.figure.set_size_inches(6.5, 4.5)
sns.despine()  # remove top and right borders
plt.xlabel(x_label_name)
plt.ylabel(y_label_name)
plt.title(plot_title, y=1.05)
plt.ylim(0, 100)
plt.legend(bbox_to_anchor=(1.1, 0.05), loc="lower right", title=leg_title)

# Save figure and close so the next plot starts clean
plt.savefig(fig_name_scatter1, dpi=300, bbox_inches="tight")
plt.close()
```

### Boxplot: `streams` by `released_month` and `mode`

```python
x_label_name = "Release Month"
y_label_name = "Streams"
leg_title = "Mode"
plot_title = "Streams of Songs Released Over Month by Mode"
fig_name_box = "Boxplot_ReleaseMonth_Streams_Mode.png"

bp = sns.boxplot(
    data=spotify,
    x="released_month",
    y="streams",
    hue="mode",
)

bp.figure.set_size_inches(6.5, 4.5)
sns.despine()
plt.xlabel(x_label_name)
plt.ylabel(y_label_name)
plt.title(plot_title, y=1.1)
plt.ylim(0, 4_000_000_000)
plt.legend(bbox_to_anchor=(1.2, 1.05), loc="upper right", title=leg_title)

plt.savefig(fig_name_box, dpi=300, bbox_inches="tight")
plt.close()
```

---

## 2. A Few Tips on Data Visualization

For deeper reading on figure design, see Ten Simple Rules for Better Figures in [PLOS Computational Biology](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003833). Here is a quick guide to common Seaborn functions:

* **Visualizing a single variable:**
  * Histogram: `sns.histplot()`
  * Barplot (e.g., counts of a category): `sns.barplot()`
* **Visualizing multiple numeric variables:**
  * Scatter plot / line graph: `sns.scatterplot()` / `sns.lineplot()`
  * 2D distribution plot: `sns.jointplot()`
* **Visualizing categorical & numerical variables:**
  * Violinplot / Boxplot: `sns.violinplot()`, `sns.boxplot()`
  * Stripplot or swarmplot: `sns.stripplot()`, `sns.swarmplot()`
  * Barplot: `sns.barplot()`
* **Visualizing a matrix / two categorical dimensions:**
  * Heatmap: `sns.heatmap()`

To encode a 3rd variable, use `hue=...` (color). To visualize 4+ variables across small multiples, check out [`sns.FacetGrid`](https://seaborn.pydata.org/generated/seaborn.FacetGrid.html).

---

## 3. Coding Exercises

### Exercise 8.1: Top 15 Artists Barplot

Let's visualize the top 15 artists with the most songs in the dataset. First, prepare the subset and build an initial unformatted barplot:

```python
artist_counts = spotify["artist_name"].value_counts()
print(artist_counts.head(15))

artist_plot = artist_counts.head(15)

ax = sns.barplot(
    x=artist_plot.index,
    y=artist_plot,
    hue=artist_plot.index,
    palette="flare",
    legend=False,
)
plt.savefig("Top15_artists_draft.png", dpi=300, bbox_inches="tight")
plt.close()
```

Look at `Top15_artists_draft.png` in VS Code. The x-axis labels overlap and it lacks a proper title and axis labels!

!!! note "Task"
    Complete the skeleton code below to add axis labels, a title, rotated x-axis tick labels (`45` degrees), consistent figure size `(6.5, 4.5)`, y-axis limits `(0, 40)`, and save the polished figure as `Top15_artists_bar.png`.

```python
# Set labels and filename
...

ax = sns.barplot(
    x=artist_plot.index,
    y=artist_plot,
    hue=artist_plot.index,
    palette="flare",
    legend=False,
)

# Adjustment + aesthetics of plot
...
plt.xticks(rotation=45, ha="right")

# Save the figure
...
plt.close()
```

??? success "Example Solution"
    ```python
    x_label_name = "Artist Name"
    y_label_name = "Number of Songs"
    plot_title = "Top 15 Artists With Most Songs"
    fig_name_bar = "Top15_artists_bar.png"

    ax = sns.barplot(
        x=artist_plot.index,
        y=artist_plot,
        hue=artist_plot.index,
        palette="flare",
        legend=False,
    )

    ax.figure.set_size_inches(6.5, 4.5)
    sns.despine()
    plt.xlabel(x_label_name)
    plt.ylabel(y_label_name)
    plt.xticks(rotation=45, ha="right")
    plt.title(plot_title, y=1.1)
    plt.ylim(0, 40)

    plt.savefig(fig_name_bar, dpi=300, bbox_inches="tight")
    plt.close()
    ```

---

### Exercise 8.2: Songs Released per Month

Now let's examine how many songs in our dataset were released in each month. First, build a summary DataFrame:

```python
songs_over_time = spotify["released_month"].value_counts().reset_index()
songs_over_time.columns = ["released_month", "count"]
print(songs_over_time)
```

!!! note "Task"
    Edit the skeleton code below to create a polished barplot of songs per release month, remove the redundant legend (`legend=False`), set `plt.ylim(0, 140)`, and save it as `NumSongs_ReleaseMonth.png`.

```python
# Set labels and filename (4 variables)
...

b2 = sns.barplot(
    data=songs_over_time,
    x="released_month",
    y="count",
    hue="released_month",
    palette="viridis",
    # add argument to remove legend
)

# Adjustment + aesthetics of plot
...

# Save the figure
...
plt.close()
```

??? success "Example Solution"
    ```python
    x_label_name = "Release Month"
    y_label_name = "Number of Songs"
    plot_title = "Number of Songs by Release Month"
    fig_name_bar2 = "NumSongs_ReleaseMonth.png"

    b2 = sns.barplot(
        data=songs_over_time,
        x="released_month",
        y="count",
        hue="released_month",
        palette="viridis",
        legend=False,
    )

    b2.figure.set_size_inches(6.5, 4.5)
    sns.despine()
    plt.xlabel(x_label_name)
    plt.ylabel(y_label_name)
    plt.title(plot_title, y=1.1)
    plt.ylim(0, 140)

    plt.savefig(fig_name_bar2, dpi=300, bbox_inches="tight")
    plt.close()
    ```

---

### Exercise 8.3: Correlation Heatmap *(Optional / Self-Paced)*

Now let's create a `heatmap` to examine correlations among these numerical columns:

* `streams`
* `bpm`
* `danceability_percent`
* `valence_percent`
* `energy_percent`
* `acousticness_percent`
* `instrumentalness_percent`
* `liveness_percent`
* `speechiness_percent`

Use Pandas [`.corr()`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.corr.html) to compute the correlation matrix (`corr_matrix = spotify[columns_to_correlate].corr()`), then plot it with `sns.heatmap()`.

!!! note "Task"
    Fill in the skeleton code to compute `corr_matrix`, set figure size `(10, 8)`, add a title, and save `Corr_heatmap.png`.

```python
# Setup dataframe
columns_to_correlate = ...
corr_matrix = ...

# Title and saving name
...

# Set figure size before plotting
plt.figure(figsize=(10, 8))

# Plotting code
sns.heatmap(
    corr_matrix,
    annot=True,     # display correlation values
    # cmap="crest", # optional custom colormap
    fmt=".2f",      # 2 decimal places
)

# Add title and save the figure
...
plt.close()
```

??? success "Example Solution"
    ```python
    columns_to_correlate = [
        "streams",
        "bpm",
        "danceability_percent",
        "valence_percent",
        "energy_percent",
        "acousticness_percent",
        "instrumentalness_percent",
        "liveness_percent",
        "speechiness_percent",
    ]
    corr_matrix = spotify[columns_to_correlate].corr()

    plot_title = "Correlation Heatmap"
    fig_name_hmp = "Corr_heatmap.png"

    plt.figure(figsize=(10, 8))
    sns.heatmap(
        corr_matrix,
        annot=True,
        # cmap="crest",
        fmt=".2f",
    )

    plt.title(plot_title, y=1.05)
    plt.savefig(fig_name_hmp, dpi=300, bbox_inches="tight")
    plt.close()
    ```

---

### Bonus: Plotting a Relationship *(Optional / Self-Paced)*

Do you think `acousticness_percent` and `energy_percent` have a relationship with each other (positive or negative)? Which plot type best visualizes the relationship between two continuous variables?

!!! note "Task"
    Create a plot showing `acousticness_percent` vs. `energy_percent`, add labels and a title, and save it to a `.png` file.

??? success "Example Solution"
    ```python
    x_label_name = "Acousticness %"
    y_label_name = "Energy %"
    plot_title = "Relationship between Acousticness % and Energy %"
    fig_name_scatter2 = "Scatter_Acoustic_Energy.png"

    sp2 = sns.scatterplot(
        data=spotify,
        x="acousticness_percent",
        y="energy_percent",
    )

    sp2.figure.set_size_inches(6.5, 4.5)
    sns.despine()
    plt.xlabel(x_label_name)
    plt.ylabel(y_label_name)
    plt.title(plot_title, y=1.05)
    plt.ylim(0, 100)

    plt.savefig(fig_name_scatter2, dpi=300, bbox_inches="tight")
    plt.close()
    ```

Next, let's learn how Python reads and writes text, CSV, and JSON files on disk in [Module 9: Reading & Writing Files](file-io.md).
