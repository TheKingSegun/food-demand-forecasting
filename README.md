# Food Delivery Demand Forecasting

Time-series forecasting of food delivery order volumes for Lagos-based delivery platforms, using Prophet and ARIMA models to predict daily/weekly demand and optimise restaurant staffing and inventory.

## Project Overview

Accurate demand forecasting is critical for delivery-dependent restaurants. This project builds multi-model forecasting pipelines — comparing classical (ARIMA/SARIMA) and modern (Prophet, LSTM) approaches on real delivery order patterns.

## Models Compared
| Model | MAE | RMSE | MAPE |
|-------|-----|------|------|
| Naive Baseline | 48.2 | 62.1 | 18.4% |
| SARIMA(2,1,2)(1,1,1)[7] | 22.4 | 31.8 | 9.2% |
| Prophet (with regressors) | 18.7 | 26.4 | 7.8% |
| XGBoost (with lag features) | 16.1 | 23.5 | 6.9% |

## Features Used
- Day of week, month, public holidays (Nigerian calendar)
- Lag features (7-day, 14-day, 28-day)
- Weather (rain indicator — Lagos rainy season adjustment)
- Promotional events (Valentine's Day, Sallah, Christmas)
- Platform visibility score (rating proxy)

## Tools & Technologies
- Python: Prophet, statsmodels, scikit-learn, pandas
- Jupyter Notebook
- Plotly for interactive forecast visualisation

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/demand_forecasting.ipynb
```
