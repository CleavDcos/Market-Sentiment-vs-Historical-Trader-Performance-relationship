# PrimeTrade Data Science Assignment

## Overview

This project analyzes the relationship between Bitcoin market sentiment and trader performance using historical trading data from Hyperliquid and the Bitcoin Fear & Greed Index.

The objective is to determine whether market sentiment influences trading profitability, win rates, risk-taking behavior, and overall trading performance.

---

## Dataset Description

### 1. Bitcoin Fear & Greed Index

Contains daily market sentiment classifications:

* Fear
* Neutral
* Greed

The dataset provides insight into overall market psychology and investor behavior.

### 2. Hyperliquid Historical Trader Data

Contains detailed trading activity including:

* Account information
* Trading symbol
* Trade direction (Buy/Sell)
* Position size
* Execution price
* Realized Profit & Loss (PnL)
* Timestamp
* Other trade-related metrics

---

## Project Objectives

* Analyze trader profitability across different market sentiment regimes.
* Compare trading performance during Fear and Greed periods.
* Examine win rates and risk-taking behavior.
* Evaluate Long vs Short trade performance.
* Identify the most profitable and actively traded assets.
* Generate actionable trading insights and recommendations.

---

## Methodology

### Data Cleaning

* Converted timestamps to datetime format.
* Standardized column names.
* Removed duplicate records.
* Handled missing values.
* Converted relevant fields to numeric types.

### Feature Engineering

Created additional features including:

* Trade Date
* Win/Loss Indicator
* Absolute PnL
* Trade Direction
* Risk Score
* Profit Margin Percentage
* Risk-Adjusted Return

### Dataset Integration

Merged trader data with the Fear & Greed Index using trading dates to align sentiment with trading activity.

---

## Exploratory Data Analysis

The following analyses were performed:

### Profitability Analysis

* Average PnL by sentiment
* Median PnL by sentiment
* Total cumulative PnL

### Win Rate Analysis

* Win rate during Fear periods
* Win rate during Greed periods

### Risk Analysis

* Leverage distribution
* Risk score distribution
* Relationship between risk and profitability

### Trade Behavior Analysis

* Trade size distribution
* Trading frequency
* Long vs Short performance

### Asset Analysis

* Most profitable symbols
* Most traded symbols

### Account Analysis

* Top-performing traders
* Lowest-performing traders

---

## Statistical Analysis

The notebook includes:

* T-Test for profitability comparison across sentiment regimes
* Chi-Square Test for win-rate significance
* Correlation analysis between trading metrics
* Risk-return relationship analysis

---

## Key Findings

* Greed periods generated higher average profitability than Fear periods.
* Win rates were slightly higher during Greed conditions.
* Trading behavior varied significantly across sentiment regimes.
* Short positions performed particularly well during Greed markets.
* Long positions showed stronger performance during Fear markets.
* HYPE, BTC, ETH, and SOL were among the most influential assets by profitability and trading activity.
* Market sentiment appears to have a measurable impact on trader performance.

---

## Visualizations

The project includes:

* Sentiment Distribution
* Average PnL by Sentiment
* Total PnL by Sentiment
* Win Rate Comparison
* Risk Score Distribution
* Trade Size Distribution
* PnL Distribution
* Top Profitable Assets
* Top Traded Assets
* Long vs Short Analysis
* Correlation Heatmap
* Cumulative Profit Trend

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy
* Scikit-Learn
* Jupyter Notebook

---

## Repository Structure

```text
PrimeTrade_Assignment/
│
├── data/
│   ├── fear_greed.csv
│   └── historical_data.csv
│
├── notebook.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

## How to Run

1. Clone the repository.

```bash
git clone <repository-url>
```

2. Install dependencies.

```bash
pip install -r requirements.txt
```

3. Launch Jupyter Notebook.

```bash
jupyter notebook
```

4. Open and run:

```text
notebook.ipynb
```

---

## Conclusion

This analysis demonstrates that market sentiment influences trader profitability, win rates, and risk-taking behavior. By incorporating sentiment indicators into trading decisions and risk management frameworks, traders and firms can potentially improve performance and better adapt to changing market conditions.
