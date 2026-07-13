# Time Series Analysis and Sales Forecasting

## Project Overview

This project demonstrates an end-to-end **Time Series Analysis and Forecasting** workflow using a retail sales dataset. The objective is to analyze historical product quantities over time, identify trends and seasonal patterns, and develop forecasting models to predict future demand. The analysis follows industry-standard practices, making it suitable for portfolio and resume presentation.

## Project Workflow

The project begins with data cleaning and preprocessing, including datetime conversion, duplicate checks, missing date handling, and time-based aggregation. Exploratory Time Series Analysis (ETSA) is performed using daily, weekly, monthly, quarterly, and yearly trends, along with moving averages and seasonal decomposition.

Statistical techniques such as the **Augmented Dickey-Fuller (ADF) Test**, rolling statistics, differencing, Autocorrelation Function (ACF), and Partial Autocorrelation Function (PACF) are used to evaluate stationarity and prepare the data for forecasting.

Several forecasting models are implemented and compared, including **Naïve Forecast**, **Moving Average**, **ARIMA**, **Auto ARIMA**, **SARIMA**, **SARIMAX**, and **Holt-Winters Exponential Smoothing**. Model performance is evaluated using **MAE**, **RMSE**, and **MAPE**, while residual diagnostics, the **Ljung–Box Test**, and confidence intervals are used to validate model quality.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Statsmodels
* Scikit-learn
* pmdarima

## Key Outcomes

This project demonstrates practical skills in time series preprocessing, statistical analysis, forecasting, model evaluation, and business interpretation. The developed forecasting pipeline can support inventory planning, demand forecasting, budgeting, and data-driven decision-making, making it a comprehensive example of real-world time series analysis.
