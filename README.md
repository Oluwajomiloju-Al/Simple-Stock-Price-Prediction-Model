# Stock Price Prediction Model:
This project contains of linear regression and random forrest algorithms used to predict stock prices of the S&amp;P 500 based on two technical indicators: Simple Moving Average and Relative Strength Index.

## Overview
This project builds a data-driven stock prediction system using historical market data. It answers a simple but powerful question:
Given today’s market conditions, what will the stock price be tomorrow?

Using real stock data (open, high, low, volume), the model learns patterns and predicts the next day’s closing price.

## What this Project Achieved:
- I transformed raw stock data into meaningful financial indicators
- Built and compared two predictive models that evaluated performance using clear, and measurable metrics
- Identified which model is more reliable for decision-making

### Basic Market Data

- Open → Price at market start  
- High → Highest price of the day  
- Low → Lowest price of the day  
- Volume → Number of shares traded  
These describe daily market behaviour.

## Technical Indicators implemented were:

### 1. SMA (Simple Moving Average - 10 days)
What it does:
- Averages the last 10 days of closing prices
Why it matters:
- Smooths out short-term noise  
- Shows the overall trend
Think of it as:
Where is the stock generally heading?

### 2. RSI (Relative Strength Index - 14 days)
What it does: Measures whether a stock is overbought or oversold

Range: 0 (indicates weak) - 100(indicates very strong)
Interpretation:
- Above 70 → Overbought (may fall)  
- Below 30 → Oversold (may rise)

Here we met, is the stock overheating or undervalued?

### 4. Target Variable:
- The model predicts tomorrow’s closing price
- Created by shifting today’s data forward by one day

## Models Used

### 1. Linear Regression

What it does:
- Finds a straight-line relationship between inputs and price

What it shows:
- Captures clear trends
- Works best when the market behaves smoothly

Strength:
- Simple, fast, highly interpretable


### 2. Random Forest

What it does:
- Uses many decision trees to model complex patterns

What it shows:
- Captures non-linear relationships
- Detects hidden patterns in volatile markets

Strength:
- Flexible and powerful when data is complex

## Model Evaluation (How Performance is Measured)
### MAE (Mean Absolute Error):
- Average prediction error
- Lower is better

### RMSE (Root Mean Squared Error):
- Penalizes large mistakes more heavily
- Lower is better

### R² Score:
- Measures how well the model explains price movement
- 1.0 = perfect prediction
- 0 = no predictive power

## What the Results Show
### Linear Regression:
- Very low error
- Very high accuracy
- Strong alignment with actual prices

Insight:
The stock data follows a clear and stable trend.

### Random Forest:
- Higher error
- Less stable predictions
- More computational effort

Insight:
The dataset does not require complex modeling.

## Final Interpretation:
The market behaviour in this dataset is largely linear and trend-driven, which is why Linear Regression outperforms Random Forest.


## Why This Matters (For Stakeholders)
### Reliable Forecasting:
Accurate next-day price estimation

### Better Decision-Making:
Supports:
- Investment timing
- Risk assessment
- Strategy planning

### Model Selection Insight:
Not all complex models are better. Choosing the right model is critical.

## Simple Summary on what I did so far:
- Simpler models can outperform complex ones
- Feature engineering (SMA, RSI) adds real value
- Evaluation metrics are essential for trust
- Data quality and structure drive performance

