# Credit Default Prediction: Tree-Based Model Benchmark

## Overview

This project evaluates multiple machine learning models for predicting borrower default risk. The goal is to identify which modeling approach provides the best balance between predictive performance and business usability in an imbalanced credit risk setting.

The analysis compares:

- Logistic Regression
- Random Forest
- Gradient Boosting
- XGBoost

In addition to model benchmarking, the project explores feature importance using SHAP and demonstrates how decision threshold optimization can improve lending decisions.

---

## Business Problem

Financial institutions need to identify borrowers who are likely to default on their loans.

A model that accurately predicts default risk can help:

- Reduce credit losses
- Improve loan approval decisions
- Better allocate risk capital
- Support risk management strategies

Because defaults are relatively rare, the project focuses on metrics appropriate for imbalanced classification problems.

---

## Dataset

The project uses a synthetic dataset modeled after the structure of the Kaggle "Give Me Some Credit" competition dataset.

Dataset characteristics:

- 150,000 borrowers
- Approximately 7% default rate
- Missing values in selected features
- Realistic credit risk relationships

Features include:

- Revolving credit utilization
- Age
- Debt ratio
- Monthly income
- Credit line counts
- Delinquency history
- Number of dependents

Target:

- SeriousDlqin2yrs (Default / No Default)

---

## Methodology

### 1. Data Preparation

- Missing value imputation
- Feature scaling
- Train/Test split (80/20)

### 2. Exploratory Data Analysis

- Class imbalance analysis
- Feature distributions
- Correlation analysis

### 3. Model Training

Four models were trained and compared:

| Model | Purpose |
|---------|---------|
| Logistic Regression | Baseline model |
| Random Forest | Bagging ensemble |
| Gradient Boosting | Sequential boosting |
| XGBoost | Advanced gradient boosting |

### 4. Model Evaluation

Performance measured using:

- ROC-AUC
- Precision-Recall AUC
- F1 Score

### 5. Model Explainability

SHAP values were used to:

- Identify key drivers of default
- Explain model predictions
- Improve transparency

### 6. Threshold Optimization

Rather than using the default 0.50 probability cutoff, multiple thresholds were evaluated to maximize business performance.

---

## Key Findings

- All models achieved similar ROC-AUC performance (~0.80)
- Precision-Recall metrics provided a more realistic assessment due to class imbalance
- XGBoost produced the strongest overall performance
- Delinquency history and revolving credit utilization were the strongest predictors of default
- Threshold optimization significantly improved F1 score compared to the default classification threshold

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- XGBoost
- SHAP
- Matplotlib
- Seaborn

---

## Project Structure

```text
credit-default-prediction/
│
├── credit_default_analysis.ipynb
├── run_analysis.py
├── requirements.txt
├── README.md
├── plots/
│   ├── 01_class_distribution.png
│   ├── 02_feature_distributions.png
│   ├── 03_correlation_heatmap.png
│   ├── 04_roc_pr_curves.png
│   ├── 05_shap_beeswarm.png
│   ├── 06_shap_bar.png
│   └── 07_threshold_optimization.png
│
└── model_comparison.csv
```

---

## How to Run

Clone the repository:

```bash
git clone <repository-url>
cd credit-default-prediction
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run analysis:

```bash
python run_analysis.py
```

---

## Future Improvements

- Train on a real-world credit dataset
- Add hyperparameter tuning
- Deploy as a web application
- Build an interactive Power BI or Tableau dashboard
- Incorporate cost-sensitive lending decisions

---

## Author

Ratana Kin

Mathematical Economics | Data Science

Forecasting Analyst | Data Analytics | Machine Learning

## Development Notes

This project was developed with the assistance of AI coding tools, including Claude. The project concept, model design, interpretation of results, testing, documentation, and project structure were reviewed and curated by the author.
