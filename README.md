# telecom-customer-churn-prediction
End-to-end telecom customer churn analysis and prediction using machine learning, with churn risk classification and retention recommendations.

## Project Overview

Customer churn is a major challenge for telecommunications companies. Losing existing customers can reduce revenue and increase the cost of acquiring new customers.

This project uses customer information and service-related features to predict whether a customer is likely to leave the company.

The objective is to support customer retention by identifying potential churners, estimating their churn probability, and assigning a risk category.

## Business Problem

Customer churn is a significant challenge in the telecommunications industry. When customers discontinue their services, companies may experience revenue loss and increased customer acquisition costs.

Telecommunications companies need to identify customers who are likely to leave and understand the factors associated with their decisions.

This project addresses the problem of customer churn by developing a machine learning model that predicts customer churn based on customer demographics, account information, and subscribed services.

The goal is to help businesses identify customers who may be at risk of leaving, prioritize retention efforts, and support data-driven customer retention strategies.
## Project Objectives

- Perform exploratory data analysis (EDA).
- Clean and preprocess customer data.
- Identify patterns associated with customer churn.
- Train and compare multiple classification models.
- Evaluate the selected model using appropriate classification metrics.
- Tune the classification threshold to improve churn detection.
- Develop a customer churn prediction function.
- Create a risk classification and retention recommendation system.

## Workflow

1. Data loading and understanding
2. Exploratory data analysis
3. Data cleaning and preprocessing
4. Feature preparation and encoding
5. Train-test split
6. Model training and comparison
7. Model evaluation
8. Classification threshold tuning
9. Customer churn prediction
10. Risk categorization and retention recommendations

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Machine Learning Models

Several supervised classification algorithms were trained and evaluated during the project, including:

- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- Gaussian Naive Bayes

Logistic Regression was selected for the final evaluation and prediction workflow.

## Model Evaluation

The final Logistic Regression model was evaluated on the test dataset.

The classification threshold was adjusted from the default 0.50 to **0.35** to improve the identification of customers who may churn.

### Final Results

| Metric | Score |
|---|---:|
| Accuracy | 76.4% |
| Churn Precision | 54.3% |
| Churn Recall | 70.6% |
| Churn F1-Score | 61.4% |
| ROC-AUC | 0.8421 |

### Confusion Matrix

| Actual / Predicted | No Churn | Churn |
|---|---:|---:|
| No Churn | 813 | 222 |
| Churn | 110 | 264 |

### Interpretation

The model correctly identified 264 customers who actually churned and missed 110 churners.

The churn recall of 70.6% indicates that the model identified approximately seven out of every ten customers who actually churned.

The ROC-AUC score of 0.8421 indicates that the model has good ability to distinguish between churners and non-churners across different classification thresholds.

The lower classification threshold increases churn detection but also produces more false-positive predictions.

## Customer Risk Classification

The prediction function estimates churn probability and assigns a risk category.

Risk categories are defined as:

- **Low Risk:** Churn probability below 35%
- **Medium Risk:** Churn probability from 35% to below 70%
- **High Risk:** Churn probability of 70% or higher

The classification threshold of 0.35 is used to determine the predicted churn label, while the risk categories provide an additional level of interpretation for customer retention.

## Customer Retention Recommendation System

The project includes a recommendation function that provides retention suggestions based on customer characteristics and predicted churn risk.

Potential retention actions include:

- Offering suitable contract options.
- Reviewing customer service issues.
- Suggesting relevant service bundles.
- Explaining convenient payment alternatives.
- Encouraging customers to use available support services.

These recommendations are intended to support business decisions and should be reviewed alongside customer needs and company policies.


## Model Artifact

The trained model artifacts were saved using Joblib.

The saved artifact can be loaded for future predictions without retraining the model, provided that the required preprocessing components are included.

The notebook also contains the prediction function, risk classification logic, and retention recommendation function.

## Limitations

- The model's predictions are based on historical customer data.
- Predictions indicate potential churn, not certainty.
- The model produces false positives and false negatives.
- Customer behavior and market conditions may change over time.
- Retention recommendations should be validated against business outcomes.
- The classification threshold represents a trade-off between churn detection and false-positive predictions.

## Future Improvements

- Evaluate the model on new customer data.
- Monitor model performance over time.
- Test retention strategies using business experiments.
- Improve recommendation logic using customer feedback and retention outcomes.

## Conclusion

This project demonstrates an end-to-end machine learning workflow for customer churn prediction, from data understanding and preprocessing to model evaluation and customer-level predictions.

The final model provides churn probabilities, risk categories, and retention recommendations that can help a telecommunications company identify customers who may need additional attention.

The project also demonstrates how classification threshold tuning can be used to align model predictions with a business objective.
