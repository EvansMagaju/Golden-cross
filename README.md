# Golden-cross
calculating the golden cross using the SPY close price , MA 50 and MA 200

## Project Overview

This notebook analyzes the daily closing prices of the SPDR S&P 500 ETF Trust (SPY) over the last 5 years. The main objective is to identify "Golden Cross" moments, which are significant technical indicators for potential bull markets.

### What is a Golden Cross?
A Golden Cross occurs when the short-term moving average (in this case, the 50-day moving average) crosses above the long-term moving average (the 200-day moving average). This event is often interpreted by traders and analysts as a bullish signal, indicating the potential for a significant upward trend in the market.

### Dataset
The dataset `SPY_close_price_5Y.csv` contains daily closing prices for SPY for the specified period.

### Analysis Steps
1.  **Data Loading**: The `SPY_close_price_5Y.csv` file is loaded into a pandas DataFrame.
2.  **Moving Average Calculation**: The 50-day and 200-day Simple Moving Averages (SMAs) are calculated based on the 'Close' price.
3.  **Golden Cross Identification**: The code identifies instances where the 50-day SMA crosses from below to above the 200-day SMA.

### How to Run the Notebook
1.  Ensure you have the `SPY_close_price_5Y.csv` file in the same directory as this notebook.
2.  Execute the cells sequentially.

### Output
The final output displays the `Date`, `Close` price, `ma_50` (50-day moving average), `ma_200` (200-day moving average), and a `gc` (Golden Cross indicator) column for every row where a Golden Cross event was identified (`gc == 1`).
