# Bitcoin Price Forecasting Project

## Overview
This project implements and compares multiple time series forecasting models to predict Bitcoin (BTC-USD) closing prices 7 days ahead. The analysis encompasses linear, nonlinear, and deep learning approaches to understand which modeling techniques best capture Bitcoin's price dynamics.

## Objective
Develop and evaluate multiple time series models to predict Bitcoin closing prices 7 days into the future, enabling comparative analysis of different forecasting methodologies.

## Dataset

| Property | Value |
|----------|-------|
| **Source** | Yahoo Finance (yfinance) |
| **Asset** | BTC-USD (Bitcoin USD) |
| **Period** | 2019-2024 |
| **Frequency** | Daily |
| **Data Points** | ~2000+ daily observations |

## Models Implemented

### Linear Models
- **ARIMA** - AutoRegressive Integrated Moving Average for capturing temporal dependencies
- **Holt's Linear Trend** - Simple yet effective trend-based forecasting method

### Nonlinear Models
- **GARCH** - Generalized Autoregressive Conditional Heteroskedasticity for volatility modeling
- **Exponential Smoothing** - Non-linear smoothing approach with trend and seasonality components

### Deep Learning
- **LSTM (Long Short-Term Memory)** - Recurrent neural network for capturing long-term temporal patterns
  - Saved models: `best_lstm_model.h5` and `best_lstm_model.keras`

## Project Structure

```
bitcoin-forecasting/
├── README.md                           # Project documentation
├── requirements.txt                    # Dependencies
├── data/
│   └── bitcoin_raw_data.csv           # Raw Bitcoin price data
├── notebooks/
│   ├── 01_data_collection_eda.ipynb   # Data collection and exploratory data analysis
│   ├── 02_statistical_tests.ipynb     # Statistical tests (stationarity, etc.)
│   ├── 03_linear_models.ipynb         # ARIMA and Holt's model development
│   ├── 04_nonlinear_models.ipynb      # GARCH and exponential smoothing
│   ├── 05_deeplearning_models.ipynb   # LSTM model development and training
│   └── 06_comparitive_analysis.ipynb  # Comparative analysis and results
├── models/
│   ├── best_lstm_model.h5             # LSTM model (HDF5 format)
│   └── best_lstm_model.keras          # LSTM model (Keras format)
├── results/
│   ├── all_models_final_results.csv           # Consolidated results
│   ├── final_model_comparison.csv             # Comparative metrics
│   ├── arima_only_metrics.csv                 # ARIMA performance
│   ├── arima_only_predictions.csv            # ARIMA predictions
│   ├── linear_models_metrics.csv              # Linear models metrics
│   ├── linear_models_predictions.csv          # Linear models predictions
│   ├── nonlinear_models_results.csv           # Nonlinear models performance
│   ├── nonlinear_models_predictions.csv       # Nonlinear predictions
│   ├── lstm_results.csv                       # LSTM metrics
│   ├── lstm_predictions.csv                   # LSTM predictions
│   ├── statistical_tests_summary.csv          # Statistical test results
│   ├── project_summary.json                   # Project metadata
│   └── figures/                               # Generated plots and visualizations
├── Scripts/                            # Utility scripts
└── src/                                # Source code modules
```

## Installation & Setup

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)

### Step 1: Create Virtual Environment
```bash
python -m venv venv
source venv/Scripts/activate  # On Windows: venv\Scripts\activate
```

### Step 2: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 3: Activate Jupyter Kernel (Optional)
```bash
ipython kernel install --user --name bitcoin-forecasting
```

## Usage

### Running the Analysis
Execute the notebooks in sequential order:

1. **01_data_collection_eda.ipynb** - Load data from Yahoo Finance and perform exploratory analysis
2. **02_statistical_tests.ipynb** - Conduct stationarity tests (ADF, KPSS) and data preprocessing
3. **03_linear_models.ipynb** - Develop and evaluate ARIMA and Holt's models
4. **04_nonlinear_models.ipynb** - Build GARCH and exponential smoothing models
5. **05_deeplearning_models.ipynb** - Train and optimize LSTM neural network
6. **06_comparitive_analysis.ipynb** - Compare all models and generate final insights

### Running Individual Models
Each notebook is self-contained and can be run independently after data preparation.

## Key Results

- **Model Comparison**: See `results/final_model_comparison.csv`
- **Predictions**: Individual prediction files for each model in `results/`
- **Visualizations**: Plots and charts in `results/figures/`
- **Summary**: Project summary in `results/project_summary.json`

## Key Features

✅ Multi-model comparison framework
✅ Automated data collection from Yahoo Finance
✅ Statistical validation of time series properties
✅ Linear, nonlinear, and deep learning approaches
✅ Comprehensive performance metrics (MAE, RMSE, MAPE, etc.)
✅ 7-day ahead forecasting capability
✅ Detailed visualizations and comparative analysis

## Dependencies

| Package | Purpose |
|---------|---------|
| **numpy** | Numerical computing |
| **pandas** | Data manipulation |
| **scipy** | Scientific computing |
| **yfinance** | Yahoo Finance data collection |
| **matplotlib** | Data visualization |
| **seaborn** | Statistical visualization |
| **statsmodels** | Statistical models (ARIMA, etc.) |
| **arch** | GARCH models |
| **scikit-learn** | Machine learning utilities |
| **tensorflow** | Deep learning (LSTM) |
| **jupyter** | Interactive notebooks |

See `requirements.txt` for specific versions.

## Performance Metrics

Models are evaluated using:
- **MAE** (Mean Absolute Error)
- **RMSE** (Root Mean Squared Error)
- **MAPE** (Mean Absolute Percentage Error)
- **R² Score** (Coefficient of Determination)
- **AIC/BIC** (Information Criteria)

## Notes

- Bitcoin is highly volatile; forecasting accuracy may be limited
- Models trained on 2019-2024 data; performance may vary with different market conditions
- LSTM requires careful hyperparameter tuning for optimal results
- Statistical tests help validate assumptions for linear models

## Future Improvements

- [ ] Ensemble methods combining multiple models
- [ ] External features (market sentiment, macroeconomic indicators)
- [ ] Transformer-based models (Temporal Fusion Transformer)
- [ ] Bayesian approaches for uncertainty quantification
- [ ] Real-time prediction pipeline

## License

This project is provided as-is for educational and research purposes.

## Contact & Support

For questions or issues regarding this project, please refer to the individual notebook documentation.
