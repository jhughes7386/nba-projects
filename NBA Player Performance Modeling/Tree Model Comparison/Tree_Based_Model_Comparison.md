# Tree-Based Model Comparison

## 1. Overview

This phase of the project focused on comparing tree-based machine learning models and addressing overfitting observed in the initial Random Forest baseline. The main objective was to evaluate Random Forest, XGBoost, and LightGBM for predicting player points (PTS), rebounds (REB), and assists (AST).

## 2. Model Comparison

I compared the three models using MAE, RMSE, and R² to evaluate their predictive performance on the test set.

### Test Set Performance

| Target | Model | MAE | RMSE | R² |
|---|---|---:|---:|---:|
| PTS | Random Forest | 4.601 | 5.978 | 0.508 |
| PTS | XGBoost | 4.763 | 6.169 | 0.476 |
| PTS | LightGBM | 4.587 | 5.965 | 0.510 |
| REB | Random Forest | 1.914 | 2.513 | 0.425 |
| REB | XGBoost | 1.973 | 2.592 | 0.388 |
| REB | LightGBM | 1.904 | 2.509 | 0.426 |
| AST | Random Forest | 1.364 | 1.837 | 0.490 |
| AST | XGBoost | 1.403 | 1.895 | 0.457 |
| AST | LightGBM | 1.357 | 1.835 | 0.491 |

LightGBM performed slightly better than Random Forest across all three targets, although the differences were small. XGBoost performed worse with its initial parameters.

### Training vs. Validation Performance

To investigate overfitting, I compared training and validation MAE across the three models.

| Target | Model | Training MAE | Validation MAE | Gap |
|---|---|---:|---:|---:|
| PTS | Random Forest | 3.596 | 4.709 | 1.113 |
| PTS | XGBoost | 1.189 | 4.843 | 3.654 |
| PTS | LightGBM | 4.450 | 4.687 | 0.237 |
| REB | Random Forest | 1.518 | 1.964 | 0.446 |
| REB | XGBoost | 0.540 | 2.036 | 1.496 |
| REB | LightGBM | 1.834 | 1.953 | 0.119 |
| AST | Random Forest | 1.050 | 1.378 | 0.328 |
| AST | XGBoost | 0.349 | 1.435 | 1.086 |
| AST | LightGBM | 1.279 | 1.370 | 0.091 |

A larger training-validation gap indicates a greater difference between training and validation performance.

LightGBM had the smallest gap across all three targets, suggesting better generalization with the current model configurations. XGBoost had the largest gaps, indicating more substantial overfitting.

### Random Forest Optimization

I also experimented with hyperparameter tuning and feature selection to improve the Random Forest points model.

| Experiment | Validation MAE |
|---|---:|
| Original Random Forest | 4.7086 |
| Tuned Random Forest | 4.6876 |
| Top 10 Features | 4.6935 |

Hyperparameter tuning slightly improved validation MAE, while using only the top 10 features performed slightly worse than the tuned model. Overall, these experiments did not produce a substantial improvement.

The tuned Random Forest achieved the following test results for points:

- **MAE:** 4.593
- **RMSE:** 5.966
- **R²:** 0.510

Its predictions were off by approximately 4.6 points on average. Although the model captured some variation in scoring, it struggled to predict unusually high-scoring performances.

## 3. Challenges and Lessons Learned

The biggest challenge during this phase was addressing the overfitting observed in Random Forest and XGBoost. I experimented with Random Forest hyperparameter tuning and reducing the number of input features, but neither approach produced a substantial improvement.

One interesting finding was that LightGBM had the smallest training-validation gap across all three targets. Combined with its slightly better test-set results, this suggests that the current LightGBM configuration was generalizing better than the other models.

These experiments reinforced that model performance on unseen data depends on the dataset, engineered features, and hyperparameters. Improving training performance does not necessarily lead to better validation or test performance.

## 4. Next Steps

The next phase will focus on additional feature engineering using the existing dataset. Potential features include:

- Differences between recent and season-long averages.
- Rolling standard deviations to capture performance variability.
- Historical shooting percentages.

I will use chronological validation to determine whether these features improve performance without increasing overfitting.

Random Forest and LightGBM will remain the primary tree-based models for comparison, with LightGBM serving as the current benchmark. If additional feature engineering does not meaningfully improve results, I plan to investigate other modeling approaches, including LSTM networks, to determine whether a more complex model can improve on the current tree-based results.