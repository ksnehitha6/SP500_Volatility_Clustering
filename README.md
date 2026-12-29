
# S&P 500 Returns and Volatility Clustering

## Objective
Investigate volatility clustering using 20 years of S&P 500 daily returns.

## Dataset
- Source: Yahoo Finance
- Ticker: ^GSPC
- Period: 2006–2025
- Observations: 5,031 trading days
- Valid daily returns: 5,030

## Methodology
1. Download and validate historical prices.
2. Calculate close-to-close daily returns.
3. Visualize daily returns.
4. Calculate 21-day rolling sample standard deviation.
5. Calculate absolute and squared returns.
6. Calculate lagged Pearson autocorrelation for lags 1–30.

## Key Formulas
- Daily return: (Current Price - Previous Price) / Previous Price
- Variance: Sum of squared deviations from the mean / (n - 1)
- Volatility: Square root of variance
- Absolute return: |Return|
- Squared return: Return^2
- Autocorrelation: Correlation between current and lagged observations

## Results
Lag-1 autocorrelation:
- Daily returns: -0.1230
- Absolute returns: 0.3166
- Squared returns: 0.3206

## Conclusion
Absolute and squared returns exhibited persistent positive
autocorrelation, providing evidence of volatility clustering.
Signed returns showed much weaker persistence.

## Limitations
- S&P 500 price returns exclude dividends.
- The rolling volatility windows overlap.
- No formal statistical significance test was performed.

## Libraries
yfinance, pandas, numpy, matplotlib
