# EDA and Feature Engineering

## 1. Overview

The initial phase of this project focused on exploratory data analysis (EDA), feature engineering, and establishing baseline machine learning models. The primary objectives were to better understand the dataset, develop useful historical features, and establish a performance benchmark for comparison against more advanced modeling approaches.

## 2. Work Completed

### Exploratory Data Analysis

I began with exploratory data analysis and basic data quality checks. The dataset was generally clean, with the main issue being five inconsistent player IDs that needed to be corrected across seasons. The dataset also included games from the ongoing 2026–27 season, which I excluded from model development.

Several patterns stood out during EDA. Minutes played had a strong relationship with player statistics, reinforcing its importance as a potential feature. Home versus away games appeared to have less of an impact, although I retained game location as a feature to evaluate its usefulness.

### Feature Engineering

I developed features across four main areas:

- **Previous-game statistics:** A player's statistics from their previous appearance.
- **Rolling averages:** Five-game and ten-game averages to capture recent performance.
- **Season-to-date averages:** Historical averages calculated using only games before the game being predicted.
- **Game context:** Home versus away and days since the player's previous recorded game.

These features were designed to capture both recent performance and longer-term trends while avoiding the use of information that would not have been available before a game.

### Baseline Modeling

Using the engineered features, I built three separate Random Forest models to predict points, rebounds, and assists. Each model used 70 engineered features.

I evaluated performance using MAE, RMSE, and R², along with actual-versus-predicted plots, residual plots, and feature importance.

The baseline results were:

| Target | Test MAE | Test RMSE | Test R² |
|---|---:|---:|---:|
| Points | 4.694 | 6.065 | 0.509 |
| Rebounds | 1.949 | 2.532 | 0.419 |
| Assists | 1.391 | 1.856 | 0.482 |

The points model performed best based on test R², while rebounds had the lowest score.

The models learned useful patterns in player performance, but there was still room for improvement. Feature importance showed that season-to-date and rolling averages were among the most influential features across all three models. Plus-minus statistics also appeared among the more important features. These findings provided a starting point for evaluating whether simplifying the input features could improve performance.

## 3. Challenges and Lessons Learned

One challenge was that the dataset does not indicate why a player missed a game. I could calculate the number of days between recorded appearances, but could not determine whether the gap was caused by injury, rest, or another reason. I included rest days as a feature for further evaluation.

Another challenge involved missing values when creating historical features. Using `shift(1)` ensured that models only used statistics from previous games, preventing data leakage. However, this created missing values for a player's first recorded appearance. Rolling averages created additional missing values when players did not have enough previous games. I removed rows without the required historical information rather than filling in data that was not available.

I also used a chronological train, validation, and test split rather than a random split. This allowed model performance to be evaluated on games occurring after the training period, better reflecting the intended prediction setting.

## 4. Next Steps

The next phase focuses on comparing additional machine learning approaches, particularly XGBoost and LightGBM, against the Random Forest baseline. I also plan to explore hyperparameter tuning and evaluate whether reducing the number of input features can improve predictive performance.