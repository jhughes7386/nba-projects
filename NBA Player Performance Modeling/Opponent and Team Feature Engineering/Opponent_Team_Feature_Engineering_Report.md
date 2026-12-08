# Opponent and Team Feature Engineering

## Overview

This stage focused on expanding the existing feature set and improving model performance. One of the main challenges in the earlier experiments was overfitting, which can reduce prediction reliability on unseen data.

Several experiments were conducted, including additional statistical features, changing the prediction target to PRA (Points, Rebounds, and Assists), and incorporating team and opponent context. These experiments helped identify which approaches provided meaningful improvements.

## Additional Statistical Features

The first experiment involved adding more historical and statistical features to capture different aspects of player performance. These included:

- **Recent Performance Trends:** Additional measures of recent performance.
- **Performance Consistency:** Features capturing variation in a player's performance.
- **Shooting Efficiency:** Measures of shooting effectiveness.
- **Additional Scoring Metrics:** More detailed scoring-related statistics.
- **Playmaking Metrics:** Additional measures of playmaking performance.
- **Rest and Workload:** Features representing rest and recent activity.

These additions did not produce significant improvements over the previous models. This demonstrated that increasing the number of features does not necessarily improve predictive performance.

## PRA Target Variable

The next experiment changed the prediction target from three separate variables (PTS, REB, and AST) to one combined target, PRA. This simplified model comparisons by allowing performance to be evaluated using a single prediction target.

**Initial PRA Test Results**

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Random Forest | 6.118 | 7.804 | 0.559 |
| XGBoost | 6.383 | 8.090 | 0.526 |
| LightGBM | **6.092** | **7.801** | **0.559** |

LightGBM produced the strongest overall results, although Random Forest performed similarly. XGBoost continued to show significant overfitting and was eliminated from future experiments.

## Opponent and Team Feature Engineering

The final experiment focused on incorporating additional context about the teams and opponents involved in each game. Four groups of features were added:

- **Opponent Defensive Performance:** Historical opponent statistics representing defensive performance.
- **Team Offensive Performance:** Historical team statistics representing offensive performance.
- **Player vs. Opponent History:** Previous player performance against the same opponent.
- **Season Context:** Additional information about the team's and opponent's performance during the season.

These features were calculated using historical information to avoid including statistics from the current game.

**LightGBM: Before vs. After Team/Opponent Features**

| Metric | Without Features | With Features |
|---|---:|---:|
| Test MAE | 6.092 | **6.024** |
| Test RMSE | 7.801 | **7.726** |
| Test R² | 0.559 | **0.567** |

The additional features improved LightGBM across all three evaluation metrics. Random Forest responded differently, showing more overfitting after the features were introduced.

Based on these experiments, LightGBM became the strongest-performing model and the primary benchmark for subsequent modeling.

## Challenges and Lessons Learned

One challenge was evaluating improvements across three separate prediction targets. A feature could improve one target while having little or a negative effect on another. Changing the target to PRA made experimentation and model comparisons more straightforward while retaining a commonly used combined player statistic.

Another challenge involved constructing the team and opponent features. Twenty team-game records did not have matching opponent records in the dataset. These observations were retained rather than removing the corresponding player-game records. Missing feature values were handled through median imputation calculated using the training data.

These experiments also reinforced that adding more features does not guarantee better performance. Feature additions need to be evaluated based on their effect on validation and test results, rather than the assumption that more information will improve a model.

## Next Steps

The next stage will focus on neural networks, specifically Long Short-Term Memory (LSTM) models. Since the dataset contains sequential player game histories, LSTMs provide an opportunity to investigate whether temporal patterns can improve PRA predictions.

The goal is to compare the LSTM results against the existing tree-based models and determine whether sequence-based modeling provides a meaningful improvement.