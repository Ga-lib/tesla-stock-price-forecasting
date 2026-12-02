# Stock Price Forecaster for Daily Stock Price Forecasting - Tesla
A comparative study of time-series forecasting techniques applied to Tesla (TSLA) stock data. This project implements and evaluates the performance of traditional ARIMA models against deep learning LSTM (Long Short-Term Memory) networks to predict future price trends.

## 📊 Results (from the notebook)

Rolling-window, one-step-ahead forecasts of the daily closing price:

| Model | RMSE (USD) | MAPE |
|---|---|---|
| **ARIMA** | **7.14** | **2.16%** |
| LSTM | 10.28 | 3.65% |

**Finding:** on this data the classical ARIMA model beat the LSTM. For one-step-ahead forecasts of a near-random-walk price series, a well-tuned statistical baseline is hard to beat, and the LSTM adds complexity without improving accuracy.


## ▶️ Run it yourself

```bash
git clone https://github.com/Ga-lib/tesla-stock-price-forecasting.git
cd tesla-stock-price-forecasting
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scriptsctivate
pip install -r requirements.txt
jupyter notebook tesla-stock-price-forecasting.ipynb
```

The notebook was written in Google Colab: cells that mount Google Drive (`from google.colab import drive`) can be skipped locally, and the dataset path in the loading cell should point to your local copy.
