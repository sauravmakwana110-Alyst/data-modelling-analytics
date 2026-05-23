# Data Modelling II — Analytics

A collection of applied analytics work from the Programming Statistics for Business and Data Modelling II courses, covering **multiple linear regression**, **classification techniques**, **KNN optimisation**, and **sampling methodology** — with written analysis and interpretation throughout.

Built across one individual project and three case analyses — Predictive Analytics (Sem 2), Conestoga College.

---

## Overview

This repo brings together four pieces of analytical work that progress from foundational regression modelling through to machine learning classification concepts, with a consistent focus on real-world business interpretation.

---

## Individual Project — Data Modelling II (`PROG8521`)

**File:** `individual-project/Data_Modelling_II_Individual_Project.docx`

**Business context:** Dupree Fuels — predicting household oil usage from weather and home characteristics.

**Dataset:** 40 customer records with the following predictors:

| Variable | Description |
|---|---|
| `Degree Days` | Measure of heating/cooling demand |
| `Home Index` | Composite score of home size/efficiency |
| `Number People` | Household size |
| `Oil Usage` | Target variable (gallons) |

**Methodology:**
- Multiple linear regression: `Oil Usage ~ Degree Days + Number People + Home Index`
- Coefficient interpretation and significance testing
- R² and Adjusted R² evaluation (R² = 0.784)
- Residual analysis and practical business recommendations

**Key findings:**
- `Degree Days` and `Home Index` are both highly significant predictors (p < 0.001)
- `Number People` is not statistically significant (p = 0.621) — dropped from actionable model
- Model explains 78.4% of variance in oil usage
- Practical recommendations: targeted seasonal marketing, tiered home-based pricing, energy efficiency programs

---

## Case Analyses — Programming Statistics for Business (`PROG8511`)

### Case 5 — Sampling Challenges in Market Research
**File:** `case-analyses/Case05_Sampling_Challenges.docx`

Analysis of sampling methodology challenges for a smartphone consumer preference study:
- Defining accessible vs. target population
- Challenges in real-time transaction sampling (high frequency, fragmented data, seasonal variation)
- Bias types: selection bias, nonresponse bias, coverage bias
- Comparison of simple random sampling vs. stratified sampling — recommendation and justification

### Case 17 — Classification Techniques in Data Science
**File:** `case-analyses/Case17_Classification_Techniques.docx`

Applied classification strategy for predicting ad click-through behaviour:
- End-to-end ML pipeline: preprocessing → feature engineering → model selection → evaluation
- Model comparison: Logistic Regression, Decision Trees, Random Forests, GBM
- Advantages/disadvantages of logistic regression vs. SVMs and decision trees
- Multi-label classification strategies: Binary Relevance, Classifier Chains, Multi-Output
- Cutoff probability trade-offs: recall vs. precision, false positive vs. false negative costs
- Justification for Naive Bayes in high-dimensional ad click scenarios

### Case 21 — Finding the Optimal K in KNN
**File:** `case-analyses/Case21_Optimal_K_KNN.docx`

Deep dive into K-Nearest Neighbours hyperparameter selection for customer churn prediction:
- Consequences of small K (overfitting, high variance) vs. large K (high bias, over-smoothing)
- Bias-variance trade-off explained in the context of churn data
- Signal-to-noise ratio (SNR) considerations and feature scaling (MinMaxScaler)
- Cross-validation strategy: stratified k-fold (5 or 10-fold) for imbalanced churn datasets
- Recommended K range: 3–15 with rationale by dataset size and noise level

---

## Repo Structure

```
data-modelling-analytics/
│
├── README.md
├── .gitignore
│
├── individual-project/
│   └── Data_Modelling_II_Individual_Project.docx   # Regression analysis — Dupree Fuels
│
├── case-analyses/
│   ├── Case05_Sampling_Challenges.docx             # Sampling methodology & bias
│   ├── Case17_Classification_Techniques.docx       # ML classification for ad prediction
│   └── Case21_Optimal_K_KNN.docx                  # KNN optimisation & cross-validation
│
└── outputs/                                        # Placeholder for charts/plots
```

---

## Skills Demonstrated

`Multiple Linear Regression` · `Coefficient Interpretation` · `Model Evaluation (R², F-statistic)` · `Classification (Logistic Regression, Random Forest, GBM, Naive Bayes)` · `KNN & Hyperparameter Tuning` · `Bias-Variance Trade-off` · `Cross-Validation` · `Sampling Methodology` · `Business Interpretation` · `R`

---

## Academic Context

**Courses:** Data Modelling II (PROG8521) · Programming Statistics for Business (PROG8511)  
**Program:** Post-Graduate Diploma in Predictive Analytics  
**Institution:** Conestoga College, Ontario, Canada  
**Semester:** Fall 2024
