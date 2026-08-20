# 🏠 London Housing Data Analysis

> 📊 **Exploratory Data Analysis (EDA) using Python, Pandas, Seaborn & Matplotlib**

A practical data analysis project based on the **London Housing Dataset**. This project demonstrates how to load, inspect, understand, and visualize housing-related data using Python.

---

## 👨‍🏫 Trainer / Contact Details

**Md Safdar**
🎓 Senior Trainer for Data Analysis

* 📧 **Email:** [safdar.ncpul@gmail.com](mailto:safdar.ncpul@gmail.com)
* 📱 **Mobile:** +91-9810845947
* 🔗 **LinkedIn:** [www.linkedin.com/in/md-safdar-595449](http://www.linkedin.com/in/md-safdar-595449)

---

## 📌 Project Overview

This repository contains an **Exploratory Data Analysis (EDA)** workflow for the **London Housing Dataset**.

The project focuses on:

* 📥 Loading the CSV dataset
* 🔍 Exploring the structure of the data
* 📊 Checking rows and columns
* 🧾 Inspecting data types
* ✅ Checking non-null values
* ⚠️ Identifying missing values
* 📈 Visualizing missing data
* 🧹 Understanding the quality of the dataset

This project is suitable for **beginners learning Python, Pandas, Data Analysis, and Data Visualization**.

---

## 📂 Dataset Information

**Dataset File:**

```text
5. London Housing Data.csv
```

### 📊 Dataset Size

* **Total Rows:** 13,549
* **Total Columns:** 6

### 🗂️ Columns

| Column          | Description                |
| --------------- | -------------------------- |
| `date`          | Date of the record         |
| `area`          | London area / borough name |
| `average_price` | Average house price        |
| `code`          | Area code                  |
| `houses_sold`   | Number of houses sold      |
| `no_of_crimes`  | Number of reported crimes  |

---

# 🔬 Analysis Workflow

## 1️⃣ Import Required Libraries

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
```

---

## 2️⃣ Load the Dataset

```python
data = pd.read_csv('5. London Housing Data.csv')
```

---

## 3️⃣ View the First Two Records

```python
data.head(2)
```

### Sample Output

| date     | area           | average_price | code      | houses_sold | no_of_crimes |
| -------- | -------------- | ------------: | --------- | ----------: | -----------: |
| 1/1/1995 | city of london |         91449 | E09000001 |        17.0 |          NaN |
| 2/1/1995 | city of london |         82203 | E09000001 |         7.0 |          NaN |

---

## 4️⃣ Check Non-Null Values

The `count()` function helps us understand how many non-null values are available in each column.

```python
data.count()
```

### Output

```text
date             13549
area             13549
average_price    13549
code             13549
houses_sold      13455
no_of_crimes      7439
dtype: int64
```

---

## 5️⃣ Check Missing Values

Use `isnull().sum()` to identify missing values in each column.

```python
data.isnull().sum()
```

### Output

```text
date                0
area                0
average_price       0
code                0
houses_sold        94
no_of_crimes     6110
dtype: int64
```

### ⚠️ Missing Data Summary

| Column          | Missing Values |
| --------------- | -------------: |
| `date`          |              0 |
| `area`          |              0 |
| `average_price` |              0 |
| `code`          |              0 |
| `houses_sold`   |             94 |
| `no_of_crimes`  |          6,110 |

The `no_of_crimes` column contains a significant number of missing values and should be investigated before performing further analysis.

---

## 6️⃣ Visualize Missing Values

A heatmap can be used to visually identify missing values.

```python
sns.heatmap(data.isnull())
plt.show()
```

This visualization makes it easier to understand the **distribution and pattern of missing data**.

---

# 🛠️ Technologies Used

| Technology    | Purpose                   |
| ------------- | ------------------------- |
| 🐍 Python     | Programming language      |
| 🐼 Pandas     | Data loading and analysis |
| 📊 Seaborn    | Statistical visualization |
| 📈 Matplotlib | Data visualization        |
| 📄 CSV        | Dataset format            |

---

# 📦 Requirements

Make sure Python 3.x is installed on your computer.

Install the required Python libraries using:

```bash
pip install pandas seaborn matplotlib
```

---

# 🚀 How to Run the Project

### Step 1 — Clone the Repository

```bash
git clone <your-repository-url>
```

### Step 2 — Open the Project Folder

```bash
cd <project-folder>
```

### Step 3 — Install Dependencies

```bash
pip install pandas seaborn matplotlib
```

### Step 4 — Place the Dataset

Make sure the following file is inside your project folder:

```text
5. London Housing Data.csv
```

### Step 5 — Run the Python Notebook or Script

You can run the analysis using:

* Jupyter Notebook
* Google Colab
* VS Code
* Python IDLE
* PyCharm

---

# 📈 Project Learning Outcomes

After completing this project, you will understand how to:

✅ Import Python data-analysis libraries
✅ Load CSV files using Pandas
✅ Inspect datasets
✅ Understand rows and columns
✅ Check non-null values
✅ Find missing values
✅ Create missing-value visualizations
✅ Use Seaborn heatmaps
✅ Perform basic Exploratory Data Analysis

---

# 💡 Future Analysis Ideas

This project can be extended with more advanced analysis, such as:

* 🏠 Average house price by area
* 📅 House price trends over time
* 🏘️ Comparison of London boroughs
* 💰 Highest and lowest average house prices
* 🏡 Relationship between houses sold and average price
* 🚨 Crime analysis by area
* 📊 Correlation analysis
* 📈 Interactive visualizations using Power BI
* 🤖 Advanced data analysis and prediction

---

# 👨‍💻 Author

**Md Safdar**
**Senior Trainer for Data Analysis**

📧 [safdar.ncpul@gmail.com](mailto:safdar.ncpul@gmail.com)
📱 +91-9810845947
🔗 [www.linkedin.com/in/md-safdar-595449](http://www.linkedin.com/in/md-safdar-595449)

---

## ⭐ If You Find This Project Useful

If this project helps you learn **Python, Pandas, or Data Analysis**, consider giving the repository a ⭐ **Star** and sharing it with other learners.

---

### 📚 Beginner-Friendly Data Analysis Project

**Python → Pandas → Data Cleaning → Missing Values → Visualization → EDA**
