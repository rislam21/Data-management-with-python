# Data Management with Python

Coursework from a **Data Management** course (autumn 2023): handling, cleaning, transforming, visualising and modelling data with Python. It covers NumPy, Pandas, Matplotlib, Seaborn, scikit-learn, REST APIs, JSON and SQLite.

> Click **View** to open a notebook as a web page with all its code, outputs and charts.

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
| **NumPy basics** | Python lists vs NumPy arrays, creating arrays, indexing and slicing, statistics, stacking | [View](https://rislam21.github.io/data-management-with-python/01-numpy-and-linear-algebra/numpy_basics.html) |
| **Vectors and matrices** | 2D/3D vectors, vector arithmetic, dot product, identity matrix, matrix operations with plots | [View](https://rislam21.github.io/data-management-with-python/01-numpy-and-linear-algebra/vectors_and_matrices.html) |
| **Linear algebra examples** | Matrix operations visualised as heatmaps | [View](https://rislam21.github.io/data-management-with-python/01-numpy-and-linear-algebra/linear_algebra_examples.html) |

### 2. Pandas basics

| Notebook | What it covers | |
|---|---|---|
| **Pandas basics** | Reading data, `describe`/`info`, `loc`/`iloc`, missing values, mode and new columns (Titanic) | [View](https://rislam21.github.io/data-management-with-python/02-pandas-basics/pandas_basics.html) |
| **Sports activities analysis** | Excel data from 2012–2022: filtering activity types and distances, averages per activity, a new heart-rate feature | [View](https://rislam21.github.io/data-management-with-python/02-pandas-basics/pandas_sports_activities.html) |

### 3. Data cleaning and exploration

| Notebook | What it covers | |
|---|---|---|
| **Data cleaning with Pandas** | Dropping columns, fixing names, phone numbers and addresses, standardising Yes/No values | [View](https://rislam21.github.io/data-management-with-python/03-data-cleaning-and-exploration/data_cleaning_with_pandas.html) |
| **Cleaning and visualisation** | Cleaning a small dataset and plotting the result as bar charts | [View](https://rislam21.github.io/data-management-with-python/03-data-cleaning-and-exploration/data_cleaning_and_visualization.html) |
| **Winter sports exploration** | Removing and renaming columns, activity counts, summaries, correlation matrix and pair plots | [View](https://rislam21.github.io/data-management-with-python/03-data-cleaning-and-exploration/winter_sports_exploration.html) |
| **Cycling descriptive statistics** | Selecting columns and calculating descriptive statistics | [View](https://rislam21.github.io/data-management-with-python/03-data-cleaning-and-exploration/cycling_descriptive_statistics.html) |
| **Titanic analysis** | Removing redundant columns, filling missing ages, survival, fares and ages by class | [View](https://rislam21.github.io/data-management-with-python/03-data-cleaning-and-exploration/titanic_analysis.html) |
| **Data management skills summary** | Reading CSV and JSON, cleaning, conversions, Pandas/Matplotlib/Seaborn charts, SQLite create/read/update, linear algebra | [View](https://rislam21.github.io/data-management-with-python/03-data-cleaning-and-exploration/data_management_skills_summary.html) |

### 4. Data transformation

| Notebook | What it covers | |
|---|---|---|
| **Data scaling** | Standardisation and normalisation with scikit-learn (StandardScaler, MinMaxScaler, RobustScaler) | [View](https://rislam21.github.io/data-management-with-python/04-data-transformation/data_scaling.html) |
| **Time and datetime** | Timestamps, `datetime`, formatting, time zones with `pytz`, parsing date strings | [View](https://rislam21.github.io/data-management-with-python/04-data-transformation/time_and_datetime.html) |

### 5. Data visualisation

| Notebook | What it covers | |
|---|---|---|
| **Introduction to Matplotlib** | pyplot vs object-oriented API, line, scatter, bar and histogram charts, subplots, styles, saving figures | [View](https://rislam21.github.io/data-management-with-python/05-data-visualization/matplotlib_introduction.html) |

### 6. Regression analysis

| Notebook | What it covers | |
|---|---|---|
| **Regression analysis** | Simple linear regression (tips, penguins), statsmodels, multiple regression with 3D regression planes | [View](https://rislam21.github.io/data-management-with-python/06-regression-analysis/regression_analysis.html) |
| **Linear regression on a Seaborn dataset** | Train/test split, model fitting, evaluation and regression line (flights) | [View](https://rislam21.github.io/data-management-with-python/06-regression-analysis/seaborn_linear_regression.html) |

### 7. JSON, APIs and databases

| Notebook | What it covers | |
|---|---|---|
| **REST API** | Fetching COVID-19 and weather data from web APIs with `requests` | [View](https://rislam21.github.io/data-management-with-python/07-json-apis-and-databases/rest_api.html) |
| **JSON data analysis** | Loading JSON data into Python objects and Pandas | [View](https://rislam21.github.io/data-management-with-python/07-json-apis-and-databases/json_data_analysis.html) |
| **JSON to SQLite database** | Storing JSON data in an SQLite database and reading it back | [View](https://rislam21.github.io/data-management-with-python/07-json-apis-and-databases/json_to_sqlite_database.html) |

## Notes

- The notebooks are saved as HTML exports, so every output and chart is visible without running any code.
- Input data files (for example `Winter_sports.csv`, `Cycling.csv`, `patients.json`, `Activities2012-2022E.xlsx`) are not included. Seaborn datasets such as `tips`, `titanic`, `iris`, `penguins` and `flights` load automatically.

## Tools

Python · NumPy · Pandas · Matplotlib · Seaborn · scikit-learn · statsmodels · requests · SQLite · Jupyter
