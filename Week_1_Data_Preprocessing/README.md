
# Week 1: Python for Machine Learning & Data Preprocessing

## Overview
This folder contains the Week 1 deliverables for the **Explainable Loan Risk Assessment** (`LoanGuard_Risk_Engine`) project.

## Files Included
- `Loan_credit_Risk.ipynb` — Complete Jupyter notebook covering data loading, EDA, validation, and outlier handling.
- `loan_risk_dataset.csv` — Raw loan applicant dataset.
- `Week1_ML_Data_Preprocessing_Report-v2.docx` — Detailed Word report documenting each preprocessing step.

## Key Steps Performed
1. **Load the Data:** Imported NumPy, Pandas, Matplotlib, Seaborn and loaded `loan_risk_dataset.csv`.
2. **EDA:** Checked shape, info, descriptive statistics, missing values, categorical/numerical separation, `loan_status` target balance, outlier boxplots (`person_age > 100`, `person_emp_length > 60`), and correlation heatmap.
3. **Data Validation & Outlier Handling:** Created `df_copy`, removed duplicates, filtered unrealistic ages (18–100), validated employment length (`<= person_age` and `<= 60` while preserving `NaN`s), kept positive income and loan amounts, and verified interest rate range (`5.42` – `23.22`).
