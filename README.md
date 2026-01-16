
# 💼 Freelancer Earnings & Success Analysis using EDA and Machine Learning

## 📌 Project Overview
This project presents a **comprehensive exploratory data analysis (EDA) and applied machine learning study** on a freelancer earnings dataset.
The objective is to:

- Understand **income dynamics** in freelance marketplaces
- Analyze **job categories and platform effects**
- Evaluate the feasibility of **income prediction**
- Build an interpretable model for **observed success consistency classification**

The project follows a **structured, end-to-end data science workflow**, emphasizing:
- Careful data understanding
- Domain-aware exploratory analysis
- Honest modeling evaluation
- Interpretability and analytical judgment over inflated performance

---

## 🗂️ Dataset Description
- **Rows:** 1,950 freelancers  
- **Columns:** 15 original features  
- **Primary Targets:**
  - `Earnings_USD` (continuous, regression)
  - `Successful` (binary classification, derived)

### Feature Categories
- **Freelancer Profile:** experience level, job category  
- **Platform Attributes:** platform, payment method  
- **Client Context:** client region, project type  
- **Performance Metrics:** job success rate, client rating, rehire rate  
- **Economic Metrics:** hourly rate, marketing spend, total earnings  

The dataset contains **no missing values and no duplicate records**.

---

## 📁 Project Structure

```
freelancer-earnings-analysis/
│
├── data/
│   ├── raw/
│   │   └── freelancer_earnings_bd.csv
│   └── processed/
│       └── freelancer_processed.csv
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_preprocessing.ipynb
│   ├── 03_eda.ipynb
│   ├── 04_job_category_analysis.ipynb
│   ├── 05_platform_comparison.ipynb
│   ├── 06_income_prediction.ipynb
│   └── 07_success_classification.ipynb
│
└── README.md
```

---

## 📓 Notebook Summary

### 01. Data Understanding
- Dataset inspection and structure
- Feature documentation (data dictionary)
- Missing value and duplicate validation
- Range checks for key numerical variables

### 02. Data Preprocessing
- Definition of binary success target
- One-hot encoding of categorical variables
- Feature scaling for numerical variables
- Stratified train–test splitting
- Leakage-aware preprocessing pipeline

### 03. Exploratory Data Analysis (EDA)
- Earnings distribution and skewness analysis
- Experience level, platform, and category comparisons
- Relationship between ratings, success rates, and earnings
- Correlation analysis and interpretation

### 04. Job Category Analysis
- Average earnings vs normalized earnings per job
- Success and rehire rate comparison
- Composite performance scoring
- Trade-offs between volume, value, and retention

### 05. Platform Comparison
- Platform-wise earnings comparison
- Experience-controlled platform effects
- Marketing efficiency analysis
- Stability vs retention visualization

### 06. Income Prediction
- Linear regression with log-transformed target
- Random Forest regression for non-linear modeling
- Cross-validation to validate poor performance
- Feature importance diagnostics
- Honest assessment of predictability limits

### 07. Observed Success Consistency Classification
- Binary classification of consistent success
- Logistic Regression and Decision Tree models
- Evaluation using precision, recall, F1, and ROC-AUC
- Cross-validation and overfitting caution
- Coefficient-based interpretability

---

## 📊 Key Findings
- Freelancer earnings are **highly skewed and weakly predictable**
- Income prediction performs poorly even with non-linear models
- **Performance consistency** is much easier to classify than income
- Rehire rate, success rate, and client rating are dominant indicators
- Platform and category effects exist but do not dominate outcomes

---

## ⚠️ Conceptual Notes & Limitations
- Success classification predicts **observed consistency**, not future success
- Income is influenced by unobserved factors (negotiation, budgets, algorithms)
- No causal inference is claimed
- Static snapshot data limits temporal modeling

---

## 🚀 Potential Extensions
- Time-series or panel data analysis
- Survival analysis of freelancer careers
- Causal modeling of platform effects
- Deployment as a decision-support dashboard

---

## 🛠️ Tools & Libraries
Python (pandas, numpy), matplotlib, seaborn, scikit-learn

---

## 🔁 Reproducibility
All analyses can be reproduced by running the notebooks sequentially from 01 to 07 using the provided datasets.

---

## 👩‍💻 Author
**Gayatri Shelar**  
B.Sc. IT (2022–2026), N. M. College, Mumbai
