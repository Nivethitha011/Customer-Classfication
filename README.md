# Customer-Classfication

## Project Overview

This project focuses on classifying telecom customers based on their likelihood of leaving the company (Customer Churn) using Logistic Regression, a supervised machine learning classification algorithm.

The model analyzes customer information such as tenure, monthly charges, total charges, contract type, internet service, payment method, and technical support to predict whether a customer will leave the company or continue using its services.

## Dataset

**Dataset Name:** Telco Customer Churn

**Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/blastchar/telco-customer-churn

The dataset contains customer information from a telecommunications company, including service details, account information, and churn status.

## Features Used

The following independent variables are selected for classification:

- Tenure
- MonthlyCharges
- TotalCharges
- Contract
- InternetService
- PaymentMethod
- TechSupport

**Target Variable:** Churn

- Yes – Customer has left the company.
- No – Customer continues using the service.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook
- VS Code

## Machine Learning Algorithm

**Logistic Regression**

Logistic Regression is a supervised machine learning algorithm used for classification problems. It predicts whether a customer belongs to the Churn or Non-Churn category.

## Project Workflow

1. Load the customer dataset.
2. Explore and understand the dataset.
3. Handle missing values.
4. Select relevant features and the target variable.
5. Convert categorical data into numerical format using One-Hot Encoding.
6. Split the dataset into training and testing sets.
7. Scale numerical features.
8. Train the Logistic Regression model.
9. Predict customer churn.
10. Evaluate model performance using accuracy.

## Model Evaluation

The model performance is evaluated using Accuracy Score.

Accuracy measures the proportion of correctly predicted customer classifications out of all predictions.

## Project Objective

The main objective of this project is to identify customers who are likely to leave a telecommunications company using machine learning classification techniques.

This project demonstrates how Logistic Regression can be applied to customer churn prediction and how data preprocessing, feature selection, model training, and evaluation work together in a machine learning workflow.

## Conclusion

This project demonstrates the implementation of a Logistic Regression model for telecom customer classification. By analyzing customer details and service usage information, the model predicts customer churn and evaluates its performance using accuracy.
