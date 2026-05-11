# NVIDIA Valuation & Forecast

A comprehensive financial statement analysis project that performs **Ratio Analysis**, **WACC**, **Free Cash Flow (FCF)** modeling, and **30-day stock price forecasting** to help investors make informed decisions on when to invest in NVIDIA (NVDA).

---

## Overview

This project combines fundamental financial analysis with quantitative forecasting techniques to evaluate NVIDIA's intrinsic value and near-term price trajectory. It covers five fiscal years (FY2022–FY2026) of financial data and applies two independent forecasting models to provide a balanced investment outlook.

---

## Features

| Analysis | Description |
|---|---|
| **Ratio Analysis** | Profitability, liquidity, leverage, and efficiency ratios across 5 fiscal years |
| **CAPM & Cost of Equity** | Capital Asset Pricing Model with Beta = 1.90, Rf = 4.2% |
| **WACC** | Weighted Average Cost of Capital — FY2026: 14.35% |
| **Free Cash Flow (FCF)** | FCF trend from $8.1B (FY2022) to $96.7B (FY2026) |
| **Monte Carlo Simulation** | 100,000 paths over 30 trading days using geometric Brownian motion |
| **Prophet Forecast** | Facebook Prophet time-series model with trend + seasonality components |
| **Investment Decision** | Synthesized BUY / HOLD / SELL recommendation with risk breakdown |

---

## Project Structure

```
nvidia-valuation-and-forecast/
├── NVIDIA_notebook.ipynb               # Main Jupyter notebook — all analysis & visualizations
├── NVIDIA_Financial_Analysis.html      # Interactive HTML dashboard (Chart.js)
└── data/
    ├── NVIDIA _Financial Statements.xlsx  # Source financial data (7 worksheets)
    ├── HistoricalPrices NVIDIA Corp.csv   # Daily NVDA stock prices — last entry: 23 Mar 2026
    └── S&P 500.csv                        # S&P 500 historical data for beta & CAPM
```

> **Data cutoff:** Historical price data ends on **23 March 2026** (last available trading day in the dataset). The 30-day forecasts (Monte Carlo & Prophet) project from this date through **~22 April 2026**.

---

## Tech Stack

- **Python 3** — Pandas, NumPy, SciPy, Scikit-learn
- **Jupyter Notebook** — interactive analysis environment
- **Facebook Prophet** — time-series forecasting
- **Matplotlib / Seaborn** — static charts and plots
- **Chart.js** — interactive web visualizations in HTML dashboard
- **openpyxl** — Excel data ingestion

---

## Key Findings (FY2026)

| Metric | Value |
|---|---|
| Revenue | $215.9B (+65% YoY) |
| Net Income | $120.0B |
| Net Margin | 55.6% |
| Free Cash Flow | $96.7B |
| FCF Margin | 44.8% |
| WACC | 14.35% |
| ROE | 76.3% |
| Current Ratio | 3.91× |
| EPS (Diluted) | $4.90 (+66.7% YoY) |

### 30-Day Price Forecast (base: $175.64 as of 23 Mar 2026 — projected through ~22 Apr 2026)

| Model | Day-30 Target | 90–95% Confidence Interval |
|---|---|---|
| Monte Carlo | $178.58 (+1.68%) | $130 – $239 |
| Prophet | $160.54 (−8.58%) | $146 – $176 |
| Blended View | $170 – $185 | — |

---

## How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/Khanh-Lu/nvidia-valuation-and-forecast.git
   cd nvidia-valuation-and-forecast
   ```

2. **Install dependencies**
   ```bash
   pip install pandas numpy matplotlib seaborn scipy scikit-learn openpyxl prophet
   ```

3. **Launch the notebook**
   ```bash
   jupyter notebook NVIDIA_notebook.ipynb
   ```

4. **View the HTML dashboard**
   Open `NVIDIA_Financial_Analysis HTML.html` directly in any browser — no server required.

---

## Investment Disclaimer

> This project is for **educational and research purposes only**. Nothing in this repository constitutes financial advice. Past performance and model forecasts do not guarantee future results. Always conduct your own due diligence before making any investment decisions.
