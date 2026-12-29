# Module 7: Plotting with Matplotlib

*Estimated time: ~15 minutes*

<img src="https://upload.wikimedia.org/wikipedia/commons/d/d9/Julia_set%2C_plotted_with_Matplotlib.svg" alt="Julia set plotted with Matplotlib" width="380">

**Matplotlib** is a foundational Python plotting library built to work seamlessly with `numpy`. Originally conceived as an open-source alternative to MATLAB's plotting tools, it gives you fine-grained control over figures, subplots, axes, ticks, colors, and saved image files. We will use Matplotlib's `pyplot` interface (`import matplotlib.pyplot as plt`, as introduced in [Module 1: Python Libraries](workspace-setup.md#2-python-libraries)) both on its own and alongside **Seaborn** in Module 8.

---

## 1. Local VS Code Plotting Workflow

Create a script in `~/python_workshop` called **`07_matplotlib_basics.py`**.

The cleanest workflow for creating and viewing figures from a local Python script is:

1. **Initialize a figure** (and optionally `ax` subplot objects with `plt.subplots(...)` for fine-grained control).
2. **Plot your data** directly via `plt.plot(x, y)` or onto a specific subplot via `ax[0].plot(x, y)`.
3. **Save your figure** to a `.png` (or `.pdf` / `.svg`) file using `plt.savefig(..., dpi=300, bbox_inches="tight")`.
4. **Close the figure** with `plt.close()` before starting the next plot so figures never draw on top of one another.
5. **Inspect the saved file** by clicking the `.png` directly inside VS Code's left **Explorer** sidebar! (You can also call `plt.show()` if you want an interactive pop-up window.)

---

## 2. Plot Styles & Basic Examples

Optionally, you can set a global plot style such as `"ggplot"`, `"classic"`, `"fivethirtyeight"`, or `"tableau-colorblind10"`:

```python
# 07_matplotlib_basics.py
import matplotlib.pyplot as plt
import numpy as np

plt.style.use("fivethirtyeight")

plt.figure(figsize=(3, 3))
plt.plot([1, 2, 3, 4], [2, 3, 4, 5], "-x")
plt.savefig("style_example.png", dpi=300, bbox_inches="tight")
plt.close()
```

### Example 1 (Single Plot) & Example 2 (Subplots)

Add these two examples to `07_matplotlib_basics.py` and run `python 07_matplotlib_basics.py`:

```python
### EXAMPLE 1 ###
print("Example 1...")
x = np.array([1, 2, 3, 4, 5, 6])
y = np.array([1, 4, 5, 6, 7, 19])

fig = plt.figure(figsize=(4, 3))
plt.plot(x, y, "x")
plt.xlabel("x")
plt.ylabel("y")
plt.savefig("example1.png", dpi=300, bbox_inches="tight")
plt.close()

### EXAMPLE 2 ###
print("Example 2...")
fig, ax = plt.subplots(figsize=(12, 3), ncols=3)

ax[0].plot(x, y, "x")
ax[1].plot(x, y, "-")
ax[2].plot(x, y, "o")

for i in range(3):
    ax[i].set_xlabel("x")
    ax[i].set_ylabel("y")

plt.savefig("example2.png", dpi=300, bbox_inches="tight")
plt.close()
```

Click `example1.png` and `example2.png` in VS Code's Explorer sidebar to inspect them!

---

## 3. Multiple Distributions on a Graph

Often we want to display multiple groups on one plot using color or marker shape. Two common approaches:

1. Call `plt.hist(...)` (or `plt.plot(...)`) once per group, specifying `color` and `label`.
2. Pass a 2D NumPy array where each column is a group.

Here is an example simulating candy bar prices across 50 stores:

```python
import matplotlib.pyplot as plt
import numpy as np

sour_patch_kids_cost = np.random.rand(50) + 0.5
hershey_bar_cost = np.random.rand(50) + 0.25
reeses_cost = np.random.rand(50) + 1

# 10-cent increments from $0 to $3
cost_bins = [i * 0.1 for i in range(30)]

# Approach 1: plot each series individually
print("Approach 1...")
plt.figure(figsize=(5, 4))
plt.hist(sour_patch_kids_cost, color="green", label="sour patch", alpha=0.7, bins=cost_bins, histtype="stepfilled")
plt.hist(hershey_bar_cost, color="brown", label="hershey", alpha=0.7, bins=cost_bins, histtype="stepfilled")
plt.hist(reeses_cost, color="orange", label="reeses", alpha=0.7, bins=cost_bins, histtype="stepfilled")
plt.legend()
plt.xlabel("cost per bar")
plt.ylabel("# of stores")
plt.savefig("candy_approach1.png", dpi=300, bbox_inches="tight")
plt.close()

# Approach 2: plot a 2D NumPy array all at once
print("Approach 2...")
plt.figure(figsize=(5, 4))
all_candy_bars = np.array([sour_patch_kids_cost, hershey_bar_cost, reeses_cost]).transpose()
plt.hist(
    all_candy_bars,
    alpha=0.8,
    color=["green", "brown", "orange"],
    label=["sour patch", "hershey", "reeses"],
    histtype="stepfilled",
    bins=cost_bins,
)
plt.xlabel("cost per bar")
plt.ylabel("# of stores")
plt.legend()
plt.savefig("candy_approach2.png", dpi=300, bbox_inches="tight")
plt.close()
```

---

## 4. Beautifying Plots: Colors, Backgrounds & Axes *(Optional / Self-Paced)*

Matplotlib lets you customize nearly every visual detail, including colors (even hex codes like `#a032a8`), markers, gridlines, background colors, axis scales, tick labels, and text annotations.

Notice how storing the `f, ax` figure and subplot grid lets us build a 2×2 grid of plots and then customize backgrounds, legends, and axis ticks before saving the final figure:

```python
import matplotlib.pyplot as plt
import numpy as np

f, ax = plt.subplots(ncols=2, nrows=2, figsize=(10, 10))

# Random distributions for variables
x = np.random.random(500)
y = x + 0.2 * np.random.randn(500)
i = np.random.randn(500)
j = np.random.randn(500)

# 1. Scatter plots with markers and colors
ax[0, 0].plot(x, y, marker="x", linestyle="none", markersize=10, color="red", label="dist1")
ax[0, 0].plot(x, i, marker=".", linestyle="none", markersize=8, color="blue", label="dist2")

# 2. Histogram using a hex color
ax[0, 1].hist(x, color="#a032a8")

# 3. Boxplot with custom box fill colors
plt3 = ax[1, 0].boxplot([x, y, i, j], patch_artist=True)
plt3["boxes"][0].set_color("red")
plt3["boxes"][1].set_color("orange")
plt3["boxes"][2].set_color("yellow")
plt3["boxes"][3].set_color("pink")

# 4. 2D histogram with a colormap
ax[1, 1].hist2d(i, j, bins=20, cmap="spring")

# Customize backgrounds & annotations
ax[0, 0].legend()
ax[1, 0].text(s="this is \na boxplot", x=1.2, y=-2, fontsize=16)
ax[1, 1].grid(visible=True, axis="both", color="black")
ax[0, 1].set_facecolor("grey")

# Customize axes & ticks
ax[0, 0].set_xlabel("x", fontsize=16)
ax[0, 0].set_ylabel("y", fontsize=16)

ax[0, 1].set_xticks([])
ax[0, 1].set_yscale("log")

ax[1, 0].set_xticklabels(["x", "y", "i", "j"], fontsize=14)
ax[1, 1].tick_params(axis="x", labelrotation=45)

plt.tight_layout()
plt.savefig("custom_subplots.png", dpi=300, bbox_inches="tight")
plt.close()
```

Now that we know how Matplotlib figures, labels, and `savefig()` work, let's build publication-ready statistical plots directly from our Spotify DataFrame in [Module 8: Plotting with Seaborn](plotting-seaborn.md).
