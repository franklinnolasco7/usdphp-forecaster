# USD/PHP Exchange Rate Forecaster

A time series forecasting project for the USD to Philippine Peso (PHP) exchange rate. Pulls live data from Yahoo Finance and generates a 30-day forecast using ARIMA and a lagged linear regression baseline, evaluated with walk-forward validation.

![Forecast Chart](assets/forecast_usdphp.png)

---

## Overview

The Philippine peso is one of the more closely watched currencies in Southeast Asia, largely because of OFW remittances and the country's import-heavy economy. This project explores how well a classical time series model can forecast short-term rate movement.

**Models used:**

- ARIMA(1,1,1) — primary forecasting model
- Linear Regression with lag features — baseline for comparison

**Evaluation method:** Walk-forward validation (no look-ahead bias)

---

## Results

![Model Comparison](assets/model_comparison.png)

| Model             | MAE     |
| ----------------- | ------- |
| Linear Regression | ₱0.2241 |
| ARIMA(1,1,1)      | ₱0.2253 |

Both models perform similarly, which is expected for exchange rate data. The linear regression edges out ARIMA slightly, but the difference is negligible — roughly ₱0.001 per dollar. This is consistent with currency markets behaving close to a random walk.

**30-day forecast (as of May 2026):**

|                       | Rate   |
| --------------------- | ------ |
| Current rate          | ₱61.74 |
| Forecast end (day 30) | ₱61.51 |
| Change                | -0.37% |

---

## Charts

**EDA — Full History, Daily Returns, Rolling Volatility**

![EDA](assets/eda_usdphp.png)

The peso has weakened significantly since 2021, moving from around ₱48 to over ₱61. Volatility spikes are visible around the COVID shock (2020), the 2022 rate hike cycle, and again in early 2026.

**Yearly Average Rates**

![Yearly Average](assets/yearly_average.png)

| Year | Avg Rate              |
| ---- | --------------------- |
| 2018 | ₱52.59                |
| 2019 | ₱51.75                |
| 2020 | ₱49.61                |
| 2021 | ₱49.29                |
| 2022 | ₱54.54                |
| 2023 | ₱55.58                |
| 2024 | ₱57.23                |
| 2025 | ₱57.36                |
| 2026 | ₱59.19 (partial year) |

**Stationarity Test**

![Stationarity](assets/stationarity.png)

The original rate series has a clear upward trend and fails the ADF test. First-order differencing removes the trend and produces a stationary series suitable for ARIMA.

**ACF / PACF**

![ACF PACF](assets/acf_pacf.png)

Both plots show a sharp drop after lag 1 with no significant spikes beyond that. This confirms ARIMA(1,1,1) is a reasonable starting configuration.

**ARIMA Diagnostics**

![ARIMA Diagnostics](assets/arima_diagnostics.png)

The residual ACF shows no significant autocorrelation — the model has captured the structure in the data. The residual distribution is heavily peaked near zero (most daily changes are small) with fat tails from occasional large moves, which is typical for currency data.

---

## Project Structure

```
usdphp-forecaster/
├── usdphp_forecaster.ipynb   # Main notebook
├── requirements.txt
├── assets/
│   ├── forecast_usdphp.png
│   ├── model_comparison.png
│   ├── eda_usdphp.png
│   ├── yearly_average.png
│   ├── stationarity.png
│   ├── acf_pacf.png
│   └── arima_diagnostics.png
└── README.md
```

---

## Quickstart

**1. Clone the repo**

```bash
git clone https://github.com/franklinnolasco7/usdphp-forecaster.git
cd usdphp-forecaster
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Run the notebook**

Open `usdphp_forecaster.ipynb` in Jupyter, VS Code, or Google Colab and run all cells. Data is pulled live from Yahoo Finance so no manual download is needed.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/franklinnolasco7/usdphp-forecaster/blob/main/usdphp_forecaster.ipynb)

---

## Adapting to Other Currency Pairs

Change the ticker at the top of the notebook to forecast any Yahoo Finance currency pair:

```python
TICKER = 'PHP=X'      # USD/PHP (default)
# TICKER = 'EURUSD=X' # EUR/USD
# TICKER = 'GBPUSD=X' # GBP/USD
# TICKER = 'JPYUSD=X' # JPY/USD
```

---

## Key Findings

The ARIMA forecast produces a near-flat prediction over 30 days, which is expected behavior for exchange rates. Currency markets behave close to a random walk, meaning the model's best guess is that the rate stays near its current level. The widening confidence interval is not a flaw — it honestly reflects how uncertain 30-day currency forecasts are.

**Rate context for the Philippines:**

| Rate (₱/$) | Implication                                                    |
| ---------- | -------------------------------------------------------------- |
| Below ₱50  | Strong peso — favorable for imports and OFW spending           |
| ₱50 to ₱58 | Moderate — within BSP's general comfort zone                   |
| Above ₱58  | Weakening peso — benefits OFW remittances, raises import costs |

At ₱61.74 as of May 2026, the peso is above the historical comfort zone, continuing a trend that started in 2022.

---

## Possible Improvements

| Idea           | Description                                                |
| -------------- | ---------------------------------------------------------- |
| Auto-ARIMA     | Use `pmdarima` to search for optimal (p,d,q) automatically |
| SARIMA         | Add seasonal component if monthly patterns are present     |
| Prophet        | Handles trend and seasonality with less manual tuning      |
| External data  | Add BSP interest rates, inflation, or remittance volumes   |
| LSTM           | Deep learning for longer forecast horizons                 |
| Live dashboard | Deploy with Streamlit or Gradio                            |

---

## Disclaimer

This project is for educational purposes only. Exchange rate forecasts are inherently uncertain. Do not use this for actual financial decisions. Always consult a licensed financial advisor.

---

## License

MIT License — see [LICENSE](LICENSE) for details.
