# Welcome to Nevada Bioinformatics Center - Local Python Workshop

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/f/f8/Python_logo_and_wordmark.svg/1280px-Python_logo_and_wordmark.svg.png" alt="Python Logo" width="280" style="margin-bottom: 20px;">

Welcome! This hands-on 4-hour intermediate Python crash course teaches core Python programming, data analysis, and visualization fundamentals using **Visual Studio Code (VS Code)** and your **local terminal**, running entirely on your own laptop without relying on cloud notebooks.

Throughout the workshop, we will analyze a real-world dataset of the most streamed Spotify songs compiled in 2023 <img src="https://upload.wikimedia.org/wikipedia/commons/8/84/Spotify_icon.svg" alt="Spotify Icon" width="18" style="vertical-align: middle;"> and finish by building a command-line bioinformatics file parser for GFF3 genome annotations.

---

## Why Run Python Locally in VS Code + Terminal?

Cloud platforms like Google Colab are convenient for quick demos, but real computational research happens on local machines, lab workstations, and High-Performance Computing (HPC) clusters. Learning to write and execute `.py` scripts locally gives you:

* **Full Control Over Data & Environments:** Keep research files organized on your own disk inside reproducible Conda environments (`numpy`, `pandas`, `matplotlib`, `seaborn`).
* **Transferable Command-Line Skills:** The exact same `python my_script.py` workflow you practice on your laptop works inside Docker containers and on university HPC clusters.
* **Reusable Automation:** Turn exploratory code into standalone command-line tools (like our GFF3 parser) that accept input files via `argparse` instead of hard-coded paths.

```text
  VS Code Editor                      Integrated Terminal                VS Code Explorer
  ┌──────────────────────────┐        ┌──────────────────────────┐       ┌──────────────────────────┐
  │  Write & edit scripts    │──save─▶│  Run via Conda Python    │──out─▶│  Inspect saved CSVs,     │
  │  (e.g., analysis.py)     │        │  python analysis.py      │       │  JSONs & .png figures    │
  └──────────────────────────┘        └──────────────────────────┘       └──────────────────────────┘
```

---

## Learning Objectives

At the end of this workshop, you will be able to:

1. **Work Fluently in VS Code + Terminal:** Organize a local Python project folder, activate a Conda environment, write `.py` scripts, and run them from the integrated terminal.
2. **Use Core Python Control Flow & Data Structures:** Write conditional (`if`/`elif`/`else`) logic, `for` loops, list/dictionary comprehensions, f-strings, functions (`def`), dictionaries, and `lambda` functions.
3. **Explore & Summarize Datasets with Pandas:** Filter rows, inspect missing values and unique categories, sort tables, compute descriptive statistics, and aggregate grouped data.
4. **Visualize Data with Matplotlib & Seaborn:** Create scatter plots, bar plots, box plots, and heatmaps, customize subplots and aesthetics, and save publication-ready `.png` figures locally.
5. **Read, Write & Parse Files from the Command Line:** Work with text, CSV, JSON, and GFF3 bioinformatics annotation files using reusable Python functions and `argparse`.

---

## 4-Hour Workshop Schedule & Roadmap

Exercises marked ***(Optional / Self-Paced)*** throughout the modules can be skipped during live class time to keep pace and revisited afterward.

| Time | Module | Topics Covered |
|---|---|---|
| Pre-work | Setup | [Prerequisites](prerequisites.md) · [Software Installation](installation.md) |
| ~15 min | [1. Workspace Setup](workspace-setup.md) | Local `~/python_workshop` folder, VS Code + Terminal, Python libraries |
| ~20 min | [2. Conditionals & Logic](conditionals.md) | `if`/`elif`/`else`, booleans, logical operators, `%` modulo |
| ~25 min | [3. Loops & Comprehensions](loops.md) | `for` loops, `range()`, `enumerate()`, `zip()`, f-strings, list comprehensions |
| ~20 min | [4. Functions](functions.md) | Writing reusable functions with `def`, arguments, and `return` |
| ~30 min | [5. Dictionaries & Lambdas](dictionaries.md) | Dictionaries, looping items, `Counter`, dict comprehensions, `lambda` |
| ~15 min | *Break* | Stretch and Q&A |
| ~35 min | [6. Data Exploration with Pandas](pandas-exploration.md) | Spotify CSV download, type casting, `isna()`, filtering, sorting, `describe()`, `groupby()` |
| ~15 min | [7. Plotting with Matplotlib](plotting-matplotlib.md) | Saving figures locally, styles, subplots, multi-series histograms |
| ~25 min | [8. Plotting with Seaborn](plotting-seaborn.md) | Scatter, box, bar, and correlation heatmap plots in VS Code |
| ~20 min | [9. Reading & Writing Files](file-io.md) | Text (`w`, `a`, `r`), `csv`, `json`, weather report script |
| ~25 min | [10. Building a GFF3 Parser](gff3-parser.md) | Parsing GFF3 attributes, summary stats, CLI script with `argparse` |
| Extra | Reference & Bonus | [Extras (NumPy)](extras.md) · [Python Quick Reference](cheat-sheet.md) · [Workshop Wrap-up](wrapup.md) |

Let's get started by ensuring your background and system meet the [Prerequisites](prerequisites.md).
