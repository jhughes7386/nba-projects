# Monte Carlo Simulation

## Overview

This section uses the final player-specific prediction quantiles to generate simulated performance distributions, estimate player prop probabilities, and create betting lines similar to those offered by sportsbooks. The Monte Carlo simulation connects the predictive modeling results to a practical sports betting application.

## Monte Carlo Simulation Methodology

Each player-game observation uses 10,000 simulations, with linear interpolation between the five predicted quantiles to approximate the performance distribution. The distribution is also extrapolated beyond P10 and P90 using the slopes between adjacent quantiles, allowing the simulation to account for outcomes outside the predicted interval.

Simulated statistics are rounded to whole numbers and restricted to nonnegative values. Quantile crossing was relatively uncommon, affecting only 0.39% of observations. Predicted quantiles were sorted before interpolation to ensure valid ordering.

## Generated Player Prop Markets and Betting Line Selection

The simulation generates player prop markets for PTS, REB, AST, and PRA. The models produce predictions for multiple player-game observations, with individual examples demonstrating the predicted performance distributions and selected betting lines.

Two important design decisions influence the generated markets:

- **Push probabilities:** Push probabilities are intentionally zero because all betting lines use half-point increments. Since player statistics are recorded as whole numbers, this prevents the possibility of a tie.
- **Betting line selection:** Lines are selected to make the over and under probabilities as close to 50% as possible, providing a balanced starting point for each player prop market.

### Fair Odds and Sportsbook Margin

Fair odds represent the prices implied by the model's over and under probabilities before accounting for a sportsbook margin. The simulation converts the selected line's probabilities into fair American odds and then applies a 5% sportsbook margin to generate the final offered prices.

This margin increases the combined implied probability of the over and under outcomes to a target of 105% before rounding, providing the sportsbook with a built-in pricing margin.

## Quantile Calibration

The quantile calibration analysis shows that PTS, REB, and PRA performed well, with actual coverage remaining close to the expected quantile levels. AST was the main exception, with higher-than-expected coverage across several quantiles, particularly P25 and P50. This indicates that the AST predictions were less well calibrated than the other three targets.

However, the overall P10–P90 prediction interval coverage remained relatively close to the expected 80% across all four statistics.

## Overall Results

The quality of the generated markets depends heavily on the accuracy of the underlying predictions. Inaccurate quantiles can lead to inaccurate simulated distributions, probabilities, and betting prices, potentially resulting in unfavorable markets and financial losses. Improving the accuracy and calibration of the underlying predictions remains important for future development.

## Challenges and Lessons Learned

Building the Monte Carlo distributions presented two main challenges: quantile crossing and tail extrapolation.

Quantile crossing occurs when a predicted quantile is lower than the quantile before it. Sorting the predicted quantiles before interpolation addressed this issue and ensured valid ordering.

Tail extrapolation was also necessary because extreme performances can fall below P10 or above P90. Extrapolating beyond the predicted quantiles allows the simulation to account for these outcomes rather than restricting the distribution to the predicted interval.

Another important lesson was understanding how sportsbooks apply a margin to fair probabilities. Calculating fair probabilities provides a starting point, but sportsbooks incorporate a margin into their offered odds to create a pricing advantage.

## Future Work

The most important element of this project remains the predictive modeling, since the betting lines are only as accurate as the underlying predictions. Two potential improvements are exploring additional regularization approaches beyond Ridge, such as Bayesian priors, and developing custom loss functions that account for betting-related objectives.

There are also opportunities to expand the sports betting component. Currently, the project generates individual player prop markets, but a potential extension would be predicting same-game parlays. For example, this could involve estimating a player's points, rebounds, and assists together within the same game.

This would require modeling the three outcomes jointly and generating a joint probability distribution rather than simulating each statistic independently. An important consideration would be accounting for correlations between the outcomes, potentially using a Gaussian copula or other joint distributions.