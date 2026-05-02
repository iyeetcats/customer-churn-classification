# Customer Churn Classification

Predicting customer churn for a telecom company using classical ML models.

## Problem Statement
Customer churn costs telecom companies significant revenue. This project 
builds a classification model to identify at-risk customers before they leave, 
enabling targeted retention strategies.

## Dataset
IBM Telco Customer Churn dataset — 7,043 customer records, 21 features.  
Source: [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

## Approach
- Exploratory Data Analysis to identify churn patterns
- Preprocessing: encoding, scaling, null handling
- Class imbalance handled with SMOTE
- Models compared: Logistic Regression, Random Forest, XGBoost
- Evaluation: Confusion Matrix, Classification Report, ROC-AUC

## Results
| Model | Accuracy | Churn Recall | AUC |
|---|---|---|---|
| Logistic Regression | 0.75 | 0.74 | 0.827 |
| Random Forest | 0.77 | 0.65 | 0.818 |
| XGBoost | 0.76 | 0.66 | 0.807 |

**Best model:** Logistic Regression — highest recall and AUC.

## Key Findings
- High monthly charges are the strongest churn predictor
- Early tenure customers (0–5 months) are highest risk
- Month-to-month contracts churn at far higher rates than annual contracts

## Tech Stack
Python, pandas, scikit-learn, XGBoost, imbalanced-learn, matplotlib, seaborn

## How to Run
1. Clone the repo
2. Install dependencies: `pip install -r requirements.txt`
3. Open `customer_churn_classification.ipynb`
4. Run all cells top to bottom