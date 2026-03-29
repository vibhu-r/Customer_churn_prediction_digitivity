# Customer Churn Prediction
## Assessment 4 – AI and Machine Learning

## About
This project predicts whether a customer will churn or not
using machine learning models trained on a Kaggle dataset.
Two ML models are compared along with a rule-based approach.

## Dataset
- Source: Kaggle – Customer Churn Dataset
- Rows: 64374
- Columns: 12
- Target: Churn (1 = Churned, 0 = Retained)
- Key Features: Age, Tenure, Support Calls, Payment Delay,
  Subscription Type, Contract Length, Total Spend

## Models Used
- Decision Tree Classifier
- Random Forest Classifier
- Rule-Based Logic (if-else conditions)

## Results

| Model         | Accuracy |
|---------------|----------|
| Decision Tree |  0.61    |
| Random Forest |  0.65    |
| Rule-Based    |  0.64    |

## Libraries Required
pip install pandas numpy scikit-learn matplotlib seaborn

## How to Run
1. Clone this repository
2. Install the required libraries
3. Open customer_churn.ipynb in VSCode or Jupyter
4. Run all cells in order from top to bottom

## Files
- customer_churn.ipynb            → Jupyter Notebook
- customer_churn_dataset.csv      → Kaggle Dataset
- model_comparison_summary.md     → Model Comparison
- model_comparison.png            → Accuracy Chart
- README.md                       → This file