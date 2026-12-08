# LSTM and Quantile Prediction

## Overview

This stage focused on implementing Long Short-Term Memory (LSTM) neural networks to predict NBA player performance. The initial experiment compared an LSTM model against the existing LightGBM model for PRA (Points, Rebounds, and Assists) prediction.

After establishing an initial comparison, I expanded the experiments to three separate LSTM models predicting points, rebounds, and assists individually. These experiments provided insight into how sequence-based neural networks perform across different player statistics and whether they could improve upon the existing tree-based models.

## PRA Model Comparison

The first experiment compared LSTM and LightGBM models using quantile loss to generate prediction intervals rather than relying exclusively on a single prediction.

The LSTM used the previous 10 games to predict the next game's PRA and generated predictions at the 10th, 50th, and 90th percentiles.

**PRA Model Results**

| Metric | LightGBM | LSTM |
|---|---:|---:|
| Training Quantile Loss | 1.7974 | 1.9810 |
| Validation Quantile Loss | 1.9409 | 1.9951 |
| Testing MAE | **5.9797** | 6.1286 |
| Testing RMSE | **7.7743** | 7.9040 |
| Testing R² | **0.5620** | 0.5470 |
| Prediction Interval Coverage | 78.35% | **80.14%** |
| Average Interval Width | **18.73** | 20.10 |
| Testing Quantile Loss | **1.8770** | 1.9229 |

LightGBM performed better in overall testing accuracy, while the LSTM produced prediction intervals closer to the intended 80% coverage. This comparison demonstrated that both approaches could estimate uncertainty around player performances, although LightGBM remained the stronger PRA model.

## Individual LSTM Models

The next experiment involved training three separate LSTM models to predict points, rebounds, and assists individually. This returned to the original modeling approach while allowing the LSTM architecture to learn from each statistic independently.

**Individual LSTM Model Results**

| Target | Testing MAE | Interval Coverage |
|---|---:|---:|
| Points (PTS) | 4.6315 | 79.46% |
| Rebounds (REB) | 1.9046 | 78.98% |
| Assists (AST) | 1.3548 | 80.13% |

All three models produced prediction intervals close to the intended 80% coverage. These results showed that the LSTM approach could be applied successfully across all three individual prediction targets, providing another direction for further model development.

Training and validation performance were also compared to evaluate overfitting:

| Target | Training MAE | Validation MAE | Gap |
|---|---:|---:|---:|
| PTS | 4.6253 | 4.7618 | 0.1365 |
| REB | — | — | 0.0728 |
| AST | — | — | 0.0505 |

The relatively small training-to-validation gaps suggested limited overfitting across the three models. Combined with the test results, these findings indicated that the individual LSTM models generalized reasonably well to unseen data.

## Challenges and Lessons Learned

Implementing LSTMs required learning how to structure sequential data. Unlike the earlier tree-based models, which treated game observations independently, the LSTM models used sequences of previous games for each player to predict future performance.

Another important challenge was implementing quantile loss instead of standard mean squared error. This approach allowed the models to generate prediction intervals and evaluate how reliably they captured actual player performances.

These prediction intervals also provide a foundation for future Monte Carlo simulations, where estimated player performance distributions can be used to calculate probabilities for over/under betting lines.

One important discovery was that the models continued to exhibit regression toward the mean, even when using quantile loss. Predictions tended to remain closer to average player performances, resulting in unusually high performances being underestimated and unusually low performances being overestimated.

This became an important area for further investigation, particularly because accurately estimating extreme performances is important when evaluating player prop predictions.

## Next Steps

The next stage will focus on tuning the existing models and improving prediction performance while continuing to monitor overfitting.

Initial experiments will focus on the LightGBM PRA model, followed by tuning the three individual LSTM models. Regularization settings, including L1 and L2 penalties, will be explored.

Another priority will be investigating regression toward the mean. Potential approaches include weighted loss functions that penalize errors on extreme performances more heavily, as well as shrinkage and Bayesian priors.

The overall goal is to improve prediction accuracy and interval quality while maintaining reliable performance on unseen data.