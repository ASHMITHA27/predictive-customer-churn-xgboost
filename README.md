# Predictive Customer Churn Analysis for a Telecom Company

## 1. Project Overview

This project develops a machine learning solution to predict customer churn in a telecommunications company.

Customer churn occurs when customers discontinue their subscriptions or services. The objective is to identify customers who are more likely to leave and understand the factors influencing their decisions.

The project uses Exploratory Data Analysis (EDA), feature engineering, machine learning algorithms, model evaluation and SHAP explainability.

## 2. Dataset

**Dataset:** IBM Telco Customer Churn Dataset (Kaggle)

**Original dataset:** `WA_Fn-UseC_-Telco-Customer-Churn.csv`

- Total records: 7,043
- Original features: 21
- Target variable: `Churn`
- Churn categories: Yes and No

The dataset contains customer demographics, account information, subscription details, services and billing information.

## 3. Project Structure

```text
predictive-customer-churn-telecom/
│
├── data/
│   ├── raw/
│   │   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│   ├── telco_churn_cleaned.csv
│   └── telco_churn_featured.csv
│
├── models/
│   ├── weighted_xgboost_final.joblib
│   └── weighted_xgboost_threshold.json
│
├── reports/
│   ├── EDA visualisations
│   ├── Model evaluation graphs
│   ├── SHAP explainability graphs
│   └── SHAP feature importance CSV
│
├── Telco_Churn_Kaggle_Analysis.ipynb
├── requirements.txt
├── README.md
└── DATA_DICTIONARY.md
```

## 4. Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- XGBoost
- SHAP
- JupyterLab

## 5. Project Workflow

### Data Cleaning
- Inspected missing values and data types.
- Converted `TotalCharges` into a numerical feature.
- Handled missing values using appropriate preprocessing.

### Exploratory Data Analysis
- Analysed customer churn distribution.
- Studied churn by contract type and internet service.
- Examined tenure, monthly charges and payment methods.
- Investigated customer characteristics associated with churn.

### Feature Engineering
Created additional features, including:
- TotalChargesPerTenure
- ServiceCount
- IsMonthToMonth
- HasOnlineSecurity

### Machine Learning Models
The following algorithms were evaluated:
1. Logistic Regression
2. Random Forest
3. XGBoost

Hyperparameter tuning and stratified cross-validation were performed using training data.

### Final Model
The selected model is a class-weighted XGBoost classifier.

The classification threshold was selected using out-of-fold training predictions.

## 6. Final Model Performance

**Final model:** Weighted XGBoost

**Test dataset:** 1,409 customers

| Metric | Result |
|---|---:|
| Accuracy | 78.42% |
| Precision | 57.35% |
| Recall | 72.99% |
| F1-score | 64.24% |
| ROC-AUC | 84.72% |

**Selected classification threshold:** 0.5784

### Confusion Matrix

| Actual / Predicted | No Churn | Churn |
|---|---:|---:|
| No Churn | 832 | 203 |
| Churn | 101 | 273 |

## 7. Model Explainability

SHAP (SHapley Additive exPlanations) was used to understand the features influencing the final model's predictions.

The most influential features include:

1. Month-to-month contract
2. Customer tenure
3. No online security
4. Fiber optic internet service
5. No technical support
6. Two-year contract
7. Electronic check payment method
8. Monthly charges
   
SHAP summary, feature-importance and individual-customer explanation plots are available in the `reports/` folder.

## 8. Business Recommendations

- Introduce suitable retention programmes for month-to-month customers.
- Improve onboarding and engagement for newer customers.
- Promote online security and technical support services.
- Monitor customer satisfaction among fiber optic users.
- Investigate payment-related customer concerns.
- Use churn predictions to prioritise retention outreach.

## 9. Installation and Execution

### Step 1: Clone or download the project
Open Command Prompt or Terminal and run:

```bash
git clone https://github.com/ASHMITHA27/predictive-customer-churn-xgboost.git
```

Move into the project folder:

```bash
cd predictive-customer-churn-xgboost
```

Open the project folder in your development environment, such as VS Code or JupyterLab.


### Step 2: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Launch JupyterLab

```bash
jupyter lab
```

### Step 4: Open the notebook

Open:

`Telco_Churn_Kaggle_Analysis.ipynb`

Run the notebook cells in order to reproduce the analysis.

## 10. Conclusion

The project demonstrates how machine learning and explainable AI can support customer churn prediction in the telecommunications industry.

The final weighted XGBoost model achieved a test ROC-AUC of 0.8472 and recall of 72.99%.

The findings can help telecom businesses identify customers at risk of leaving and develop more informed customer-retention strategies.

This project is an educational predictive modelling exercise and has not been validated as a production deployment.
