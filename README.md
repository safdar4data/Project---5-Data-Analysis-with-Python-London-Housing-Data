# London Housing Data Analysis

## Contact Details
* **Trainer Name:** Md Safdar[cite: 1]
* **Role:** Senior Trainer for Data Analysis
* **Email:** [safdar.ncpul@gmail.com](mailto:safdar.ncpul@gmail.com)[cite: 1]
* **Mobile No:** [+91-9810845947](tel:+919810845947)[cite: 1]
* **LinkedIn:** [www.linkedin.com/in/md-safdar-595449](https://www.linkedin.com/in/md-safdar-595449)[cite: 1]

---

## Project Overview
This repository contains an exploratory data analysis (EDA) workflow for the **London Housing Dataset** (`5. London Housing Data.csv`)[cite: 1]. The analysis covers initial data loading, inspects structural dimensions and data types, checks non-null value counts and missing value summaries, and visualizes missing data distributions using heatmap visualizations[cite: 1].

---

## Dataset Summary
- **Dataset File:** `5. London Housing Data.csv`[cite: 1]
- **Total Rows:** 13,549[cite: 1]
- **Columns:**
  - `date`: Date of record[cite: 1]
  - `area`: Area/Borough name (e.g., city of london)[cite: 1]
  - `average_price`: Average house price[cite: 1]
  - `code`: Area code (e.g., E09000001)[cite: 1]
  - `houses_sold`: Number of houses sold[cite: 1]
  - `no_of_crimes`: Number of crimes reported[cite: 1]

---

## Analysis Workflow & Code

### 1. Import Required Libraries
```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
```[cite: 1]

### 2. Load Dataset
```python
data = pd.read_csv('5. London Housing Data.csv')
```[cite: 1]

### 3. Inspect Data Head
```python
data.head(2)
```[cite: 1]

**Sample Output:**
| date | area | average_price | code | houses_sold | no_of_crimes |
| --- | --- | --- | --- | --- | --- |
| 1/1/1995 | city of london | 91449 | E09000001 | 17.0 | NaN |
| 2/1/1995 | city of london | 82203 | E09000001 | 7.0 | NaN |[cite: 1]

---

### 4. Data Summary & Non-Null Counts
```python
data.count()
```[cite: 1]

**Output:**
```text
date             13549
area             13549
average_price    13549
code             13549
houses_sold      13455
no_of_crimes      7439
dtype: int64
```[cite: 1]

---

### 5. Missing Values Check
```python
data.isnull().sum()
```[cite: 1]

**Output:**
```text
date                0
area                0
average_price       0
code                0
houses_sold        94
no_of_crimes     6110
dtype: int64
```[cite: 1]

---

### 6. Missing Values Visualization
```python
sns.heatmap(data.isnull())
plt.show()
```[cite: 1]

---

## Requirements
- Python 3.x[cite: 1]
- `pandas`[cite: 1]
- `seaborn`[cite: 1]
- `matplotlib`[cite: 1]

To install the required dependencies:
```bash
pip install pandas seaborn matplotlib
