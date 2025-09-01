# Fuel Price Optimization Report

## Problem Statement
The task is to optimize daily retail fuel prices to maximize profit in a competitive market. 

`Profit = (price - cost) * volume` 

Historical data (subset of ~2 years) includes daily prices, costs, competitor prices, and volumes. Today's input (today_example.json) provides current cost and competitor prices for price recommendation.

## Assumptions
- Demand (volume) depends on own price, cost, competitor prices, time factors, and (Indian) holidays; no other external data.
- Prices are set once daily; no intra-day changes.
- Guardrails prevent extreme price changes (`+/-`5% daily, within competitor range).

## Chosen Methodology and Reasoning
### Hybrid approach: 
1. XGBoost regressor predicts volume (fast, handles non-linearities and interactions like holiday effects). 
2. SciPy optimizes price via negative profit maximization. Features include time-based (lags, seasonality, week_of_year, year), price differentials, and (Indian) holidays via `holidays` library. 
3. XGBoost was chosen for efficiency, scalability, and superior performance on tabular data compared to Linear Regression or Random Forest. 

## Validation Results
1. EDA revealed weak price-demand correlation (-0.01), weekly patterns (mid-week peaks), and potential holiday-driven demand spikes. 
2. XGBoost achieved MAE ~574.53, RMSE ~773.51. (can change slightly due to random sampling)
3. Backtest showed 13.0% profit uplift (can change slightly due to random sampling), improved by additional features.

## Example Output
For today_example.json (2024-12-31), recommended price: 95.99.

## Recommendations for Improvements
1. Expand holiday features to include regional Indian festivals (e.g., state-specific events) or fuel-demand events (e.g., travel seasons).
2. Tune XGBoost hyperparameters (e.g., grid search for max_depth, learning_rate) for further improvement.
3. Best practices: Modular functions with type hints (implemented) enhance scalability; uv for fast dependency management in venv ensures reproducibility.
4. Weather can also have impact on traveling and hence fuel prices. Incorporation of weather based features i.e. day type viz. `rainy`, `sunny`, `cloudy`, `windy` etc. can help boost the performance further. 