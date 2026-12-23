# customer-churn-prediction
# Task 4: Model Limitations and Retention Recommendations

## Project Overview
This task focuses on identifying the limitations of the Customer Churn Prediction models and suggesting business strategies to improve customer retention.

The analysis is based on the previous task, where Logistic Regression was compared with the Majority Baseline model.

## Objectives
- Identify the limitations of the trained models.
- Analyse model performance using evaluation metrics.
- Understand prediction errors using confusion matrices.
- Suggest customer retention strategies.
- Identify possible improvements in churn prediction.

## Tools and Technologies Used
- Python
- Pandas
- Scikit-learn
- Jupyter Notebook
- Machine Learning

## Steps Performed

1. Reviewed the previous model evaluation results.
2. Compared Majority Baseline and Logistic Regression performance.
3. Analysed accuracy, precision, recall and F1-score.
4. Examined confusion matrices to identify prediction errors.
5. Documented model limitations.
6. Prepared customer retention recommendations.

## Model Performance Results

| Metric | Majority Baseline | Logistic Regression |
|---|---:|---:|
| Accuracy | 81.25% | 78.12% |
| Precision | 0.00 | 0.00 |
| Recall | 0.00 | 0.00 |
| F1-score | 0.00 | 0.00 |

The Majority Baseline achieved higher accuracy than Logistic Regression. However, both models failed to identify actual churn customers.

## Model Limitations

- Class imbalance in the dataset.
- Poor identification of churn customers.
- Incorrect customer predictions.
- Limited test dataset size.
- Limited customer-related features.
- Need for further model improvement.

## Customer Retention Recommendations

- Improve customer support services.
- Monitor customer behaviour regularly.
- Provide personalized offers and loyalty benefits.
- Resolve customer complaints quickly.
- Improve customer satisfaction.
- Regularly evaluate and improve prediction models.

## Assumptions
- Class 0 represents customers who did not churn.
- Class 1 represents customers who churned.
- Previous model evaluation results are used for analysis.
- Recommendations are based on available customer information.

## Limitations
- Only 32 test records were evaluated.
- Both models failed to identify actual churn customers.
- The dataset may not represent all customer behaviours.
- Retention recommendations require further business testing.

## Conclusion

This task helped identify the limitations of the Customer Churn Prediction models and develop business recommendations for improving customer retention.

The evaluation showed that both models need improvement in identifying customers who are likely to churn. Better customer data, feature selection and model evaluation can help improve future predictions.

This project provided practical experience in model evaluation, identifying prediction errors and converting machine learning findings into business recommendations.
