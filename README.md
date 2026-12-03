# Invoice Payment Delay Prediction

## Project Overview

This project focuses on predicting invoice payment delays using Machine Learning techniques. The goal is to estimate the number of days an invoice payment may be delayed and help businesses improve cash-flow planning.

The project includes data preprocessing, feature engineering, regression modeling, model evaluation, and data leakage handling.

---

## Problem Statement

Late invoice payments can affect business cash flow and financial planning. This project aims to develop a Machine Learning regression model that predicts invoice payment delay days using invoice and customer-related information.

---

## Dataset

**Dataset:** Global B2B Invoice & Payments Dataset

**Dataset Size:**
- Rows: 48,839
- Columns: 23

The dataset contains:
- Customer details
- Invoice information
- Invoice amount
- Payment terms
- Invoice dates
- Payment status

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Google Colab
- Machine Learning

---

## Data Preprocessing

The following steps were performed:

- Converted date columns into datetime format
- Created date-based features (year, month, day)
- Handled missing values
- Removed empty columns
- Applied One-Hot Encoding for categorical variables

---

## Target Variable

Created target variable:

**payment_delay_days**

Formula:

```
Payment Delay Days = Clear Date - Due Date
```

This represents the number of days an invoice payment was delayed.

---

## Machine Learning Models

The following regression models were developed:

- Baseline Model
- Ridge Regression
- Random Forest Regressor
- Gradient Boosting Regressor

---

## Model Performance

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Baseline | 2.77 | 9.81 | - |
| Ridge Regression | 1.55 | 3.34 | 0.874 |
| Random Forest | 0.59 | 2.63 | 0.922 |
| Final Gradient Boosting | 1.97 | 5.45 | 0.664 |

---

## Data Leakage Handling

During feature analysis, the feature `days_to_pay` was identified as a data leakage feature because it is generated after payment completion.

To build a realistic prediction system, this feature was removed and the model was retrained using only invoice-time available information.

---

## Feature Importance

Important factors affecting payment delay prediction:

- Customer Payment Terms
- Posting Date Month
- Due Date Month
- Clear Date Month
- Invoice Amount

---

## Project Workflow

```
Data Collection
        ↓
Data Cleaning
        ↓
Feature Engineering
        ↓
Data Preprocessing
        ↓
Model Training
        ↓
Model Evaluation
        ↓
Final Model Selection
```

---

## Saved Model Files

The repository contains:

- `invoice_payment_delay_regression_model.pkl`
- `invoice_model_features.pkl`

These files can be used for future invoice payment delay predictions.

---

## Conclusion

This project demonstrates the use of Machine Learning for predicting invoice payment delays.

The final model provides a realistic prediction approach by handling data leakage and using relevant invoice and customer information to support better cash-flow management.
