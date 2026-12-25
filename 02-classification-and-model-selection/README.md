# Classification and Model Selection

Binary SVM classification on the UCI Sonar dataset and multiclass classification on the UCI Dry Bean dataset. Compares custom softmax regression, decision trees and XGBoost; uses stratified cross-validation and held-out evaluation.

[Open notebook](experiment.ipynb)

## Data

UCI Sonar (ID 151) and Dry Bean (ID 602), downloaded using ucimlrepo.

## Evaluation notes

The portfolio revision fits the scaler inside cross-validation for softmax regression, and uses the original unscaled features for tree models. Historical metrics are omitted until this version is rerun.
