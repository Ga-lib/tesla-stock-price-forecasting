# Stock Price Forecaster for Daily Stock Price Forecasting - Tesla
A comparative study of time-series forecasting techniques applied to Tesla (TSLA) stock data. This project implements and evaluates the performance of traditional ARIMA models against deep learning LSTM (Long Short-Term Memory) networks to predict future price trends.

## 📊 Results (from the notebook)

Rolling-window, one-step-ahead forecasts of the daily closing price:

| Model | RMSE (USD) | MAPE |
|---|---|---|
| **ARIMA** | **7.14** | **2.16%** |
| LSTM | 10.28 | 3.65% |

**Finding:** on this data the classical ARIMA model beat the LSTM. For one-step-ahead forecasts of a near-random-walk price series, a well-tuned statistical baseline is hard to beat, and the LSTM adds complexity without improving accuracy.
