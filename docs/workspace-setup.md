# Module 1: Workspace Setup

*Estimated time: ~15 minutes*

Before we start writing Python code, let's create a dedicated local project folder on your laptop, open it in **Visual Studio Code (VS Code)**, review the scientific Python libraries we will use, and test running our first local Python script from the terminal.

---

## 1. Create Your Workshop Workspace

Open your terminal (**Ubuntu** on Windows, or **Terminal** on macOS/Linux), activate your workshop Conda environment, create a folder named `~/python_workshop`, and navigate into it:

```bash
conda activate python_workshop
mkdir -p ~/python_workshop
cd ~/python_workshop
```

Open this folder in VS Code:

* **Using the command line:** Run `code .` from inside `~/python_workshop` (Windows WSL users: this automatically opens VS Code connected to `WSL: Ubuntu`).
* **Using the VS Code menu:** Choose **File > Open Folder...** and select your `python_workshop` folder.

Once VS Code is open, press `` Ctrl+` `` (or choose **Terminal > New Terminal**) to open the **Integrated Terminal** and confirm `(python_workshop)` appears in your prompt. If it says `(base)`, run `conda activate python_workshop`.

---

## 2. Python Libraries

Python comes with many useful built-in classes and functions, such as lists, dictionaries, counters, and their associated methods. You can accomplish many tasks using native Python code.

<img src="https://cdn.pixabay.com/photo/2016/03/26/22/21/books-1281581_960_720.jpg" alt="Books representing Python libraries" width="550">

However, just like in many programming languages, the real power of Python comes from reusable code that other developers and scientists have tested and shared. These collections are called **libraries** or **packages**. Because we created our `python_workshop` Conda environment, these packages are already installed locally on your machine and ready to `import` into any script.

!!! tip "Installing Additional Packages Locally"
    Whenever you need a new package in a local Conda environment, install it from the **terminal** (not inside a Python script) using `conda` or `pip`:

    ```bash
    conda install <package-name>
    # or
    pip install <package-name>
    ```

In this workshop, we will work with four standard scientific Python packages:

* **`numpy`**: A library for working with numerical lists, called arrays
* **`pandas`**: A library for working with two-dimensional tables, called DataFrames
* **`matplotlib`**: A package for plotting, commonly used alongside `numpy` and `pandas`
* **`seaborn`**: A high-level statistical plotting package built on top of `matplotlib` and `pandas`

<div style="display: flex; flex-wrap: wrap; gap: 20px; align-items: center; margin: 15px 0;">
  <img src="https://miro.medium.com/max/765/1*cyXCE-JcBelTyrK-58w6_Q.png" alt="NumPy logo" width="160">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/ed/Pandas_logo.svg/1200px-Pandas_logo.svg.png" alt="Pandas logo" width="160">
  <img src="https://matplotlib.org/stable/_static/logo_dark.svg" alt="Matplotlib logo" width="160">
  <img src="https://seaborn.pydata.org/_images/logo-wide-lightbg.svg" alt="Seaborn logo" width="160">
</div>

We import these libraries at the top of our Python scripts using short aliases (`plt`, `pd`, `np`, `sns`). These aliases are standard conventions across the Python data science community.

---

## 3. Run Your First Local Python Script

Let's verify that creating, saving, and running a Python script in VS Code + Terminal works smoothly.

Create a new file in VS Code inside `~/python_workshop` called **`01_hello_workshop.py`** and add the following code:

```python
# 01_hello_workshop.py
import sys
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import seaborn as sns

print("Python version:", sys.version.split()[0])
print("Packages imported successfully!")
```

Save the file (`Ctrl+S` / `Cmd+S`), then run it in your VS Code integrated terminal:

```bash
python 01_hello_workshop.py
```

You should see your Python version and `Packages imported successfully!` printed in the terminal.

!!! info "Notebooks vs. Local `.py` Scripts"
    If you have used Google Colab or Jupyter before, keep three important differences in mind when running local `.py` scripts:

    1. **Use `print()` to see output:** In a notebook, typing a variable name at the bottom of a cell automatically displays it. In a `.py` script, Python only prints what you pass to `print(...)`.
    2. **No `%` magic commands:** Lines like `%matplotlib inline` are Jupyter-only and cause a `SyntaxError` in standard `.py` scripts, so we omit them.
    3. **Fresh state every run:** Each `python script.py` run starts fresh from top to bottom, so every script should import the libraries and load any files it needs at the top.

Now that our local workspace is ready, let's build our core Python foundation starting with [Module 2: Conditionals & Logic](conditionals.md).
