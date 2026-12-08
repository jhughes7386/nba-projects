# NBA Player Performance Modeling

## Overview

This project focuses on applying data science and machine learning techniques to historical NBA player data. The goal is to explore different approaches to analyzing and predicting player performance through statistical modeling.

The project focuses on predicting points (PTS), rebounds (REB), assists (AST), and combined points, rebounds, and assists (PRA). Models explore both point predictions and prediction intervals, with additional work using Monte Carlo simulation to estimate probabilities of player prop outcomes.

Modeling approaches include recurrent neural networks (LSTM) and gradient boosting (LightGBM), with an emphasis on model evaluation, prediction accuracy, and uncertainty estimation.

## Organization

The project is organized into folders based on the concepts and stages of development. Each folder contains its related notebooks, reports, documentation, and other supporting materials.

The recommended reading order follows the progression of the project, from initial data exploration through predictive modeling and simulation.

1. **EDA and Feature Engineering** – Initial data exploration, cleaning, feature development, and baseline modeling.
2. **Tree-Based Model Comparison** – Evaluation and comparison of Random Forest, XGBoost, and LightGBM models.
3. **Opponent and Team Feature Engineering** – Development of additional statistical features using team performance, opponent defense, and player matchup history.
4. **LSTM and Quantile Prediction** – Development of LSTM models and quantile-based prediction intervals.
5. **Final Models** – Final trained models, configurations, prediction results, and model evaluation.
6. **Monte Carlo Simulation** – Use of predicted quantiles to simulate player performance distributions, estimate prop probabilities, and generate betting lines.