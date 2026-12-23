# Customer Churn Prediction (Cell2Cell)

Predicting which mobile customers are likely to leave, and choosing whom to target with a retention offer.

## Data
[Cell2Cell telecom churn data on Kaggle](https://www.kaggle.com/datasets/jpacse/datasets-for-churn-telecom): 51,047 labelled customers, about 29% churners. The data is not included in this repository.

## Approach
- Data audit and exploratory analysis
- Cleaning and feature engineering
- 60/20/20 stratified train, validation and test split
- Baseline, Logistic Regression, Decision Tree, Random Forest, XGBoost and LightGBM
- Random search to tune LightGBM
- SHAP explanations and profit-based targeting

## Results (validation set)
| Model | ROC-AUC | PR-AUC | Lift@10% |
|---|---|---|---|
| LightGBM (tuned) | 0.666 | 0.443 | 1.84 |
| LightGBM | 0.666 | 0.444 | 1.83 |
| XGBoost | 0.665 | 0.445 | 1.82 |
| Random Forest | 0.655 | 0.428 | 1.74 |
| Decision Tree | 0.621 | 0.377 | 1.50 |
| Logistic Regression | 0.617 | 0.385 | 1.53 |
| Baseline | 0.500 | 0.288 | 1.00 |

**Test set (tuned LightGBM):** ROC-AUC 0.687, PR-AUC 0.466, recall 0.79, precision 0.37.

## Limitations
- Predictive power is modest.
- The churn share in the data is probably higher than a real monthly rate.
- Profit estimates rest on assumed offer cost, success rate and customer value.
- The timing of the retention-team columns is unknown.

## How to run
**Google Colab:** open the notebook, choose Runtime → Run all, and upload the data when asked.

**Locally:** place `cell2celltrain.csv` next to the notebook, then run `pip install -r requirements.txt` and `jupyter notebook`.
