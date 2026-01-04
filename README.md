# Bitcoin Price Forecasting Project

## Objective
Predict Bitcoin closing prices 7 days ahead using linear, nonlinear, and deep learning time series models.

## Dataset
- Source: Yahoo Finance (yfinance)
- Asset: BTC-USD
- Period: 2019-2024
- Frequency: Daily

## Models
1. ARIMA - Linear model
2. SARIMA - Seasonal linear model
3. GARCH - Nonlinear volatility model
4. Exponential Smoothing - Nonlinear smoothing
5. LSTM - Deep learning model

## Project Structure
```
bitcoin-forecasting/
├── data/                  # Datasets
├── notebooks/             # Analysis notebooks
├── models/                # Saved models
├── results/               # Results and figures
└── requirements.txt       # Dependencies
```

## Setup Instructions
1. Install dependencies: `pip install -r requirements.txt`
2. Run notebooks in order (01 to 06)

## Team
- Person A: Data collection, EDA, Linear models
- Person B: Nonlinear models, Deep learning, Analysis