# CustomerPulse AI
#An Intelligent Customer Satisfaction Prediction and Service Analytics System for E-Commerce

## Project Overview

This project develops an end-to-end Machine Learning solution to predict Customer Satisfaction (CSAT) Scores using customer support interaction data and customer feedback remarks.

The project follows the complete Data Science lifecycle, including Data Understanding, Exploratory Data Analysis (EDA), Data Preprocessing, Feature Engineering, Feature Selection, Class Imbalance Handling, Machine Learning Model Development, Hyperparameter Optimization, Model Explainability, and Model Deployment Preparation.

## Key Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* XGBoost
* TF-IDF Vectorization
* SMOTE
* GridSearchCV
* Joblib

## Workflow

### 1. Data Understanding

* Dataset exploration
* Data type analysis
* Missing value identification
* Duplicate detection

### 2. Exploratory Data Analysis (EDA)

* CSAT distribution analysis
* Customer behavior analysis
* Support channel analysis
* Issue category analysis
* Correlation analysis
* Business insights extraction

### 3. Data Preprocessing

* Missing value treatment
* Duplicate removal
* Categorical encoding
* Text preprocessing

### 4. Feature Engineering

Created business-relevant features:

* Response_Time_Minutes
* Remark_Length
* Word_Count
* Positive_Feedback_Flag

### 5. Feature Selection

* Variance Threshold
* Correlation Analysis

### 6. Data Transformation & Scaling

* Log Transformation
* Standard Scaling

### 7. Handling Imbalanced Dataset

* SMOTE (Synthetic Minority Oversampling Technique)

### 8. Machine Learning Models

* Logistic Regression
* Random Forest
* XGBoost
* Decision Tree

### 9. Hyperparameter Optimization

* GridSearchCV
* Cross Validation

### 10. Model Explainability

* Logistic Regression Coefficient-Based Feature Importance

### 11. Model Deployment Preparation

* Model Serialization using Joblib
* Model Loading
* Prediction on Unseen Data

## Results

| Model               | Accuracy |
| ------------------- | -------: |
| Logistic Regression |   71.34% |
| XGBoost             |   71.31% |
| Random Forest       |   71.20% |
| Decision Tree       |   70.61% |

## Best Model

Logistic Regression achieved the highest accuracy and demonstrated excellent performance on TF-IDF text features. Therefore, it was selected as the final deployment model.

## Business Impact

* Automated Customer Satisfaction Prediction
* Early Identification of Dissatisfied Customers
* Improved Customer Experience Monitoring
* Data-Driven Decision Making
* Enhanced Customer Retention Strategies
* Support Process Optimization

## Repository Contents

```text
Customer-Satisfaction-Prediction/
│
├── Customer_Satisfaction_Prediction.ipynb
├── best_logistic_regression_model.joblib
├── README.md
└── requirements.txt
```

## Author

Machine Learning Project demonstrating the complete end-to-end ML pipeline from data exploration to deployment-ready model development.
