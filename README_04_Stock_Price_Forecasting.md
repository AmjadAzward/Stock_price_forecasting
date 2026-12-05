# Stock Price Trend Analysis and Forecasting

<div align="center">

**Time Series Forecasting Mini-Project**

Analysing trend and volatility of a stock, making the series stationary, forecasting 10 trading days, and testing honestly whether a model beats "tomorrow equals today".

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Statsmodels](https://img.shields.io/badge/Statsmodels-Time_Series-4051B5?style=for-the-badge)

</div>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Project Workflow](#project-workflow)
- [Forecasting Models](#forecasting-models)
- [Results and Model Comparison](#results-and-model-comparison)
- [Key Findings](#key-findings)
- [Technologies Used](#technologies-used)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Future Improvements](#future-improvements)
- [References](#references)
- [Author](#author)

## Project Overview

This project studies the daily adjusted closing price of **Microsoft (MSFT)** over five years (**1 March 2011 to 1 March 2016**, 1,259 trading days).

It analyses trend and volatility, shows why a raw price is non-stationary and what differencing changes, forecasts the **next 10 trading days**, and compares ARIMA against a simple naive baseline.

> **For learning only. This project is not investment advice.**

The work follows a five-day time-series forecasting workflow, from initial data exploration through model evaluation and interpretation. Data are always split in time order and never shuffled.

## Objectives

- Explore the price trend with 20-day and 50-day moving averages.
- Measure volatility using rolling standard deviation of daily returns.
- Handle holiday gaps and check outliers.
- Show with ADF and KPSS that the price is non-stationary and the differenced series is stationary.
- Build naive, moving-average, exponential-smoothing and ARIMA(p,1,q) models.
- Compare ARIMA against the naive baseline over several test windows.
- Discuss honestly what past prices can and cannot predict.

## Dataset

The project uses daily adjusted closing prices of one listed company.

| Property | Description |
|---|---|
| Company | Microsoft (ticker MSFT) |
| Time period | 1 March 2011 - 1 March 2016 |
| Number of observations | 1,259 trading days (1,306 weekdays) |
| Frequency | Daily (trading days only) |
| Target variable | Adjusted close |
| Unit | US dollars |
| Price move | 22.76 at the start to 52.58 at the end (+131%) |
| Volume | Not available in this data source |

Yahoo Finance was not reachable when the project was built, so the data come from a public GitHub dataset of several tickers (the MSFT column). If `msft_daily_close.csv` is missing, the notebook rebuilds it from that source. To use another company, replace the CSV with a Yahoo Finance download (Date and Close columns).

## Project Workflow

The project is organised around five stages:

### Day 1 - Data Import and Exploration

- Load the CSV, set Date as the index and keep the Close column.
- Note that data exist only for trading days.
- Plot the closing price.

### Day 2 - Time-Series Components and Exploratory Analysis

- Plot 20-day and 50-day moving averages.
- Plot rolling standard deviation of daily returns as volatility.
- Decompose the series (period 252) and describe the trend.

### Day 3 - Preprocessing and Stationarity

- Forward-fill 47 holiday gaps on a Monday to Friday calendar.
- Check outliers in daily returns.
- Run ADF and KPSS on the price, first difference and log returns.
- Plot ACF and PACF of the differenced series.

### Day 4 - Forecasting Models

- Build naive and 20-day moving-average baselines.
- Fit simple and Holt exponential smoothing.
- Fit ARIMA(p,1,q) with the order chosen by AIC.

### Day 5 - Evaluation and Interpretation

- Test on the last 30 trading days with multi-step forecasts.
- Compare ARIMA and naive one step ahead, and over eight 30-day windows.
- Compute MAE, MSE, RMSE and MAPE.
- Forecast the next 10 trading days with 95% intervals.

## Forecasting Models

Five forecasting approaches are compared:

| Model | Description |
|---|---|
| Naive | Last close held flat (the "previous day price" baseline). |
| Moving Average (20) | Mean of the last 20 days, held flat. |
| Simple Exponential Smoothing | Level only; the fitted smoothing level is 1.0, which makes it identical to the naive forecast. |
| Holt Smoothing | Level plus additive trend. |
| ARIMA(2,1,2) | d = 1 from the stationarity tests; order chosen by AIC from 16 candidates. |

ARIMA(2,1,2) has an AIC only 2.8 lower than the random-walk model ARIMA(0,1,0), a small gain for four extra parameters.

## Results and Model Comparison

The last 30 trading days (20 January to 1 March 2016) form the test set. First, 30-day multi-step forecasts made from the end of the training data:

| Model | MAE | RMSE | MAPE |
|---|---:|---:|---:|
| **Holt (trend) smoothing** | **1.265** | **1.583** | **2.43%** |
| Naive (last close, flat) | 1.435 | 1.765 | 2.75% |
| Simple exp. smoothing | 1.435 | 1.765 | 2.75% |
| ARIMA(2,1,2) | 1.464 | 1.793 | 2.81% |
| Moving average (20, flat) | 2.315 | 2.572 | 4.57% |

Second, a fairer head-to-head of ARIMA against "tomorrow equals today", one step ahead:

| Method | MAE | RMSE | MAPE |
|---|---:|---:|---:|
| ARIMA(2,1,2) (1-step) | 0.8050 | 1.0445 | 1.55% |
| Naive: previous close | 0.8011 | 1.0469 | 1.55% |
| Moving average (20,1-step) | 1.2526 | 1.5680 | 2.45% |

*Errors are in US dollars. Lower values indicate lower forecast error.*

Holt smoothing had the lowest multi-step error, but only because its constant upward drift matched a recovery in price in this window, not because of skill. **ARIMA did not beat the naive baseline**: one-step MAE was 0.805 against 0.801 USD, ARIMA called the direction of the move correctly on only 45% of days, and it beat naive in only 2 of 8 consecutive 30-day windows.

## Key Findings

- The price is non-stationary (ADF p = 0.94; KPSS rejects stationarity). The first difference and log returns pass both tests, so d = 1 is enough.
- Daily returns average 0.07% with a standard deviation of 1.5% (about 24% annualised), and volatility clusters in time.
- The 20-day and 50-day averages crossed 29 times in five years, so crossovers were noisy as signals.
- Daily differences are close to white noise (Ljung-Box p = 0.057 at lag 10).
- ARIMA residuals are clean, but ARIMA adds nothing over the naive forecast, which is consistent with the efficient-market view.
- The useful output is the prediction interval, not the point forecast: it widens from about plus or minus 1.1 USD on day 1 to plus or minus 3.0 USD on day 10.

### 10-Trading-Day Forecast

ARIMA(2,1,2) refitted on all data gives an essentially flat forecast of about **52.5 to 52.7 USD** (last close 52.58 USD), with a 95% range of about 49.5 to 55.6 USD by day 10.

This is a learning exercise and not a trading signal.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Analysis and experimentation |
| Pandas | Data loading, manipulation and time-series indexing |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Statsmodels | Decomposition, stationarity tests, smoothing, ARIMA and SARIMA |
| Scikit-learn | Forecast evaluation metrics |

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/AmjadAzward/Stock_Price_Forecasting.git
cd Stock_Price_Forecasting
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
```

Activate it:

**macOS / Linux**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install pandas numpy matplotlib statsmodels scikit-learn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `stock_price_forecasting.ipynb` and run the cells from top to bottom (Kernel > Restart & Run All). The notebook also works in Google Colab.

> **Dataset note:** Keep `msft_daily_close.csv` in the same directory as the notebook. If it is missing, the notebook rebuilds it from the public source (internet connection required).

## Project Structure

```text
Stock_Price_Forecasting/
│
├── stock_price_forecasting.ipynb
│   └── Complete five-stage analysis and forecasting workflow (executed, with outputs)
│
├── msft_daily_close.csv
│   └── Microsoft (MSFT) daily adjusted close, 2011-2016
│
├── stock_price_forecasting_report.pdf
│   └── Project report: findings, charts and model evaluation
│
├── stock_price_forecasting_report.docx
│   └── Editable Word version of the report
│
├── figures/
│   └── Charts used in the report
│
├── results/
│   └── Metric tables and forecasts exported as CSV
│
└── README.md
    └── Project documentation
```

*The notebook creates the `figures/` and `results/` folders when it is run.*

## Future Improvements

- Model volatility directly, for example with GARCH models.
- Add volume and market-index variables.
- Evaluate directional accuracy and trading costs across more stocks.
- Use a Yahoo Finance download with Volume for a longer and richer history.

## References

1. Daily adjusted closing prices of Microsoft (MSFT). plotly/datasets repository, stockdata.csv. https://github.com/plotly/datasets
2. Box, G. E. P., Jenkins, G. M., Reinsel, G. C., & Ljung, G. M. *Time Series Analysis: Forecasting and Control*. Wiley.
3. Hyndman, R. J., & Athanasopoulos, G. *Forecasting: Principles and Practice*. https://otexts.com/fpp3/
4. Statsmodels documentation. https://www.statsmodels.org/
5. Scikit-learn documentation. https://scikit-learn.org/stable/
6. Fama, E. F. (1970). Efficient capital markets: A review of theory and empirical work. *The Journal of Finance*, 25(2), 383-417.

## Author

**Amjad Azward**

- GitHub: [@AmjadAzward](https://github.com/AmjadAzward)
- Email: amjadazward693@gmail.com

---

<div align="center">

**Stock Price Trend Analysis and Forecasting | Time Series Analysis | Python**

</div>
