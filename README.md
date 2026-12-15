# Feature-Engineering
Stock market data cleaning and feature engineering using Python, moving averages, lag features, crossover signals, and RSI.
# Stock Market Data Cleaning & Feature Engineering

## Project Overview

This project focuses on cleaning stock market data and developing technical features for time-series analysis as part of my **SkillMe Remote Data Science Internship – Week 2**.

## Objectives

- Handle missing trading-day data.
- Calculate daily stock returns.
- Generate 20-day and 50-day moving averages.
- Create lag features for time-series analysis.
- Identify bullish and bearish crossover signals.
- Visualize stock prices and trading signals.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Google colab

## Stocks Analyzed

- Apple (AAPL)
- Microsoft (MSFT)
- Tesla (TSLA)

## Key Features

| Feature     | Description                           |
| ----------- | ------------------------------------- |
| `return_1d` | Daily percentage return               |
| `ma_20`     | 20-day moving average                 |
| `ma_50`     | 50-day moving average                 |
| `lag_1`     | Previous day's closing price          |
| `signal`    | Bullish and bearish crossover signals |

## Project Structure

```text
├── Task2Clean_Data_and_Engineer_Executed.ipynb
├── data/
│   ├── AAPL_features.csv
│   ├── MSFT_features.csv
│   └── TSLA_features.csv
├── images/
└── README.md
```

## Results

The project demonstrates stock data preprocessing, technical feature engineering, moving average crossover detection, and visualization for three major technology stocks.

## Learning Outcomes

- Data cleaning and preprocessing
- Time-series feature engineering
- Technical indicator calculation
- Data visualization
- Working with financial datasets

## Internship

**Program:** Remote Data Science Internship
**Organization:** SkillMe
**Task:** Week 2 – Clean Data and Engineer Trading Features

---

*Developed as part of my journey in Data Science and Financial Data Analysis.*
