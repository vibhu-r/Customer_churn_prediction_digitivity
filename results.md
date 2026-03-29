# Results

## Dataset Info
- Source: Kaggle – Customer Churn Dataset
- Total Rows: 64374
- Columns: 12
- Target Column: Churn (1 = Churned, 0 = Retained)

## Model Accuracy

| Model         | Accuracy |
|---------------|----------|
| Decision Tree |  0.61    |
| Random Forest |  0.65    |
| Rule-Based    |  0.64    |

## Observations
- Random Forest gave the highest accuracy of 0.65
- Rule-Based logic scored close at 0.64 using only 3 rules
- Decision Tree scored lowest at 0.61
- All three models performed similarly on this dataset
- Key churn indicators used: Support Calls, Payment Delay, Tenure

## Conclusion
Random Forest is the best performing model with 0.65 accuracy.
It performed better than Decision Tree by reducing overfitting
through multiple trees. Rule-Based logic scored close at 0.64
which shows that Support Calls and Payment Delay are strong
indicators of customer churn even without any model training.