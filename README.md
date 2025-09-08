# Capstone - Price and Risk Forecasting of Equity Products

## Objective

Explore various models that can be use to forecast equity products' returns and volatility.

## Problem Statement

The goal of this project is to explore and compare different models for forecasting stock returns and volatility. Methods such as ARCH/GARCH, autoregression, Geometric Brownian Motion (GBM), Prophet, and Long Short-Term Memory (LSTM) were applied to see how well they capture trends, patterns, and risks in equity markets.

## Libraries

**Pandas, Numpy, Matplotlib, train_test_split, timedelta (from datetime)**
**From Sklearn - LinearRegression, Pipeline, StandardScaler, MinMaxScaler**
**yfinance:** Python wrapper for Yahoo Finance data
**seasonal_decompose (from statsmodels.tsa.seasonal)** To understand trend and seasonality
**plot_pacf, plot_acf (from statsmodels.graphics.tsaplots)** To plot autocorrelation and partial autocorrelation
**arch_model (from):** Volatility modeling
** mean_absolute_error, mean_squared_error (from sklearn.metrics):** Error metric
**Prophet:** Facebook's prophet model. Great for assessing seasonality
**tensorflow, layers, callbacks, models, EarlyStopping:** Neural Network

## Data Cleaning

Data did not require much cleaning. The "Close" (closing price) column was mostly analyzed and forecasted.

## Data Exploration and Visualization

Prices were resample on monthly and weekly basis to smooth out graph and analyze trend. The funtion `pct_change()` was used map returns over time. The function `diff()` was used to map volatility over time. `seasonal_decompose` was used to check for potential trends and/or seasonality.

## Modeling

***Volatility***

**ARCH / GARCH Models:** ARCH and GARCH models were used to capture time-varying volatility dynamics. (https://nixtlaverse.nixtla.io/statsforecast/index.html#garch-and-arch-models). Autocorrelation, partial autocorrelation, and model summary (features for which the p values was less than 1%) were used to decide on the appropriate number of lagged (price and volatility) features for each product.
- Hyperparameters: p, q orders; error distribution; rolling window length
- Outputs: Next-day (and multi-step) volatility forecasts 
- Evaluation: RMSE/MAE

***Price***

**Baseline Model:** Naïve / Drift-Naïve. Uses last observed price from history
- Metric: MAE/RMSE

**Auto Regression** Used to assess linear dependencies in returns.
- Lagged features added: Price lag, rolling window, calendar (day of week, month, year), and yearly lag
- Pros/Cons: Interpretable and fast; limited to linear effects
- My model was prone to overfitting (area of improvement)

**Geometric Brownian Motion** Used to simulate price evolution under stochastic processes
- Use: Scenario generation — not typically for pinpoint accuracy
- Estimates mean and standard deviation; simulates N paths and distribution of future prices 

**Prophet Model:** Used to model trend and seasonality effects
- Decomposes trend + seasonality with business-day frequency; can add earnings call dates as holidays/regressors
- Can add clear, repeatable seasonality (e.g., weekday effects) and known event shocks (earnings calls)
- Cons: Prophet is additive and trend-oriented; raw equity prices are often close to random walk
- Metric: MAE/RMSE

**LSTM** Used to capture nonlinear and sequential patterns
- Regularization: Early stopping
- Pros/Cons: Flexible and powerful, but easy to overfit; needs careful walk-forward validation

## Conclusion

By exploring (and benchmarking) these diverse approaches, the project aimed to identify strengths, limitations, and potential applications of each model in forecasting stock price behavior, thereby contributing insights into risk management and investment decision-making. 

## Next Steps

Run a rigorous model comparison. Benchmark naïve, ARIMA/ETS, Prophet (trading calendar), GBM, tree-based regressors, and simple LSTM baselines using walk-forward backtests across multiple horizons; report MAE, RMSE, MAPE, and directional accuracy.

Develop a more robust volatility forecasting model that can be tuned to forecast a wide range of instruments

Combine returns and risk for scoring. Compute annualized return, volatility, Sharpe ratio (net of transaction costs) from the forecasted return/vol surfaces.

Add diversification logic. Select assets with low pairwise correlation using a rolling correlation matrix plus clustering (e.g., hierarchical clustering); enforce max-correlation and position-size constraints.

Implement portfolio optimization. Provide mean–variance (Markowitz), target-volatility, risk-parity, and (optional) Black–Litterman; map user risk appetite to a point on the efficient frontier and backtest out-of-sample.

Ship a Flask web app. Upload tickers, set parameters, run backtests, and visualize forecasts, risk metrics, and the efficient frontier; include caching, input validation, and export of results (CSV/PNG).

### Credit and Sources

Research: 
- https://www.sciencedirect.com/science/article/pii/S2468227623000157
- https://libjournal.uncg.edu/ncjms/article/download/2404/1761
- https://www.geeksforgeeks.org/machine-learning/stock-price-prediction-using-machine-learning-in-python/
- https://medium.com/@albertoglvz25/predicting-stock-prices-with-an-lstm-model-in-python-26c7377b8ecb

**Technical Support:**
- Reddit
- Stack overflow
- Google Gemini
- ChatGPT

**Special Thanks:**
1. Hank Butler
2. Alanna Besaw
