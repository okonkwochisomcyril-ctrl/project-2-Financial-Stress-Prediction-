# Climate-Sensitive Mortality Classification

## Project objective
Build a supervised machine-learning classifier to predict whether a historical mortality record is climate-sensitive (`1`) or non-climate-sensitive (`0`) using demographic, geographic and climate-related variables.

## Dataset files
- `train.csv` — 3,146 labelled records.
- `test.csv` — 1,030 unlabelled records.
- `data_dictionary.csv` — definitions of the original dataset columns.
- `climate_features_data_dictionary.csv` — definitions of additional climate and terrain features.

## Important data limitation
The extended climate dictionary lists rainfall windows, temperature windows, NDVI, elevation and slope. These feature columns are not included in the supplied `train.csv` or `test.csv`. The notebook uses only columns actually present in the supplied modelling datasets and does not fabricate the missing fields. Supply the corresponding feature table and merge it by `ID` to evaluate those additional variables.

## Workflow
1. Business problem definition and target understanding.
2. Data quality checks and descriptive analysis.
3. Date-based feature engineering.
4. Exploratory data analysis and visualisations.
5. Numeric scaling and categorical encoding in leakage-safe pipelines.
6. Comparison of five classifiers: Logistic Regression, Decision Tree, Random Forest, Extra Trees and Gradient Boosting.
7. Stratified cross-validation and hyperparameter tuning.
8. Hold-out evaluation using accuracy, precision, recall, F1 and ROC-AUC.
9. Model interpretation and test-set prediction.

## How to run
1. Install Python 3 and Jupyter Notebook/JupyterLab.
2. Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

3. Open `climate_mortality_classification.ipynb` in Jupyter.
4. Run all cells from top to bottom.
5. The notebook writes `climate_mortality_predictions.csv` into the project directory.

## Responsible interpretation
The target label is modelled as supplied. Predictions are classification aids, not proof that climate caused a death. Review error costs, subgroup performance, temporal/geographic generalisation and probability calibration before operational use.
