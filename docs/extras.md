# Extras: NumPy Broadcasting, Axes & More

*Optional / Self-Paced Bonus Material*

This page covers two powerful NumPy array concepts, **broadcasting** and **aggregating across an axis**, plus an extra Spotify read for fun.

---

## 1. Broadcasting

**Broadcasting** allows NumPy to perform arithmetic across two arrays that share **one** matching dimension (or compatible shapes), automatically "stretching" the smaller array without writing an explicit `for` loop.

For example, imagine multiplying a 5×3 matrix of hours worked across 5 days and 3 projects by a 1D array of hourly billing rates for those 3 projects:

```python
import numpy as np

# Hours worked on 3 different projects across a 5-day workweek (shape: 5 x 3)
hours_on_each_project = np.array([
    [2, 4, 2],
    [1, 7, 0],
    [5, 2, 1],
    [8, 0, 0],
    [3, 3, 2],
])
billing_rate_per_project = np.array([50, 60, 25])  # $/hour (shape: 3,)

# Money billed to each project for each day of the workweek
money_on_each_project = hours_on_each_project * billing_rate_per_project
print("Money billed to each project:\n", money_on_each_project)
```

---

## 2. Aggregating Across an Axis

Often we want to perform a calculation along one dimension of a 2D array, either down each **column** (`axis=0`) or across each **row** (`axis=1`).

NumPy's `np.apply_along_axis()` lets you specify the array, function, and axis:

```python
import numpy as np

price_per_meal = np.array([
    [8, 12, 23],   # Breakfast, lunch, dinner - day 1
    [6, 12, 32],   # Breakfast, lunch, dinner - day 2
    [8, 15, 19],   # Breakfast, lunch, dinner - day 3
    [3, 9, 40],    # Day 4
    [4, 18, 22],   # Day 5
])

# axis=0 aggregates down rows -> average cost for breakfast, lunch, and dinner
average_meal_cost = np.apply_along_axis(arr=price_per_meal, func1d=np.mean, axis=0)
print("Average meal cost (bfast, lunch, dinner):\n", average_meal_cost)

# axis=1 aggregates across columns -> total meal cost for each day
total_cost_each_day = np.apply_along_axis(arr=price_per_meal, func1d=sum, axis=1)
print("\nTotal cost each day:\n", total_cost_each_day)
```

<img src="https://edcarp.github.io/2018-11-06-edinburgh-igmm-python/fig/python-operations-across-axes.png" alt="Operations across axes diagram" width="600">

In the Data Carpentry inflammation example above, taking the maximum across `axis=1` summarizes each patient over all days (left), whereas taking the average across `axis=0` summarizes each day across all patients (right).

*Image [source](https://edcarp.github.io/2018-11-06-edinburgh-igmm-python/01-numpy/index.html).*

---

## 3. Just for Fun

Read about some of the top [trends from 2023 on Spotify](https://newsroom.spotify.com/2023-11-29/top-songs-artists-podcasts-albums-trends-2023/). Do you recognize any of these names from our dataset?

Next, bookmark the [Python Quick Reference](cheat-sheet.md) for your own research projects!
