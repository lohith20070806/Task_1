# Customer Churn Prediction using Machine Learning

## Overview

This project develops a supervised machine learning model to predict whether a customer is likely to churn. Two classification algorithms, Logistic Regression and Random Forest, are trained and evaluated using the Telco Customer Churn dataset.

The project includes complete data preprocessing, model training, evaluation, visualization, and comparison.

---

## Dataset

**Dataset:** Telco Customer Churn Dataset

Target Variable:
- Churn
  - 0 = No Churn
  - 1 = Churn

---

## Features

- Data preprocessing
- Missing value handling
- Label Encoding
- Feature Scaling
- Train-Test Split
- 5-Fold Cross Validation
- Logistic Regression
- Random Forest
- Model Evaluation
- Confusion Matrix
- ROC Curve
- Feature Importance
- Customer Prediction Example

---

## Machine Learning Algorithms

- Logistic Regression
- Random Forest Classifier

---

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

---

## Results

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|--------|----------|-----------|--------|----------|---------|
| Logistic Regression | 79.91% | 64.26% | 54.81% | 59.16% | 84.03% |
| Random Forest | 78.78% | 62.98% | 48.66% | 54.90% | 82.47% |

Logistic Regression achieved the best overall performance and was selected as the final model.

---

## Project Structure

```
Task1/

│── Customer_Churn_Classification.ipynb

│── customer_churn_data.csv

│── models_performance_comparison.png

│── README.md

│── project_documentation.md

│── requirements.txt
```

---

## How to Run

1. Install the required libraries

```
pip install -r requirements.txt
```

2. Open the notebook

```
Customer_Churn_Classification.ipynb
```

3. Run all cells sequentially.

---

## Author

AI Internship Project

Customer Churn Prediction using Machine Learning