# Household Electricity Forecasting: Missing-Data Sensitivity

## Overview
This project investigates how missing electricity readings and their treatment affect 24-hour household electricity demand forecasting.

## Dataset
[UCI Individual Household Electric Power Consumption](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption)

Minute-level readings are converted to hourly averages. The prediction target is `Global_active_power` (kW).

## Analysis
- Missing-value episodes and alternative missing-data treatments
- Seasonal decomposition, ADF, KPSS, ACF and PACF
- Five forecasting benchmarks, ARIMA, SARIMA and SARIMAX
- Historical electrical and calendar features
- HistGradientBoosting regression with feature and missing-data experiments
- Chronos-Bolt-Tiny foundation model
- Forecast accuracy, prediction intervals and peak-demand analysis

## Evaluation
The last 14 days are used for testing with rolling 24-hour forecasts. Ten models are compared using MAE, RMSE, bias and additional diagnostics.

## How to Run
1. Open `demand_forecasting.ipynb` in Google Colab.
2. Run all cells sequentially.
3. Allow the required dataset and model downloads.
4. Review the generated plots and results.

## Research Objective
To understand how missing-data handling affects forecasting performance and whether more complex models improve prediction reliability.
