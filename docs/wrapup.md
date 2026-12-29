# Workshop Wrap-up

Congratulations! You have completed the Nevada Bioinformatics Center Local Python Workshop.

By moving from cloud notebooks to writing and running `.py` scripts in **VS Code + Terminal** inside a dedicated **Conda** environment, you have built habits that scale directly to multi-file research projects, Docker containers, and High-Performance Computing (HPC) clusters.

---

## What You Have Achieved

Over the course of this workshop, you have learned how to:

* **Run Python Locally in VS Code + Terminal:** Set up a `python_workshop` Conda environment, edit `.py` scripts in VS Code, run them from the integrated terminal, and inspect data files and saved `.png` figures directly in your workspace.
* **Use Core Python Control Flow & Data Structures:** Write conditional logic, `for` loops, list/dictionary comprehensions, f-strings, functions (`def`), dictionaries, `Counter`, and `lambda` functions.
* **Explore & Summarize Data with Pandas:** Inspect DataFrames, filter rows with boolean conditions, sort records, compute descriptive statistics, and summarize categories with `groupby().agg()`.
* **Build Publication-Ready Plots:** Create subplots and statistical plots with Matplotlib and Seaborn, customize axes and labels, and export high-resolution `.png` figures locally.
* **Work with Files & Build CLI Tools:** Read and write text, CSV, and JSON files, and build a reusable command-line GFF3 genome annotation parser (`parse_gff3.py`) using `argparse`.

---

## Technical Notes and Credits

The exercises for this workshop were adapted from resources available from the [Python for Supervised Machine Learning Bootcamp](https://nevadainbre.github.io/bootcamp-supervised-ml-2023-01.html) and Dr. Brianna Chrisman.
Exercises were also adapted from [Programming in Python Data Carpentry Resources](https://edcarp.github.io/2018-11-06-edinburgh-igmm-python/).

Thanks to the Data Science Initiative at UNR, supported by a Nevada INBRE supplemental award for Building Data Science Capacity, along with Research & Innovation for supporting this workshop during the first [Data Science Conference](https://www.unr.edu/bioinformatics/training-events/data-science-conference). Shout out and special thanks to Dr. Juli Petereit (Director of Nevada Bioinformatics Center) for her support with the Data Science Initiative.

---

## Next Steps & Resources

* [Official Python Documentation](https://docs.python.org/3/) — Standard library reference and tutorials.
* [Pandas User Guide](https://pandas.pydata.org/docs/user_guide/index.html) & [Seaborn Gallery](https://seaborn.pydata.org/examples/index.html) — More data manipulation and plotting recipes.
* [Nevada Bioinformatics Center: Git & GitHub Workshop](https://nevadainbre.github.io/github_cli/) — Track your new Python scripts with version control!
* [Nevada Bioinformatics Center: Docker Workshop](https://nevadainbre.github.io/docker_tutorial/) — Package your Python workflows into reproducible containers.

*- The Nevada Bioinformatics Center Team*

---

## Cleaning Up (Optional)

You are welcome to keep `~/python_workshop` and your `python_workshop` Conda environment for future work. If you would like to remove the practice files or environment after the workshop:

!!! danger "Be careful with `rm -rf`!"
    Double-check the path before hitting Enter to ensure you do not delete files you want to keep.

```bash
cd ~
rm -rf ~/python_workshop
```

To also remove the `python_workshop` Conda environment:

```bash
conda deactivate
conda env remove -n python_workshop
```
