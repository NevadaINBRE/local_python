# Software Installation

In this workshop, we run Python **locally on your laptop** using **Conda (Miniforge)**, **Visual Studio Code (VS Code)**, and the **terminal** instead of Google Colab. Please complete these setup steps **before** the workshop begins.

!!! note "Full Pre-Workshop Setup Guides"
    If you have not yet installed WSL (Windows), Miniforge Conda, or VS Code, you can also reference our detailed [Nevada Bioinformatics Center Pre-Workshop Materials](https://nevadainbre.github.io/preworkshop/latest/) for step-by-step screenshots and troubleshooting tips.

---

## 0. Windows Users Only: Use Ubuntu WSL

To ensure everyone uses consistent Linux command-line tools (`bash`, `curl`, `wget`, `gunzip`, and `python`), Windows users should install the **Windows Subsystem for Linux (WSL)** with Ubuntu.

If you do not have WSL yet, open **PowerShell** (as Administrator) and run:

```powershell
wsl --install
```

Restart your computer if prompted, finish creating your Ubuntu username and password, and launch the **Ubuntu** app from the Windows Start menu.

!!! tip "Use Ubuntu WSL for the Entire Workshop"
    Windows users should run **all** terminal commands in this workshop inside the **Ubuntu** WSL terminal (or inside VS Code once connected to **WSL: Ubuntu**), not in PowerShell or Command Prompt.

---

## 1. Verify Miniforge Conda & Create the Workshop Environment

Because **Miniforge** includes Python and the `conda` package manager, you do **not** need a separate Python installer from `python.org` or the Microsoft Store.

Open your terminal (**Ubuntu** on Windows, or **Terminal** on macOS/Linux). You should see `(base)` at the beginning of your prompt. Verify Conda is available:

```bash
conda --version
```

Next, create a dedicated environment named `python_workshop` containing Python 3.12 and all packages needed for this workshop (`numpy`, `pandas`, `matplotlib`, and `seaborn`):

```bash
conda create -n python_workshop python=3.12 numpy pandas matplotlib seaborn -y
```

Activate the new environment:

```bash
conda activate python_workshop
```

Your terminal prompt should now begin with `(python_workshop)`.

!!! note "Activating Your Environment Later"
    Each time you open a fresh terminal window during the workshop, run `conda activate python_workshop` before running your Python scripts.

---

## 2. Install & Configure Visual Studio Code (VS Code)

**Visual Studio Code** is a free, lightweight code editor with an integrated terminal, syntax highlighting, file previewer (for CSVs, JSONs, and saved `.png` plots), and Conda environment integration.

Download the installer for your operating system from the official [Visual Studio Code Download](https://code.visualstudio.com/download) page:

=== "Windows"
    Download and run the **Windows User Installer** (`.exe`) on **Windows itself** (do not install VS Code inside Ubuntu WSL).

    1. Accept the license agreement and keep the default options.
    2. Ensure **Add to PATH** is checked before completing installation.
    3. You will connect VS Code to your Ubuntu WSL environment using the **WSL** extension below.

=== "macOS"
    Download the `.zip` archive for your Mac (**Apple Silicon**, **Intel**, or **Universal**).

    1. Unzip the downloaded file if your browser did not unzip it automatically.
    2. Drag **Visual Studio Code.app** into your **Applications** folder.
    3. *(Optional)* To launch VS Code from Terminal with `code .`, open VS Code, open the Command Palette (`Cmd+Shift+P`), and run **Shell Command: Install 'code' command in PATH**.

=== "Linux"
    Download the `.deb` package (Ubuntu/Debian) or `.rpm` package (Fedora/RHEL) and install it with your system package manager (for example, `sudo apt install ./code_*.deb` on Ubuntu/Debian).

### Install Recommended Extensions

Open VS Code, open the **Extensions** panel (`Ctrl+Shift+X` on Windows/Linux, or `Cmd+Shift+X` on macOS), and install the following extensions published by **Microsoft**:

* **Python** — Language support, syntax highlighting, Conda interpreter selection, and the `▶` Run button.
* **WSL** *(Windows users only)* — Connects VS Code on Windows directly to your Ubuntu WSL filesystem and Conda environments.

### Connect to WSL *(Windows Users Only)*

1. Click the blue remote indicator button (`><`) in the bottom-left corner of VS Code and select **Connect to WSL** (or open your Ubuntu WSL terminal in a project folder and run `code .`).
2. Confirm the bottom-left badge now reads **WSL: Ubuntu**.
3. Open **Extensions** (`Ctrl+Shift+X`) and, if prompted next to the **Python** extension, click **Install in WSL: Ubuntu**.

### Select Your `python_workshop` Conda Interpreter

1. Open the Command Palette (`Ctrl+Shift+P` on Windows/Linux, or `Cmd+Shift+P` on macOS).
2. Type and select **Python: Select Interpreter**.
3. Choose the **`python_workshop`** Conda environment (for example, `Python 3.12.x ('python_workshop': conda)`).

---

## 3. How We Work in VS Code + Terminal

Instead of running cells in a cloud notebook, here is the local workflow we will use for every lesson:

1. **Open your project folder:** Use **File > Open Folder...** in VS Code (or run `code .` from inside your folder in the terminal) so your scripts, data files, and output plots appear in the left **Explorer** sidebar.
2. **Create and edit `.py` scripts:** Click the **New File** icon in the Explorer sidebar (for example, `hello.py`), write your Python code, and save (`Ctrl+S` / `Cmd+S`).
3. **Open the Integrated Terminal:** Press `` Ctrl+` `` (backtick, above `Tab`) or choose **Terminal > New Terminal** from the top menu. Selecting the `python_workshop` interpreter above automatically activates it in **newly opened** integrated terminals; if you already had a terminal open beforehand, run `conda activate python_workshop` first.
4. **Run scripts:** Run your file from the terminal with:

    ```bash
    python hello.py
    ```

    Alternatively, click the **Run Python File** (`▶`) button in the top-right corner of the VS Code editor.
5. **Inspect files and figures:** Click any `.csv`, `.json`, `.txt`, `.gff3`, or `.png` file in the VS Code **Explorer** sidebar to view it directly inside VS Code!

!!! tip "Quick Interactive Testing (Optional)"
    If you want to test a one-line expression interactively, just like a single notebook cell, you can type `python` in the terminal to start Python's interactive REPL (`>>>`), test expressions, and type `exit()` to return to bash. Or highlight code in a `.py` file and press `Shift+Enter` to run just that selection in a terminal!

---

## 4. Verify Your Setup

In your VS Code integrated terminal (with `(python_workshop)` activated), run:

```bash
python --version
python -c "import numpy, pandas, matplotlib, seaborn; print('All packages ready!')"
```

You should see:

```text
Python 3.12.x
All packages ready!
```

!!! info "Ready to Go!"
    If both commands succeed without errors, your laptop is completely ready for the workshop. Continue to [1. Workspace Setup](workspace-setup.md).
