# Final Models

## Overview

This section contains the final trained models developed for NBA player performance prediction. The modeling process focused on predicting points (PTS), rebounds (REB), assists (AST), and combined PRA (Points, Rebounds, and Assists).

Three LSTM models were finalized for individual PTS, REB, and AST predictions, while a LightGBM model was finalized for PRA prediction. All four models use quantile predictions to estimate both expected player performance and the uncertainty surrounding each prediction.

The LSTM models generate five quantiles (P10, P25, P50, P75, and P90). The PRA LightGBM model uses the same five quantiles. These outputs provide a foundation for estimating player performance distributions and calculating probabilities for future over/under betting simulations.

## Final LSTM Models

The three individual LSTM models use sequential player game histories to predict future performance. Each model uses five quantiles to generate prediction intervals.

| Evaluation Metric | PTS LSTM | REB LSTM | AST LSTM |
|---|---:|---:|---:|
| Test Predictions | 17,560 | 17,560 | 17,251 |
| Unique Players | 507 | 507 | 507 |
| MAE | 4.6336 | 1.9034 | 1.3832 |
| RMSE | 6.0802 | 2.5561 | 1.8928 |
| 80% Interval Coverage (P10–P90) | 79.11% | 79.87% | 80.13% |
| 80% Average Interval Width | 14.87 | 6.14 | 4.40 |
| 50% Interval Coverage (P25–P75) | 49.29% | 49.68% | 46.48% |
| 50% Average Interval Width | 7.89 | 3.20 | 2.44 |

All three models achieved coverage close to the intended 80% level for their wider prediction intervals. The narrower 50% intervals were also reasonably close to their intended coverage, although the AST model had the lowest coverage at 46.48%.

L2 regularization was incorporated into the LSTM configurations to help control overfitting and improve generalization. Combined with quantile prediction, this allowed the models to estimate a range of potential player outcomes rather than relying on a single prediction.

## Final PRA LightGBM Model

The PRA LightGBM model predicts combined points, rebounds, and assists using five quantiles. It serves as the final tree-based model for the combined prediction target.

| Evaluation Metric | PRA LightGBM |
|---|---:|
| Test Predictions | 18,009 |
| Median Prediction MAE | 5.9585 |
| Median Prediction RMSE | 7.7326 |
| 80% Interval Coverage (Q10–Q90) | 78.61% |
| 80% Average Interval Width | 18.79 PRA |
| 50% Interval Coverage (Q25–Q75) | 49.20% |
| 50% Average Interval Width | 9.94 PRA |

The PRA model achieved coverage close to the intended levels for both prediction intervals. Its selected configuration also uses L2 regularization (`reg_lambda=5.0`) to help control overfitting.

## Regression Toward the Mean

An important part of final model evaluation involved measuring regression toward the mean. This was evaluated by comparing average predicted and actual outcomes within the lowest and highest performance ranges.

**Prediction Bias = Predicted Average − Actual Average**

Positive values indicate overprediction, while negative values indicate underprediction.

| Model | Lowest Range Bias | Highest Range Bias |
|---|---:|---:|
| PTS LSTM | +2.52 | -12.45 |
| REB LSTM | +0.94 | -7.78 |
| AST LSTM | +0.24 | -9.18 |
| PRA LightGBM | +3.42 | -12.03 |

The results showed that the models generally overpredicted lower-performing games and underpredicted the highest-performing games. This pattern remained present even after incorporating L2 regularization.

Regression toward the mean remains an important limitation, particularly when attempting to capture unusually high player performances. Although the models produce useful prediction intervals, regularization and quantile prediction do not eliminate this bias.

## Repository Contents

This folder contains the final model artifacts and supporting results for each prediction target.

- **LSTM_PTS:** Final trained points prediction model, hyperparameter search results, and test predictions.
- **LSTM_REB:** Final trained rebounds prediction model, hyperparameter search results, and test predictions.
- **LSTM_AST:** Final trained assists prediction model, hyperparameter search results, and test predictions.
- **LightGBM_PRA:** Final PRA LightGBM model files, hyperparameter search results, and test predictions.

The LSTM models are saved as individual `.keras` files. The LightGBM model artifacts are stored in the `pra_lightgbm_models` subfolder as `.joblib` files.

The saved test predictions preserve the actual outcomes and predicted quantiles for each test observation. These files will be used in subsequent Monte Carlo simulations.

## Next Steps

The next stage will use the saved final models and test predictions to develop Monte Carlo simulations. The predicted quantiles will provide information about the distribution of potential player performances, allowing repeated simulated outcomes to estimate the probability of reaching or exceeding specific betting thresholds.

This extends the modeling work from predicting player performance to evaluating over/under probabilities and comparing estimated outcomes against betting lines.