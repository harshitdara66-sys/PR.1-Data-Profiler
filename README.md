# Customer Purchase Data Profiling

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)

Data acquisition, cleaning and exploratory data analysis (EDA) of a 500-record customer purchase dataset. This is the data-understanding stage that precedes a customer **churn prediction** model.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Business Objective](#2-business-objective)
3. [Repository Structure](#3-repository-structure)
4. [Tech Stack](#4-tech-stack)
5. [Installation and Setup](#5-installation-and-setup)
6. [Dataset Description](#6-dataset-description)
7. [Methodology](#7-methodology)
8. [Data Quality Summary](#8-data-quality-summary)
9. [Exploratory Analysis Outputs](#9-exploratory-analysis-outputs)
10. [Known Limitations and Improvements](#10-known-limitations-and-improvements)
11. [Roadmap](#11-roadmap)
12. [Contributing and Code Standards](#12-contributing-and-code-standards)
13. [Author and Contact](#13-author-and-contact)

---

## 1. Project Overview

| Item | Details |
| --- | --- |
| **Notebook** | `data_profiling.ipynb` |
| **Input data** | `Customer_Purchase_Data.csv` (500 rows x 10 columns) |
| **Target variable** | `Churn` (0 = retained, 1 = churned) |
| **Scope** | Data loading, quality checks, cleaning, univariate / bivariate / multivariate EDA |
| **Output** | Cleaned DataFrame and visual profile of customer behaviour |

## 2. Business Objective

Losing customers reduces revenue and profitability. This project profiles customer purchasing behaviour (frequency, spend, recency and tenure) to:

- Understand the structure and quality of the available data.
- Identify patterns and relationships linked to customer churn.
- Prepare a clean dataset for a supervised binary classification model.

## 3. Repository Structure

```
.
├── data_profiling.ipynb          # Main analysis notebook
├── data/
│   └── Customer_Purchase_Data.csv  # Input dataset (not committed; see Setup)
├── requirements.txt              # Python dependencies
└── README.md                     # Project documentation
```

> The notebook currently reads the CSV from an absolute local path. See [Known Limitations](#10-known-limitations-and-improvements).

## 4. Tech Stack

| Library | Purpose |
| --- | --- |
| `pandas` | Data loading, cleaning and aggregation |
| `numpy` | Numerical operations |
| `matplotlib` | Core plotting (histograms, figure control) |
| `seaborn` | Statistical plots (bar plot, heatmap, pair plot) |
| `jupyter` | Interactive notebook environment |

Python 3.9 or later is recommended.

## 5. Installation and Setup

```bash
# 1. Clone the repository
git clone <repository-url>
cd <repository-folder>

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# 4. Add the dataset
mkdir data
# Copy Customer_Purchase_Data.csv into ./data/

# 5. Update the path in the loading cell
#    df = pd.read_csv("data/Customer_Purchase_Data.csv")

# 6. Launch the notebook
jupyter notebook data_profiling.ipynb
```

Run all cells from top to bottom (**Kernel > Restart & Run All**).

## 6. Dataset Description

**Shape:** 500 rows x 10 columns. One row per customer.

| Column | Type | Description |
| --- | --- | --- |
| `Customer_ID` | int | Unique customer identifier (1001 to 1500) |
| `Age` | int | Customer age in years (18 to 70) |
| `Gender` | category | Customer gender (`Male` / `Female`) |
| `Income` | float | Customer income (15,000 to 109,219) |
| `Purchases` | int | Number of purchases made (2 to 24) |
| `Total_Purchase` | float | Total amount spent (1,326.69 to 49,793.02) |
| `Average_Order_Value` | float | Average spend per order (250.00 to 3,885.30) |
| `Days_Since_Last_Purchase` | int | Days since the last purchase (1 to 180) |
| `Customer_Tenure` | int | Length of the customer relationship (1 to 72; unit not specified in the data) |
| `Churn` | int | Target: `0` = retained, `1` = churned |

**Target distribution:** the mean of `Churn` is 0.16, so roughly **16% of customers churned**. The classes are imbalanced, which matters for model training and evaluation.

> Currency and the unit of `Customer_Tenure` are not stated in the dataset. Confirm them with the data owner before reporting.

## 7. Methodology

```mermaid
flowchart LR
    A[Load CSV] --> B[Initial Inspection]
    B --> C[Missing Value Handling]
    C --> D[Data Type Correction]
    D --> E[Univariate EDA]
    E --> F[Bivariate EDA]
    F --> G[Multivariate EDA]
```

### Part B: Data Acquisition
1. Import libraries (`pandas`, `numpy`, `matplotlib`, `seaborn`).
2. Load the CSV into a DataFrame.
3. Initial exploration with `head()`, `shape`, `info()` and `describe()`.

### Data Cleaning
| Step | Action | Method |
| --- | --- | --- |
| Missing numeric values | `Income` filled with the column mean | `fillna(mean)` |
| Missing categorical values | `Gender` filled with the most frequent value | `fillna(mode)` |
| Data types | `Gender` converted to `category`; `Total_Purchase` converted to numeric | `astype`, `pd.to_numeric` |
| Irrelevant columns | Step present but disabled (commented out) | n/a |

### Part D: Exploratory Data Analysis
| Analysis | Plot | Variables |
| --- | --- | --- |
| Univariate | Histogram | `Age`, `Income`, `Purchases` |
| Bivariate | Bar plot (mean) | `Gender` vs `Total_Purchase` |
| Multivariate | Correlation heatmap | All numeric columns except `Customer_ID` |
| Multivariate | Pair plot coloured by `Churn` | `Age`, `Income`, `Purchases` |

## 8. Data Quality Summary

| Column | Missing (before) | Missing (after cleaning) | Treatment |
| --- | --- | --- | --- |
| `Gender` | 5 | 0 | Mode imputation |
| `Income` | 8 | 0 | Mean imputation |
| `Average_Order_Value` | 6 | **6** | **Not yet handled** |
| All other columns | 0 | 0 | None required |

## 9. Exploratory Analysis Outputs

The notebook produces the following visualisations:

- Distribution of customer age, income and number of purchases.
- Average total purchase by gender.
- Correlation heatmap of numeric features.
- Pair plot of age, income and purchases, split by churn status.

Run the notebook to view the figures. Interpret the correlation heatmap and pair plot together with the class imbalance noted above.

## 10. Known Limitations and Improvements

| # | Issue | Recommendation |
| --- | --- | --- |
| 1 | **Hard-coded absolute path** (`/Users/dara/Downloads/...`) breaks on other machines. | Use a relative path or a config variable. |
| 2 | **`Average_Order_Value` still has 6 missing values** after cleaning. | Impute with `Total_Purchase / Purchases`, or the median. |
| 3 | **Mean imputation on `Income`** is sensitive to outliers (max is about 109k against a median of about 52k). | Consider median imputation and compare the effect. |
| 4 | **Redundant conversion:** `Total_Purchase` is already `float64`. | Remove, or keep only as a validation step. |
| 5 | **Disabled "drop columns" cell** uses `inplace=True` inside an assignment, which would return `None`. | Remove the cell, or rewrite as `df = df.drop(columns=[...], errors="ignore")`. Do not drop `Churn`; it is the target and is used as the plot hue. |
| 6 | **Mixed plotting libraries** (matplotlib for histograms, seaborn for the rest). | Standardise on one style for consistency. |
| 7 | **Possible multicollinearity:** `Total_Purchase`, `Purchases` and `Average_Order_Value` are closely related. | Check variance inflation or correlation before modelling. |
| 8 | **Class imbalance** (about 16% churn). | Use stratified splits and metrics such as recall, F1 and ROC-AUC rather than accuracy alone. |
| 9 | **No duplicate or outlier checks** are performed. | Add `df.duplicated().sum()` and an IQR-based outlier review. |
| 10 | **Notebook outputs are stored** in the file. | Clear outputs before committing to version control. |

## 11. Roadmap

- [ ] Resolve the missing `Average_Order_Value` values.
- [ ] Add duplicate and outlier analysis.
- [ ] Feature engineering (e.g. purchase rate per month of tenure).
- [ ] Train baseline models: Logistic Regression, Random Forest, XGBoost.
- [ ] Evaluate with Accuracy, Precision, Recall, F1-Score, Confusion Matrix and ROC-AUC.
- [ ] Package the pipeline into reusable Python modules with unit tests.
- [ ] Deploy the model with Flask or FastAPI and add performance monitoring.

## 12. Contributing and Code Standards

- Create a feature branch from `main` (`feature/<short-description>`).
- Follow PEP 8 and keep cells small, with a markdown header describing each step.
- Make the notebook runnable end to end (**Restart & Run All**) before opening a pull request.
- Do not commit raw customer data. Keep datasets out of version control (`.gitignore`).
- Clear notebook outputs before committing.

## 13. Author and Contact

| | |
| --- | --- |
| **Author** | _Your Name_ |
| **Team / Department** | _Team Name_ |
| **Email** | _your.email@company.com_ |
| **Version** | 1.0.0 |
| **Last updated** | December 2026 |

> **Data confidentiality:** this dataset contains customer information. Handle it according to your company's data protection and privacy policy.
