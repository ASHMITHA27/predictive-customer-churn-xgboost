# Business Insight Report – Predictive Customer Churn

## 1. Project Overview
This project uses machine learning to predict customer churn in a telecommunications company and identify factors associated with customers leaving the service.

## 2. Key Business Findings
- Month-to-month contracts: 42.71% churn rate.
- One-year contracts: 11.27% churn rate.
- Two-year contracts: 2.83% churn rate.
- Fiber optic customers: 41.89% churn rate.
- DSL customers: 18.96% churn rate.
- Average tenure of churned customers: 17.98 months.
- Average tenure of retained customers: 37.57 months.

## 3. Final Model
**Selected model:** Weighted XGBoost Classifier

**Selected threshold:** 0.5784

| Metric | Test result |
|---|---:|
| Accuracy | 78.42% |
| Precision | 57.35% |
| Recall | 72.99% |
| F1-score | 64.24% |
| ROC-AUC | 84.72% |

### Confusion Matrix

| Actual / Predicted | No Churn | Churn |
|---|---:|---:|
| No Churn | 832 | 203 |
| Churn | 101 | 273 |

## 4. SHAP Findings
The strongest model-influencing features were:
1. Month-to-month contract

2. Customer tenure
3. No online security
4. Fiber optic internet service
5. No technical support
6. Two-year contract
7. Electronic check payment method
8. Monthly charges

## 5. Business Recommendations
- Provide suitable loyalty incentives to month-to-month customers.
- Improve onboarding for new customers.
- Promote online security and technical support.
- Monitor customer satisfaction among fiber optic users.
- Review payment-related customer concerns.
- Prioritise appropriate retention outreach for customers identified as churn risks.

## 6. Conclusion
The weighted XGBoost model achieved 84.72% ROC-AUC and 72.99% recall on the held-out test set. SHAP analysis helps explain the factors influencing predictions. The model can support customer-retention decisions but requires further validation before live deployment.
