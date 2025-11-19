README – Power Consumption Analysis

This project analyzes household power usage and performs four main tasks: EDA, Forecasting, Anomaly Detection, and Clustering, along with a simple Rule-Based AI usage categorizer. Designed for Google Colab.

Dataset Requirements:
- Date
- Time
- Global_active_power
- Global_reactive_power
- Voltage
- Global_intensity
- Sub_metering_1
- Sub_metering_2
- Sub_metering_3

Task 1 — EDA:
- Combine Date + Time into timestamp
- Clean numeric columns
- Handle missing values with interpolation
- Plot hourly power trend
- Hourly and weekday usage patterns
- Detect abnormal values using 3-sigma rule
- Identify top 5 high and low usage hours

Task 2 — Time-Series Forecasting (LSTM):
- Create sliding windows of past data
- Normalize values
- Train-test split (80/20)
- Build LSTM-based regression model
- Evaluate using MAE, RMSE, MAPE
- Plot predicted vs actual values

Task 3 — Unsupervised Learning:
A. IsolationForest anomaly detection
B. Daily consumption clustering using KMeans
- Create 24-hour daily power profiles
- Visualize cluster centroids
- Identify low/medium/high consumption days
- Automatically skips if dataset too small

Task 4 — Rule-Based AI Categorizer:
- Uses predicted power value
- <33rd percentile → Low Usage
- 33–66 percentile → Medium Usage
- >66th percentile → High Usage
- Provides a simple suggestion and JSON-like summary

How to Run in Colab:
1. Open Google Colab
2. Copy-paste the Python script
3. Upload CSV when prompted
4. Run all cells

