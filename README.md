# Financial Stress Prediction

## Project Overview

Financial Stress Prediction is a machine learning project that predicts whether a customer is likely to experience liquidity stress within the next 30 days. It uses historical customer financial and transactional data to identify potential financial difficulties and support proactive, data-driven decision-making.

## Project Objective

To develop and evaluate a machine learning classification model capable of identifying customers at risk of liquidity stress within the next 30 days.

## Dataset Description

The project dataset consists of:

- Training dataset: 40,000 records.
- Test dataset: 30,000 records.
- Original training features: 183 predictors and one target variable.
- Target variable: `liquidity_stress_next_30d`.

Target classification:
- `0` – No financial stress.
- `1` – Financial stress.

The target distribution in the training dataset was approximately 85% class 0 and 15% class 1.

## Project Methodology

The project followed an end-to-end machine learning workflow:

1. **Data Exploration:** Examined the dataset structure, distributions, data quality, missing values and duplicates.
2. **Data Preprocessing:** Prepared the dataset for machine learning using appropriate preprocessing techniques.
3. **Feature Engineering:** Created 37 additional features from existing financial and transactional variables, increasing the predictor count to 219.
4. **Model Development:** Developed Logistic Regression, Decision Tree, Random Forest and Gradient Boosting models.
5. **Model Evaluation:** Compared model performance using accuracy, precision, recall, F1-score, ROC-AUC and Average Precision.
6. **Model Optimisation:** Applied RandomizedSearchCV to optimise Gradient Boosting and Random Forest and investigated different prediction thresholds.
7. **Model Interpretation:** Analysed feature importance to understand the variables contributing most to model predictions.
8. **Model Deployment:** Trained and saved the selected model using Joblib and generated predictions for the test dataset.
9. **Documentation:** Consolidated the project methodology, findings and recommendations.

## Model Development and Results

Four classification algorithms were evaluated:

- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting

Gradient Boosting achieved the strongest baseline ROC-AUC of 0.8863 and Average Precision of 0.6354.

After hyperparameter optimisation, Gradient Boosting achieved a cross-validation Average Precision of 0.6801.

The selected Gradient Boosting model achieved the following validation results at the default classification threshold of 0.50:

| Metric | Result |
|---|---:|
| Accuracy | 0.8900 |
| Precision | 0.7532 |
| Recall | 0.3967 |
| F1-score | 0.5197 |
| ROC-AUC | 0.8950 |
| Average Precision | 0.6579 |

## Threshold Optimisation

A prediction threshold of 0.30 was selected for the final Gradient Boosting model.

At this threshold, validation performance was:

| Metric | Result |
|---|---:|
| Precision | 0.6033 |
| Recall | 0.6108 |
| F1-score | 0.6070 |

This threshold provided a better balance between precision and recall than the default threshold of 0.50.

## Model Interpretation

Feature importance analysis identified the following as the three most influential predictors:

1. Recent inflow over three months – 0.2857.
2. Balance change over three months – 0.2635.
3. Inflow change over three months – 0.1002.

Together, these features accounted for approximately 64.94% of total model feature importance.

The findings highlight the importance of recent customer inflows, balance movements and changes in financial activity when predicting potential liquidity stress.

Feature importance indicates predictive contribution, not causation.

## Model Deployment

The final Gradient Boosting model was trained on all 40,000 training records and saved using Joblib.

The saved model was reloaded and tested on 30,000 unseen test records.

Using the 0.30 prediction threshold, the model generated:

- 25,177 predictions classified as no financial stress.
- 4,823 predictions classified as potential financial stress.

The predictions were exported into a CSV file containing customer record IDs and predicted classifications.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook
- Git and GitHub
- Joblib

## Project Structure

```text
financial-stress-prediction/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_financial_stress_data_exploration.ipynb
│   ├── 02_financial_stress_data_preprocessing.ipynb
│   ├── 03_financial_stress_feature_engineering.ipynb
│   ├── 04_financial_stress_model_development.ipynb
│   ├── 05_financial_stress_model_evaluation.ipynb
│   ├── 06_financial_stress_model_optimisation.ipynb
│   ├── 07_financial_stress_model_interpretation.ipynb
│   └── 08_financial_stress_model_deployment.ipynb
│
├── models/
├── reports/
├── src/
├── visualizations/
├── README.md
├── requirements.txt
└── .gitignore
```

## Limitations

- The model's predictions are not confirmed financial outcomes.
- The model was developed using historical data and may require periodic retraining.
- The selected threshold reflects a trade-off between false positives and false negatives.
- Feature importance does not establish causal relationships.

## Conclusion

The project demonstrates an end-to-end machine learning approach to predicting customer liquidity stress. The optimised Gradient Boosting model provides a useful foundation for identifying potentially financially vulnerable customers and supporting proactive, data-driven financial decision-making.

**Disclaimer:** This model is intended as a predictive decision-support tool and should not be used as the sole basis for financial decisions.
