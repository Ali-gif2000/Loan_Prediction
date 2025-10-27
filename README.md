# Loan Eligibility Prediction using Machine Learning

A machine learning project to predict whether a bank loan application will be approved using applicant demographic and
financial information.

---

## Project Overview

This project builds a classification model to help banks automate initial loan screening. I preprocessed the data, ran
EDA, tested multiple models, and selected Logistic Regression as the final model.

**Final model:** Logistic Regression  
**Test Accuracy:** **83.74%**

---

## Dataset

The dataset contains various features about loan applicants, such as:

| Feature             | Description                           |
|---------------------|---------------------------------------|
| `Gender`            | Male/Female                           |
| `Married`           | Applicant marital status              |
| `Dependents`        | Number of dependents                  |
| `Education`         | Applicant education level             |
| `Self Emplyed`      | Works for themself or employed        |
| `ApplicantIncome`   | Income of applicant                   |
| `CoapplicantIncome` | Income of coapplicant                 |
| `LoanAmount`        | Loan amount (in thousands)            |
| `Loan_Amount_Term`  | Term of loan in months                |
| `Credit_History`    | Credit history meets guidelines (1/0) |
| `Property_Area`     | Urban/Semiurban/Rural                 |
| `Loan_Status`       | Target variable (Y/N)                 |

**Source:** Kaggle Loan Prediction Dataset

---

## Workflow

1. Data Cleaning & Missing Value Imputation
2. Exploratory Data Analysis (EDA)
3. Feature Encoding & Scaling
4. Model Training & Comparison (Logistic Regression, Decision Tree, Random Forest, SVM, KNN, MLP)
5. Model Evaluation & Selection
6. Feature Importance Analysis

---

## Model Performance (test set)

| Model               |      Accuracy |
|---------------------|--------------:|
| Logistic Regression | 0.8293 (~83%) |
| K-Nearest Neighbors | 0.7398 (~74%) |
| ANN                 |          0.84 |
| Random Forest       | 0.8292 (~83%) |

Although the Artificial Neural Network achieved a slightly higher accuracy of 84% compared to Linear Regression’s 83%, 
the difference is minimal. Considering that Linear Regression is computationally efficient, consumes less energy, and 
provides better interpretability of feature impacts, it is a more practical choice for this task.
---

## Example Metrics (selected model: Logistic Regression)

- **Accuracy:** ~82.9%
- **Class N (not approved):** precision 0.88, recall 0.42, f1 0.57 (support = 33)
- **Class Y (approved):** precision 0.82, recall 0.98, f1 0.89 (support = 90)

**Interpretation:** The model prioritizes catching approved applicants (high recall for Y). Consider balancing or tuning
for a different business objective (e.g., minimizing false approvals).

---

## Future Work

- Experiment with class-imbalance methods (class_weight, SMOTE)
- Probability calibration and threshold tuning for business risk profiles
- Deployment using Streamlit / Flask with a simple UI/dashboard
