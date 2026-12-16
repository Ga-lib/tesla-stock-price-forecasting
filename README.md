# Tesla Stock Price Forecasting: ARIMA vs LSTM

Compares a classical ARIMA model with an LSTM neural network for forecasting Tesla's (TSLA) daily closing price.

## Results

Rolling one-step-ahead forecasts over 2,410 trading days. Each forecast uses only the previous 365 days.

| Model | RMSE (USD) | MAPE |
|---|---|---|
| **ARIMA(1, 0, 0)** on differenced prices | **7.14** | **2.16%** |
| LSTM (50 units, 100 epochs) | 10.28 | 3.65% |

**The simpler model won.** Daily prices behave close to a random walk, so tomorrow's best guess is close to today's price. ARIMA captures that directly, while the LSTM adds complexity without adding accuracy.

## What the notebook does

1. Loads the daily TSLA price history and plots the closing price with a 30-day rolling mean and standard deviation.
2. Tests stationarity and differences the series.
3. **ARIMA:** refits on a 365-day rolling window and forecasts one day ahead each time.
4. **LSTM:** trains a Keras LSTM on scaled prices and forecasts with the same rolling window.
5. Compares both with RMSE and MAPE and plots the forecasts against real prices.

## Run it yourself

```bash
git clone https://github.com/Ga-lib/tesla-stock-price-forecasting.git
cd tesla-stock-price-forecasting
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook tesla-stock-price-forecasting.ipynb
```

The notebook was written in Google Colab. Skip the cells that mount Google Drive (`from google.colab import drive`) and point the loading cell at your own copy of the data.

## License

MIT, see [LICENSE](LICENSE).
