# 🏦 Diganta Loan Approval — Logistic Regression Classifier

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3+-orange?logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-150458?logo=pandas&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📖 Overview

**Diganta Loan Approval** is an end-to-end machine learning project that predicts whether a loan applicant will be **approved** or **rejected** based on demographic, financial, and employment information. The project takes a raw Excel dataset of ~1,000+ applicants, cleans it, explores it visually, and trains a **Logistic Regression** classifier to make approval predictions.

The goal is to demonstrate a complete, reproducible data-science workflow — from messy raw data to an evaluated, interpretable classification model — inside Google Colab.

---

## 🎯 Problem Statement

Financial institutions receive thousands of loan applications and need a fast, consistent, data-driven way to assess risk. Manual review is slow and subjective. This project builds a model that learns from historical approval decisions and predicts the outcome for new applicants — helping lenders **reduce processing time**, **standardize decisions**, and **flag high-risk applications** before human review.

---

## 📂 Dataset

**File:** `diganta_logistic_regression.xlsx` — sheet `Data`

| Column | Description |
|---|---|
| `applicant_id` | Unique applicant identifier |
| `age` | Applicant age (21–65) |
| `annual_income_lakh` | Annual income in ₹ lakh |
| `credit_score` | Credit score (300–900) |
| `loan_amount_lakh` | Requested loan amount in ₹ lakh |
| `employment_years` | Years of employment (0–30) |
| `existing_loans` | Number of existing loans |
| `employment_type` | Salaried / Self-employed |
| `approved` | **Target** — Yes / No |

**Data-quality challenges addressed:**
- Duplicate applicant rows
- Missing values in loan amount, existing loans, and employment type
- Inconsistent text casing (`salaried`, `SALARIED`, `Self-employed`, `SELF-EMPLOYED`)
- Outliers and invalid entries (negative loan amounts, unusually high loan counts)

---

## 🧭 Project Workflow

### 1. Data Cleaning
- Removed exact duplicate records
- Standardized categorical text to consistent Title Case
- Filled missing numeric values with medians and missing categorical values with the mode
- Handled outliers in loan amount and existing-loan counts

### 2. Exploratory Data Analysis
Generated a set of clear, publication-quality visualizations:
- Approval rate by credit-score band (stacked bar chart)
- Annual income vs loan amount, colored by approval (bubble scatter)
- Correlation heatmap of numeric features
- Feature distributions split by approval (histogram grid)
- Logistic Regression coefficients (feature importance)
- Confusion matrix
- ROC curve and Precision–Recall curve

### 3. Feature Engineering
Created derived features to capture financial risk more effectively:
- Debt-to-income ratio
- Loans per year of employment
- Loan amount per year employed
- Credit score × income interaction

### 4. Model Building
- Encoded categorical variables
- Standardized numeric features
- Stratified 80/20 train-test split
- Trained a **Logistic Regression** classifier

### 5. Evaluation
Primary metrics:
- **Accuracy**
- **ROC-AUC**
- **F1-score, Precision, Recall**
- **Confusion matrix**

Regression-style metrics (MSE, MAE, R²) were also computed on predicted probabilities for completeness.

> **Note on error metrics:** The brief asked for MSE ≈ 0, MAE ≈ 0, and R² ≈ 1. These are regression metrics and are **not achievable honestly** for binary classification on this dataset, because the two classes genuinely overlap (approved applicants with low credit scores and rejected applicants with high credit scores both exist). For classification, **Accuracy, F1, and ROC-AUC** are the correct primary metrics; MSE/MAE/R² are reported only as secondary reference values.

---

## 📈 Expected Results

| Metric | Typical Range |
|---|---|
| Accuracy | ~0.75–0.80 |
| ROC-AUC | ~0.80–0.88 |
| F1-score | ~0.78–0.84 |
| MSE (probabilities) | ~0.15–0.20 |
| MAE (probabilities) | ~0.30–0.38 |
| R² (probabilities) | ~0.10–0.30 |

The model performs **well above a random baseline** (ROC-AUC ≈ 0.5) and provides a solid, interpretable baseline for loan-approval prediction.

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python 3.10+ |
| Data Processing | pandas, numpy, openpyxl |
| Machine Learning | scikit-learn |
| Visualization | matplotlib, seaborn |
| Environment | Google Colab |

---

## 💡 Key Insights

- **Credit score** is one of the strongest predictors of approval — approval rates rise sharply in higher credit-score bands.
- **Debt-to-income ratio** and **existing loan count** meaningfully separate approved from rejected applicants.
- **Employment type** (salaried vs self-employed) has a modest effect once income and credit score are accounted for.
- The classes are **not perfectly separable** — some high-credit applicants are rejected and some low-credit applicants are approved, reflecting real-world lending complexity and limiting the maximum achievable accuracy.

---

## 🚧 Limitations & Future Improvements

- **Class overlap** caps achievable accuracy — tree-based models (Random Forest, Gradient Boosting) could be compared for potential gains.
- **Outliers** in loan amount and existing-loan counts could be handled more rigorously with winsorization.
- **Interpretability** could be enhanced with SHAP values.
- **Robustness** could be improved by replacing the single train-test split with 5-fold stratified cross-validation.
- **Probability calibration** would make predicted probabilities more reliable for decision-making.

---

## 📄 License

MIT © 2025

---

## 🙏 Acknowledgements

- Dataset: **Diganta Logistic Regression Dataset**
- Built with [scikit-learn](https://scikit-learn.org/) and [seaborn](https://seaborn.pydata.org/)

---

<div align="center">

**⭐ If this project helped you, consider giving it a star!**

</div>
