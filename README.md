# Early-Stage SaaS Customer Churn Prediction

Early-stage customer churn prediction using interpretable machine learning models under class imbalance.

> **Dataset Credit:** This project uses the SaaS churn dataset and business scenario created by **River @ Rivalytics**. The machine learning pipeline, feature engineering, model development, explainability analysis, evaluation, and dashboard implementation were developed independently as part of this project.

---

## Project Overview

Customer churn is one of the most important business challenges for SaaS companies. The goal of this project is to identify customers at risk of churning before the actual churn event occurs, enabling proactive retention strategies.

This project implements an end-to-end machine learning workflow covering:

- Multi-table data integration
- Feature engineering
- Exploratory Data Analysis (EDA)
- Class imbalance handling
- Logistic Regression
- Random Forest
- XGBoost
- SHAP explainability
- Dashboard visualization

---

## Dataset

The project uses a relational SaaS dataset consisting of five interconnected business tables:

| Table | Description |
|---------|-------------|
| Accounts | Customer profile information |
| Subscriptions | Billing and subscription details |
| Feature Usage | Product engagement and activity |
| Support Tickets | Customer support interactions |
| Churn Events | Customer churn labels |

### Dataset Summary

- ~500 customer accounts
- ~4000 customer snapshots
- ~9.5% churn rate
- Multi-table relational structure
- Binary classification problem

Target Variable:

- **0 = Active Customer**
- **1 = Churned Customer**

---

## Machine Learning Pipeline

```text
Raw SaaS Tables
       │
       ▼
Data Aggregation
       │
       ▼
Feature Engineering
       │
       ▼
Exploratory Data Analysis
       │
       ▼
Data Preprocessing
       │
       ▼
Class Imbalance Handling
       │
       ▼
Model Training
       │
       ▼
Model Evaluation
       │
       ▼
SHAP Explainability
       │
       ▼
Dashboard Visualization
```

---

## Feature Engineering

Features were engineered from multiple customer behavior sources.

### Usage Features

- Login activity
- Product engagement
- Feature adoption
- Usage frequency

### Subscription Features

- Subscription age
- Customer tenure
- Revenue indicators
- Contract metrics

### Support Features

- Ticket count
- Support activity
- Customer issue indicators

### Derived Features

- Ratio metrics
- Behavioral summaries
- Aggregated customer statistics

---

## Models Evaluated

### Logistic Regression

- Interpretable baseline model
- Fast and efficient

### Random Forest

- Ensemble-based classifier
- Captures non-linear relationships
- Best overall performance

### XGBoost

- Gradient boosting framework


---

## Class Imbalance Handling

The dataset contains a significant class imbalance (~9.5% churn rate).

Techniques explored:

### Class Weights

- Logistic Regression
- Random Forest
- XGBoost

### Scale_Pos_Weight

- XGBoost imbalance handling

### SMOTE-Tomek

Combination of:

- SMOTE (Synthetic Minority Oversampling)
- Tomek Links (Boundary Cleaning)

Purpose:

- Improve minority class representation
- Reduce class overlap
- Improve churn detection

---

## Explainability

Interpretability was a major focus of this project.

### Feature Importance

Used to identify key churn drivers.

### SHAP (SHapley Additive exPlanations)

Used for:

- Global model interpretation
- Local prediction explanations
- Feature contribution analysis
- Business insight generation

---

## Results

### Best Model

**Random Forest**

### Best ROC-AUC

**0.6294**

### Key Findings

- Customer engagement signals contain meaningful churn information.
- Class imbalance significantly impacts predictive performance.
- Random Forest outperformed Logistic Regression and XGboost .
- SHAP improved transparency and interpretability.
- Early-stage churn prediction remains challenging due to noisy behavioral patterns.

---

## Dashboard

A local dashboard was developed to visualize:

- Model comparison
- Performance metrics
- Feature importance
- Churn insights
- Risk prediction
- ML pipeline overview

### Dashboard Features

- Overview Page
- Model Results
- Feature Analysis
- Pipeline Visualization
- Risk Prediction Interface

> Add dashboard screenshots here.

---

## Tech Stack

### Programming

- Python

### Data Analysis

- Pandas
- NumPy

### Machine Learning

- Scikit-Learn
- XGBoost
- Imbalanced-Learn

### Explainability

- SHAP

### Visualization

- Matplotlib
- Seaborn

### Dashboard

- Flask

---

## Repository Structure

```text
├── data/
│   ├── ravenstack_accounts.csv
│   ├── ravenstack_subscriptions.csv
│   ├── ravenstack_feature_usage.csv
│   ├── ravenstack_support_tickets.csv
│   └── ravenstack_churn_events.csv
│
├── notebooks/
│   ├── feature_engineering.ipynb
│   ├── modeling_basic.ipynb
│   ├── modeling_imbalance.ipynb
│   └── dashboard.ipynb
│
├── models/
│   ├── model.pkl
│   ├── scaler.pkl
│   ├── feature_cols.pkl
│   └── model_meta.pkl
│
├── final_df.csv
├── README.md
└── requirements.txt
```

---

## Future Improvements

- Stratified K-Fold Cross Validation
- Hyperparameter Optimization
- Ensemble Stacking
- Real-world SaaS datasets
- Cloud deployment
- Real-time inference
- Model monitoring and drift detection

---

## Acknowledgments

### Dataset & Business Scenario

**Author:** River @ Rivalytics

Credit to River @ Rivalytics for creating the SaaS churn dataset, business context, and churn prediction challenge used in this project.

### Independent Contributions

The following components were developed independently:

- Data aggregation pipeline
- Feature engineering
- Exploratory data analysis
- Logistic Regression baseline
- Random Forest modeling
- XGBoost modeling
- Class imbalance experiments (Class Weights, scale_pos_weight, SMOTE-Tomek)
- SHAP explainability
- Evaluation framework
- Dashboard development

---

## Author

**Ankur**

Machine Learning • Data Science • Predictive Analytics

Feel free to connect, provide feedback, or discuss machine learning, churn prediction, and interpretable AI.