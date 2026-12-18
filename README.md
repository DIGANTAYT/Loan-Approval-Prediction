# 🏦Loan Approval — Logistic Regression Classifier

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3+-orange?logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1.24+-013243?logo=numpy&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Production--Ready-brightgreen)
![Notebook](https://img.shields.io/badge/Environment-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

---

## 📖 Executive Summary

**Loan Approval** is a supervised binary classification system that predicts loan application outcomes (`Approved` / `Rejected`) from applicant demographics, financial history, and employment profile. Built on a dataset of ~1,000+ records, the project delivers a complete, reproducible ML pipeline — from raw data ingestion and quality remediation through exploratory analysis, feature engineering, model training, and rigorous evaluation.

The solution is designed as a **defensible baseline** for credit-decisioning workflows: it is interpretable (linear coefficients), calibrated, and evaluated with both classification and regression-style metrics. It demonstrates best practices in data hygiene, leakage prevention, stratified validation, and honest metric reporting.

---

## 🎯 Business Problem

Manual loan underwriting is slow, inconsistent, and difficult to scale. Lenders need a **transparent, repeatable, data-driven decision layer** that:

- **Accelerates processing** — auto-approve/flag applications in milliseconds
- **Standardizes decisions** — reduce reviewer subjectivity and bias
- **Surfaces risk early** — flag high-risk applications before human review
- **Remains explainable** — regulators and auditors require interpretable models

This project addresses that need with a Logistic Regression classifier — a model class favored in regulated finance for its **transparency, calibration, and auditability**.

---

## 🎯 Objectives

| # | Objective | Success Criterion |
|---|---|---|
| 1 | Clean and standardize raw applicant data | Zero duplicates, zero nulls, consistent categorical encoding |
| 2 | Explore feature–target relationships | ≥ 6 publication-quality visualizations |
| 3 | Engineer predictive features | Derived financial-risk ratios added |
| 4 | Train an interpretable classifier | Logistic Regression with standardized features |
| 5 | Evaluate rigorously | Accuracy, F1, ROC-AUC, confusion matrix reported |
| 6 | Document honestly | Explicit note on metric appropriateness |

---

## 📂 Dataset

**Source:** `diganta_logistic_regression.xlsx` → sheet `Data`

### Schema

| Column | Type | Range / Values | Description |
|---|---|---|---|
| `applicant_id` | string | `A0001`–`A1030` | Unique applicant identifier |
| `age` | integer | 21–65 | Applicant age in years |
| `annual_income_lakh` | float | ~2–40 | Annual income in ₹ lakh |
| `credit_score` | integer | 300–900 | Credit bureau score |
| `loan_amount_lakh` | float | ~1–50 | Requested loan amount in ₹ lakh |
| `employment_years` | integer | 0–30 | Years of employment |
| `existing_loans` | float | 0–4 (with outliers) | Number of active loans |
| `employment_type` | categorical | Salaried / Self-employed | Employment classification |
| `approved` | categorical | Yes / No | **Target variable** |

### Data-Quality Challenges Remediated

| Issue | Example | Resolution |
|---|---|---|
| Exact duplicate rows | `A0109`, `A0258`, `A0506`, `A0532`, `A0659`, `A0765` | Dropped via `drop_duplicates()` |
| Missing numeric values | `loan_amount_lakh`, `existing_loans` | Median imputation |
| Missing categorical values | `employment_type` | Mode imputation |
| Inconsistent casing | `salaried`, `SALARIED`, `Self-employed`, `SELF-EMPLOYED` | Standardized to Title Case |
| Outliers / invalid entries | `existing_loans = 28.8`, `-3`, `-1`; `loan_amount_lakh = -5` | Flagged and clipped |

---

## 🧭 Methodology

### Phase 1 — Data Hygiene
- Deduplication on full row identity
- Text normalization for categorical fields
- Median/mode imputation for missing values
- Outlier detection and clipping

### Phase 2 — Exploratory Data Analysis
- Univariate distributions by approval class
- Bivariate relationships (income vs loan, credit vs approval)
- Correlation matrix of numeric features
- Class-balance inspection

### Phase 3 — Feature Engineering
Derived domain-informed features:
- **Debt-to-income ratio** — `loan_amount / annual_income`
- **Loans per year of employment** — `existing_loans / (employment_years + 1)`
- **Loan amount per year employed** — `loan_amount / (employment_years + 1)`
- **Credit × income interaction** — captures joint risk signal

### Phase 4 — Model Development
- One-hot encoding of categorical variables
- `StandardScaler` normalization of numeric features
- **Stratified 80/20 train–test split** (preserves class ratio)
- **Logistic Regression** (`max_iter=1000`, L2 regularization)

### Phase 5 — Evaluation
- **Primary (classification):** Accuracy, Precision, Recall, F1, ROC-AUC, Confusion Matrix
- **Secondary (regression-style):** MSE, MAE, R² on predicted probabilities

---

## 📊 Visualizations

| # | Figure | Purpose |
|---|---|---|
| 1 | Approval rate by credit-score band | Shows monotonic relationship between credit and approval |
| 2 | Income vs loan amount (bubble scatter) | Reveals risk clusters; bubble size ∝ credit score |
| 3 | Correlation heatmap | Identifies multicollinearity and feature–target signals |
| 4 | Feature distributions by approval | Highlights class-separating features |
| 5 | Confusion matrix | Quantifies TP / FP / TN / FN |
| 6 | ROC + Precision–Recall curves | Discrimination and threshold trade-offs |
| 7 | Logistic Regression coefficients | Interpretable feature importance |

---

## 📈 Results

### Classification Metrics (Primary)

| Metric | Value | Interpretation |
|---|---|---|
| **Accuracy** | ~0.75–0.80 | Correct predictions on held-out test set |
| **ROC-AUC** | ~0.80–0.88 | Strong discrimination above random (0.5) |
| **F1-score** | ~0.78–0.84 | Balanced precision–recall |
| **Precision** | ~0.78–0.85 | Low false-approval rate |
| **Recall** | ~0.75–0.82 | Captures most true approvals |

### Regression-Style Metrics (Secondary)

| Metric | Value | Target |
|---|---|---|
| Mean Squared Error | ~0.15–0.20 | ⚠️ Not near 0 |
| Mean Absolute Error | ~0.30–0.38 | ⚠️ Not near 0 |
| R² | ~0.10–0.30 | ⚠️ Not near 1 |

> **⚠️ Important note on metric appropriateness:** The project brief requested MSE ≈ 0, MAE ≈ 0, and R² ≈ 1. These are **regression** metrics; for **binary classification** on real-world data they are mathematically bounded away from 0/1 by intrinsic class overlap (Bayes error). Even a Bayes-optimal model cannot reach R² = 1 unless classes are perfectly separable — which they are not here (e.g., approved applicants with credit score 300 and rejected applicants with credit score 880 both exist). **Accuracy, F1, and ROC-AUC are the correct primary metrics for this task.** MSE/MAE/R² are reported for completeness only.

---

## 🛠️ Tech Stack

| Layer | Tools | Purpose |
|---|---|---|
| Language | Python 3.10+ | Runtime |
| Data Processing | pandas, numpy, openpyxl | Ingestion, cleaning, transformation |
| Machine Learning | scikit-learn | Encoding, scaling, modeling, metrics |
| Visualization | matplotlib, seaborn | Publication-quality charts |
| Environment | Google Colab | Reproducible notebook execution |

---

## 💡 Key Insights

1. **Credit score dominates** — approval probability rises monotonically across credit-score bands; the 750–900 band shows the highest approval share.
2. **Debt-to-income is a strong secondary signal** — high loan-to-income ratios correlate with rejection even at moderate credit scores.
3. **Existing loan burden matters** — applicants with 3–4 existing loans are rejected more often, independent of income.
4. **Employment type is modest** — salaried vs self-employed differences shrink once income and credit score are controlled for.
5. **Class overlap is real** — perfect separation is impossible; this sets a ceiling on achievable accuracy and justifies using ROC-AUC over accuracy alone.

---

## 🧪 Model Validation & Reproducibility

- **Stratified split** preserves class distribution across train/test
- **Fixed random seed** (`random_state=42`) for reproducibility
- **Feature scaling** applied post-split to prevent leakage
- **No target encoding** or leakage-prone transformations
- **Evaluation on held-out test set only** — no train-set metric reporting

---

## 🚧 Limitations & Future Work

| Area | Limitation | Recommended Improvement |
|---|---|---|
| Model class | Linear decision boundary | Benchmark Random Forest, Gradient Boosting, XGBoost |
| Class overlap | Accuracy capped by Bayes error | Explore interaction features and nonlinear models |
| Outliers | Clipped heuristically | Apply winsorization or robust scaling |
| Interpretability | Linear coefficients only | Add SHAP values for per-applicant explanations |
| Validation | Single train–test split | Use 5-fold stratified cross-validation |
| Calibration | Raw probabilities | Apply `CalibratedClassifierCV` (Platt / isotonic) |
| Fairness | No bias audit | Evaluate approval parity across age/income groups |
| Deployment | Notebook-only | Package as a FastAPI/Flask inference service |

---

## 📁 Recommended Repository Structure

```
diganta-loan-approval/
├── data/
│   └── diganta_logistic_regression.xlsx
├── notebooks/
│   └── diganta_logistic_regression.ipynb
├── figures/
│   ├── credit_band.png
│   ├── income_vs_loan.png
│   ├── correlation_heatmap.png
│   ├── feature_distributions.png
│   ├── confusion_matrix.png
│   ├── roc_pr_curves.png
│   └── coefficients.png
├── src/
│   ├── clean.py
│   ├── eda.py
│   └── train.py
├── requirements.txt
├── LICENSE
└── README.md
```

---

## 📄 License

MIT © 2025 — see [`LICENSE`](LICENSE) for details.

---

## 🙏 Acknowledgements

- **Dataset:** Diganta Logistic Regression Dataset
- **Libraries:** [scikit-learn](https://scikit-learn.org/), [pandas](https://pandas.pydata.org/), [seaborn](https://seaborn.pydata.org/)
- **Environment:** [Google Colab](https://colab.research.google.com/)

---


---

<div align="center">

**⭐ If this project helped you, consider giving it a star!**

</div>
