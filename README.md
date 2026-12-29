{
 "cells": [
  {
   "cell_type": "markdown",
   "id": "723510d8",
   "metadata": {},
   "source": [
    "\n",
    "# Project 01 — S&P 500 Returns and Volatility Clustering\n",
    "\n",
    "## Objective\n",
    "Investigate volatility clustering using 20 years of S&P 500 daily returns.\n",
    "\n",
    "## Dataset\n",
    "- Source: Yahoo Finance\n",
    "- Ticker: ^GSPC\n",
    "- Period: 2006–2025\n",
    "- Observations: 5,031 trading days\n",
    "- Valid daily returns: 5,030\n",
    "\n",
    "## Methodology\n",
    "1. Download and validate historical prices.\n",
    "2. Calculate close-to-close daily returns.\n",
    "3. Visualize daily returns.\n",
    "4. Calculate 21-day rolling sample standard deviation.\n",
    "5. Calculate absolute and squared returns.\n",
    "6. Calculate lagged Pearson autocorrelation for lags 1–30.\n",
    "\n",
    "## Key Formulas\n",
    "- Daily return: (Current Price - Previous Price) / Previous Price\n",
    "- Variance: Sum of squared deviations from the mean / (n - 1)\n",
    "- Volatility: Square root of variance\n",
    "- Absolute return: |Return|\n",
    "- Squared return: Return^2\n",
    "- Autocorrelation: Correlation between current and lagged observations\n",
    "\n",
    "## Results\n",
    "Lag-1 autocorrelation:\n",
    "- Daily returns: -0.1230\n",
    "- Absolute returns: 0.3166\n",
    "- Squared returns: 0.3206\n",
    "\n",
    "## Conclusion\n",
    "Absolute and squared returns exhibited persistent positive\n",
    "autocorrelation, providing evidence of volatility clustering.\n",
    "Signed returns showed much weaker persistence.\n",
    "\n",
    "## Limitations\n",
    "- S&P 500 price returns exclude dividends.\n",
    "- The rolling volatility windows overlap.\n",
    "- No formal statistical significance test was performed.\n",
    "\n",
    "## Libraries\n",
    "yfinance, pandas, numpy, matplotlib\n"
   ]
  }
 ],
 "metadata": {
  "language_info": {
   "name": "python"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 5
}
