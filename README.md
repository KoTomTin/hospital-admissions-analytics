# Hospital Admissions Predictive Analytics

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-SQLite-lightgrey?logo=sqlite)
![scikit-learn](https://img.shields.io/badge/ML-scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

> **MSc Data Science Coursework** — End-to-end analysis of hospital admission records (2017–2019) to predict patient length of stay and clinical outcomes, using SQL, statistical analysis, and machine learning.

**Author:** Kaung Khant Tin

---

## Project Overview

Hospitals generate vast amounts of patient data across registration, clinical history, and laboratory results. This project builds a full data science pipeline — from SQL-based ETL to interpretable machine learning — to answer two key clinical questions:

1. **What factors determine how long a patient stays in hospital?**
2. **Can we predict whether a patient will be discharged or die?**

The findings aim to support clinical decision-making, early identification of high-risk patients, and more efficient resource allocation.

---

## Dataset

Nine Excel datasets covering **14,861 patient admissions** across three years and three clinical domains:

| Domain | Tables | Key Variables |
|--------|--------|---------------|
| Registration | 3 (one per year) | Age, gender, location, admission type, length of stay, outcome |
| Clinical History | 3 (one per year) | Smoking, alcohol, diabetes, hypertension, 28 comorbidities |
| Laboratory | 3 (one per year) | Haemoglobin, TLC, platelets, glucose, urea, creatinine, BNP |

> Dataset sourced from Kaggle. Place raw `.xlsx` files in `data/raw/` before running the notebooks.

---

## Project Structure

```
hospital-admissions-analytics/
│
├── data/
│   ├── raw/                        ← Original Excel files (9 datasets)
│   └── hospital_admissions.db      ← SQLite database (auto-created by notebook 01)
│
├── notebooks/
│   ├── 01_data_ingestion_sql.ipynb ← ETL pipeline: Excel → SQLite + SQL exploration
│   ├── 02_data_preparation.ipynb   ← Cleaning, imputation, feature engineering
│   ├── 03_univariate_eda.ipynb     ← Summary statistics and distribution plots
│   ├── 04_time_series.ipynb        ← Monthly admission trends (2017–2019)
│   ├── 05_bivariate_analysis.ipynb ← LOS and outcome vs demographics + lab values
│   └── 06_modelling.ipynb          ← Poisson regression + 3-model classification + SHAP
│
├── outputs/
│   ├── figures/                    ← All exported plots (PNG)
│   ├── model_metrics.csv           ← Model performance results
│   └── report.html                 ← Full project report (open in browser)
│
├── archive/                        ← Original coursework files (reference only)
├── requirements.txt
└── .gitignore
```

---

## Methodology

### Data Pipeline
Raw Excel files are loaded via an **ETL pipeline** into a **SQLite database**. SQL queries (JOINs, window functions, CTEs, aggregations) are used for initial data exploration, before Python/pandas takes over for more complex analysis.

### Analysis Stages

| Notebook | Method | Purpose |
|----------|--------|---------|
| 01 | ETL + SQL | Ingest data, explore with SQL queries |
| 02 | Data wrangling | Impute, recode, engineer features |
| 03 | Univariate analysis | Understand each variable in isolation |
| 04 | Time series | Identify seasonal patterns in admissions |
| 05 | Bivariate analysis | Relationships between variables and outcomes |
| 06 | Predictive modelling | Predict LOS and patient outcome |

### Predictive Models

**Task 1 — Length of Stay (LOS)**
- **Poisson Regression** — appropriate for count data (right-skewed integers)
- Predictors: demographic and medical history variables

**Task 2 — Patient Outcome (Discharge vs Expiry)**

| Model | Why chosen |
|-------|-----------|
| Logistic Regression | Fast, interpretable baseline |
| XGBoost | Gradient boosting — handles complex interactions, `scale_pos_weight` for imbalance |
| Random Forest | Robust ensemble, `class_weight='balanced'` for imbalance |

- **Class imbalance** (93% discharge, 7% expiry) is addressed in all models
- **Primary metric:** F2-score (prioritises recall — missing a patient who dies is costlier than a false alarm)
- **Explainability:** SHAP values identify which features drive predictions

---

## Results

| Model | Accuracy | Recall | F2-Score | ROC-AUC |
|-------|----------|--------|----------|---------|
| Logistic Regression | 86.3% | 81.5% | 0.630 | 0.928 |
| Random Forest | 93.1% | 81.5% | 0.734 | 0.957 |
| **XGBoost** | **92.5%** | **85.1%** | **0.744** | **0.959** |

XGBoost achieves the highest F2-score and recall. SHAP analysis identifies **urea, creatinine, and BNP** as the strongest mortality predictors — consistent with renal impairment as a key clinical driver.

---

## Key Findings

- **63%** of patients were male; **69%** arrived via emergency admission
- **ACS (acute coronary syndrome)** was the most prevalent comorbidity (36%)
- Emergency patients stay **2 days longer** on average (Mann-Whitney p < 0.0001)
- **Emergency admission and shock** are the dominant mortality predictors (SHAP); **urea, TLC, and glucose** are the strongest lab-based predictors
- **CKD patients** have the longest stays (median 7 days vs 5 days)
- January is the peak admission month; admissions trough in April–August

---

## How to Run

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Run notebooks in order
```bash
jupyter notebook notebooks/01_data_ingestion_sql.ipynb
```
Run notebooks 01 through 06 in sequence. All outputs are saved to `outputs/`.

### 3. View the report
Open `outputs/report.html` in any browser for the full project report with embedded figures.

---

## Tech Stack

| Category | Tools |
|----------|-------|
| Language | Python 3.10+ |
| Data | pandas, numpy, SQLite, openpyxl |
| Visualisation | matplotlib, seaborn |
| Machine Learning | scikit-learn, XGBoost |
| Explainability | SHAP |
| Statistics | scipy, statsmodels |

---

## Skills Demonstrated

- **SQL** — ETL pipeline, multi-table JOINs, window functions, CTEs, aggregations
- **Data wrangling** — missing value imputation, feature engineering, normalisation
- **Statistical analysis** — descriptive stats, Mann-Whitney U tests, correlation analysis
- **Time series analysis** — trend detection, seasonality, year-on-year comparison
- **Machine learning** — model comparison, class imbalance handling, F2-score optimisation
- **Model explainability** — SHAP global feature importance
- **Data visualisation** — publication-quality plots with matplotlib/seaborn

---

*This project was completed as part of the Principles of Data Science module, MSc Data Science.*
