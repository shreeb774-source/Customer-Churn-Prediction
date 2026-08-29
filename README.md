# Customer-Churn-Prediction
Customer Churn Prediction using Python, EDA, Logistic Regression, and Random Forest with Accuracy, Recall, and ROC-AUC evaluation.
# Customer Churn Prediction

## 📌 Project Overview

Customer churn refers to customers discontinuing their services. The goal of this project is to analyze customer data and predict whether a customer is likely to churn.

This project uses data analysis and machine learning techniques to identify important factors associated with customer churn and build predictive models.

## 🎯 Objectives

- Analyze customer churn patterns
- Perform data cleaning and preprocessing
- Conduct Exploratory Data Analysis (EDA)
- Identify important factors influencing churn
- Build machine learning models for churn prediction
- Compare model performance using Accuracy, Recall, and ROC-AUC

## 📊 Dataset

The project uses the Telco Customer Churn dataset.

The dataset contains customer information such as:

- Customer demographics
- Tenure
- Monthly Charges
- Total Charges
- Contract type
- Internet Service
- Payment Method
- Churn status

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🔍 Project Steps

1. Import Required Libraries
2. Load the Dataset
3. Dataset Overview
4. Data Types and Missing Values
5. Data Cleaning
6. Exploratory Data Analysis
7. Feature Engineering
8. Categorical Variable Encoding
9. Train-Test Split
10. Feature Scaling
11. Logistic Regression
12. Random Forest
13. Model Evaluation
14. Feature Importance Analysis
15. ROC Curve Analysis
16. Business Insights
17. Final Conclusion

## 🤖 Machine Learning Models

### Logistic Regression

- Accuracy: 80.70%
- Recall: 56.68%
- ROC-AUC: 84.18%

### Random Forest

- Accuracy: 79.28%
- Recall: 51.07%
- ROC-AUC: 82.64%

## 📈 Model Comparison

| Model | Accuracy | Recall | ROC-AUC |
|---|---:|---:|---:|
| Logistic Regression | 80.70% | 56.68% | 84.18% |
| Random Forest | 79.28% | 51.07% | 82.64% |

Based on the evaluation results, Logistic Regression performed better than Random Forest for this dataset.

## 🔑 Important Features

The Random Forest feature importance analysis identified the following among the most important features:

- TotalCharges
- Tenure
- MonthlyCharges
- Payment Method
- Internet Service
- Contract Type
- Online Security
- Paperless Billing

## 💡 Business Insights

The analysis shows that customer tenure, monthly charges, total charges, contract type, payment method, and internet service are important factors related to customer churn.

These insights can help businesses identify customers who may be at risk of leaving and develop suitable customer retention strategies.

## 🏁 Conclusion

This project demonstrates how Python and machine learning can be used to analyze customer churn and predict the likelihood of customers leaving a service.

Among the two models evaluated, Logistic Regression achieved the best overall performance with an accuracy of 80.70% and a ROC-AUC score of 84.18%.

The project provides useful insights that can support data-driven customer retention strategies.

## 📁 Project Files

- `Customer_Churn_Prediction.ipynb` – Complete analysis and machine learning implementation
- `WA_Fn-UseC_-Telco-Customer-Churn.csv` – Dataset
- `README.md` – Project documentation

## 👩‍💻 Author

Bhagyashree
