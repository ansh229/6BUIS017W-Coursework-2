# Microsoft stock price forecasting

6BUIS017W · Coursework 2

This notebook compares linear regression and random forest forecasts with the previous closing price. It uses 2021–2024 for training and 2025 for testing.

## Run in Google Colab

1. Open MSFT_Forecast.ipynb.
2. Upload MSFT.csv to the Files panel.
3. Select Runtime → Run all.

Daily MSFT prices come from [Yahoo Finance](https://finance.yahoo.com/quote/MSFT/history/) via yfinance, downloaded on 20 December 2026. The final three months of 2020 initialise the indicators.
