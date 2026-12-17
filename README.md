# Customer Purchase Data Profiling

Data acquisition, cleaning and exploratory data analysis (EDA) of the `Customer_Purchase_Data.csv` dataset, implemented in a single Jupyter notebook (`data_profiling.ipynb`).

## Table of Contents

1. [Overview](#overview)
2. [Project Structure](#project-structure)
3. [Requirements](#requirements)
4. [Setup and Usage](#setup-and-usage)
5. [Notebook Workflow](#notebook-workflow)
6. [Dataset](#dataset)
7. [Known Issues and Recommendations](#known-issues-and-recommendations)
8. [Author and Contact](#author-and-contact)

## Overview

The notebook profiles customer purchase data to understand its structure, quality and key relationships before further modelling. It covers:

- **Part B – Data Acquisition:** loading the CSV and performing an initial inspection.
- **Data Cleaning:** missing-value handling and data-type correction.
- **Part D – Exploratory Data Analysis:** univariate, bivariate and multivariate analysis with visualisations.

## Project Structure

```
.
├── data_profiling.ipynb        # Main analysis notebook
├── Customer_Purchase_Data.csv  # Input dataset (not included in repo)
└── README.md
```

## Requirements

- Python 3.9+
- Jupyter Notebook or JupyterLab

Python libraries:

| Library      | Purpose                         |
| ------------ | ------------------------------- |
| `pandas`     | Data loading and manipulation   |
| `numpy`      | Numerical operations            |
| `matplotlib` | Plotting                        |
| `seaborn`    | Statistical visualisation       |
| `scipy`      | Statistical functions           |

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

## Setup and Usage

1. Clone or download this project.
2. Place `Customer_Purchase_Data.csv` in the project folder.
3. Update the file path in the data-loading cell:

   ```python
   df = pd.read_csv("Customer_Purchase_Data.csv")
   ```

   The notebook currently uses a local absolute path (`/Users/dara/Downloads/...`), which must be changed for your environment.
4. Launch Jupyter and run all cells in order:

   ```bash
   jupyter notebook data_profiling.ipynb
   ```

## Notebook Workflow

### Part B – Data Acquisition
- Import libraries and load the dataset.
- Initial exploration: `head()`, `shape`, `info()`, `describe()`.

### Data Cleaning
- Check missing values with `isnull().sum()`.
- Handle missing data by removal (`dropna`) or imputation (mean for numeric columns, mode for categorical columns).
- Correct data types: `Gender` to `category`, `Total_Purchase` to numeric.

### Part D – Exploratory Data Analysis

| Analysis     | Visualisation                                                         |
| ------------ | --------------------------------------------------------------------- |
| Univariate   | Histograms with KDE for `Age`, `Income` and `Purchase`                |
| Bivariate    | Gender vs Total Purchase (bar plot); Income vs Total Purchase (scatter) |
| Multivariate | Correlation heatmap; pair plot of `Age`, `Income`, `Purchases` by `Churn` |

## Dataset

Columns referenced in the notebook:

| Column           | Description                          |
| ---------------- | ------------------------------------ |
| `Customer_ID`    | Unique customer identifier           |
| `Age`            | Customer age                         |
| `Gender`         | Customer gender (categorical)        |
| `Income`         | Customer income                      |
| `Total_Purchase` | Total purchase value                 |
| `Purchase(s)`    | Purchase measure (see issues below)  |
| `Churn`          | Churn indicator (used as plot hue)   |

## Known Issues and Recommendations

- **Hard-coded file path:** replace with a relative path or a configurable variable.
- **Redundant cleaning steps:** `dropna()` runs before the imputation steps, so no missing values remain for the mean/mode fills. Use either removal or imputation, not both.
- **Inconsistent column names:** the notebook uses `Purchase`, `Purchases` and `Total_Purchase`. Confirm the actual column names in the CSV, as mismatches will raise a `KeyError`.
- **Commented-out drop step:** the "drop irrelevant columns" cell is disabled. Dropping `Churn` would break the pair plot, which uses it as `hue`.
- **Unused import:** `scipy.stats` and `numpy` are imported but not used yet.

## Author and Contact

- **Author:** _Your name_
- **Team / Department:** _Your team_
- **Contact:** _your.email@company.com_
- **Last updated:** December 2026
