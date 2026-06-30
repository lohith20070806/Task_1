# Customer Churn Prediction using Machine Learning

## Objective

The objective of this project is to predict customer churn using supervised machine learning algorithms and compare their performance using multiple evaluation metrics.

---

# Dataset

Dataset Name:
Telco Customer Churn Dataset

Target Variable:
Churn

Total Records:
7043

Features:
20

---

# Data Preprocessing

The following preprocessing steps were performed:

- Removed unnecessary Customer ID column.
- Converted TotalCharges to numeric format.
- Handled missing values using median imputation.
- Encoded categorical variables using LabelEncoder.
- Standardized numerical features using StandardScaler.
- Split the dataset into training and testing sets.

---

# Machine Learning Models

Two classification algorithms were implemented:

1. Logistic Regression
2. Random Forest Classifier

Additionally, 5-Fold Cross Validation was used to evaluate model stability.

---

# Evaluation Metrics

The following evaluation metrics were calculated:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC

Confusion Matrix and ROC Curve were also generated.

---

# Results

## Logistic Regression

Accuracy:
79.91%

Precision:
64.26%

Recall:
54.81%

F1 Score:
59.16%

ROC-AUC:
84.03%

---

## Random Forest

Accuracy:
78.78%

Precision:
62.98%

Recall:
48.66%

F1 Score:
54.90%

ROC-AUC:
82.47%

---

# Model Comparison

Logistic Regression outperformed Random Forest across all evaluation metrics.

Therefore, Logistic Regression was selected as the final model.

---

# Conclusion

This project demonstrates the complete supervised machine learning pipeline for customer churn prediction.

The workflow included:

- Data preprocessing
- Feature engineering
- Model training
- Cross-validation
- Performance evaluation
- Visualization
- Model comparison

The Logistic Regression model achieved the highest predictive performance with an accuracy of 79.91% and ROC-AUC of 84.03%, making it the preferred model for customer churn prediction.

---

# Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook
