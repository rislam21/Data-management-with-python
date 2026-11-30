# Data Management with Python

Coursework from a **Data Management** course (autumn 2023): handling, cleaning, transforming, visualising and modelling data with Python. It covers NumPy, Pandas, Matplotlib, Seaborn, scikit-learn, REST APIs, JSON and SQLite.

> All notebooks are Jupyter notebooks (`.ipynb`) with their outputs saved. Click **Open** to see the code, results and charts directly on GitHub.

| | |
|---|---|
| ![Linear regression on the tips dataset](images/linear_regression_tips.png) | ![Multiple linear regression with a 3D regression plane](images/multiple_regression_3d.png) |
| *Simple linear regression: tip vs total bill* | *Multiple linear regression with a 3D regression plane* |
| ![Age distribution in the Titanic dataset](images/titanic_age_distribution.png) | ![Comparison of scaling methods](images/scaling_comparison.png) |
| *Titanic: age distribution used to fill missing ages* | *Sepal length after Standard, MinMax and Robust scaling* |

## Skills demonstrated

| Area | Tools and techniques |
|---|---|
| **Numerical computing** | NumPy arrays, slicing, vectors, matrices, dot products |
| **Data wrangling** | Pandas: reading CSV, Excel and JSON, filtering, grouping, new features |
| **Data cleaning** | Missing values, redundant columns, inconsistent formats, type conversion |
| **Data transformation** | Standardisation and normalisation (scikit-learn), datetime and time zones |
| **Visualisation** | Matplotlib (object-oriented API), Seaborn, Pandas plotting, 3D plots |
| **Statistics and modelling** | Descriptive statistics, correlation, simple and multiple linear regression |
| **Data sources** | REST APIs with `requests`, JSON processing, SQLite databases |

## Contents

### 1. NumPy and linear algebra

| Notebook | What it covers | |
|---|---|---|
| **NumPy basics** | Python lists vs NumPy arrays, creating arrays, indexing and slicing, statistics, stacking | [Open](01-numpy-and-linear-algebra/numpy_basics.ipynb) |
| **Vectors and matrices** | 2D/3D vectors, vector arithmetic, dot product, identity matrix, matrix operations with plots | [Open](01-numpy-and-linear-algebra/vectors_and_matrices.ipynb) |
| **Linear algebra examples** | Matrix operations visualised as heatmaps | [Open](01-numpy-and-linear-algebra/linear_algebra_examples.ipynb) |

### 2. Pandas basics

| Notebook | What it covers | |
|---|---|---|
| **Pandas basics** | Reading data, `describe`/`info`, `loc`/`iloc`, missing values, mode and new columns (Titanic) | [Open](02-pandas-basics/pandas_basics.ipynb) |
| **Sports activities analysis** | Excel data from 2012–2022: filtering activity types and distances, averages per activity, a new heart-rate feature | [Open](02-pandas-basics/pandas_sports_activities.ipynb) |

### 3. Data cleaning and exploration

| Notebook | What it covers | |
|---|---|---|
| **Data cleaning with Pandas** | Dropping columns, fixing names, phone numbers and addresses, standardising Yes/No values | [Open](03-data-cleaning-and-exploration/data_cleaning_with_pandas.ipynb) |
| **Cleaning and visualisation** | Cleaning a small dataset and plotting the result as bar charts | [Open](03-data-cleaning-and-exploration/data_cleaning_and_visualization.ipynb) |
| **Winter sports exploration** | Removing and renaming columns, activity counts, summaries, correlation matrix and pair plots | [Open](03-data-cleaning-and-exploration/winter_sports_exploration.ipynb) |
| **Cycling descriptive statistics** | Selecting columns and calculating descriptive statistics | [Open](03-data-cleaning-and-exploration/cycling_descriptive_statistics.ipynb) |
| **Titanic analysis** | Removing redundant columns, filling missing ages, survival, fares and ages by class | [Open](03-data-cleaning-and-exploration/titanic_analysis.ipynb) |

### 4. Data transformation

| Notebook | What it covers | |
|---|---|---|
| **Data scaling** | Standardisation and normalisation with scikit-learn (StandardScaler, MinMaxScaler, RobustScaler) | [Open](04-data-transformation/data_scaling.ipynb) |
| **Time and datetime** | Timestamps, `datetime`, formatting, time zones with `pytz`, parsing date strings | [Open](04-data-transformation/time_and_datetime.ipynb) |

### 5. Data visualisation

| Notebook | What it covers | |
|---|---|---|
| **Introduction to Matplotlib** | pyplot vs object-oriented API, line, scatter, bar and histogram charts, subplots, styles, saving figures | [Open](05-data-visualization/matplotlib_introduction.ipynb) |

### 6. Regression analysis

| Notebook | What it covers | |
|---|---|---|
| **Regression analysis** | Simple linear regression (tips, penguins), statsmodels, multiple regression with 3D regression planes (diamonds, iris) | [Open](06-regression-analysis/regression_analysis.ipynb) |

### 7. JSON, APIs and databases

| Notebook | What it covers | |
|---|---|---|
| **REST API** | Fetching COVID-19 and weather data from web APIs with `requests` | [Open](07-json-apis-and-databases/rest_api.ipynb) |
| **JSON data analysis** | Loading JSON data into Python objects and Pandas | [Open](07-json-apis-and-databases/json_data_analysis.ipynb) |
| **JSON to SQLite database** | Storing JSON data in an SQLite database and reading it back | [Open](07-json-apis-and-databases/json_to_sqlite_database.ipynb) |

## How to run

```bash
git clone https://github.com/rislam21/data-management-with-python.git
cd data-management-with-python
pip install -r requirements.txt
jupyter notebook
```

## Notes

- Input data files (for example `Winter_sports.csv`, `Cycling.csv`, `patients.json`, `Activities2012-2022E.xlsx`) are not included. Seaborn datasets such as `tips`, `titanic`, `iris` and `penguins` load automatically.

## Tools

Python · NumPy · Pandas · Matplotlib · Seaborn · scikit-learn · statsmodels · requests · SQLite · Jupyter
