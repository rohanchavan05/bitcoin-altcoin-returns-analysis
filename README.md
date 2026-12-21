# What Drives Bitcoin Returns?

A regression study of how daily Bitcoin returns move with five other cryptoassets, and whether the result holds once the S&P 500 is included.

Individual coursework for the Analytics for Finance and Accounting module, MSc Finance, Accounting and Management, University of Bradford.

## Results

- The model explains about 56% of the daily variation in Bitcoin returns (adjusted R-squared 0.56).
- Ethereum has the largest effect. A 1% rise in Ethereum goes with a 0.28% rise in Bitcoin on the same day, holding the others constant.
- Adding the S&P 500 changes little. R-squared goes from 0.557 to 0.563 and the Ethereum coefficient from 0.283 to 0.268.

| Asset | Coefficient |
|---|---|
| Ethereum | 0.283 |
| XRP | 0.152 |
| Bitcoin Cash | 0.092 |
| Litecoin | 0.045 |
| Cardano | 0.038 |

## Data

- Daily closing prices for Bitcoin, Ethereum, Cardano, XRP, Litecoin and Bitcoin Cash
- 1 January 2019 to 30 September 2025, 2,465 daily observations
- S&P 500 daily adjusted close from Yahoo Finance

## Method

1. Sorted and cleaned the price series, then converted prices to daily log returns
2. Matched crypto prices, which trade every day, to S&P 500 prices, which trade on weekdays only, using lookups on a master date index
3. Descriptive statistics and a correlation matrix
4. Multiple linear regression (OLS) in Excel with INDEX and LINEST
5. Robustness check with the S&P 500 as a control variable

## Files

- [Full report (Word)](bitcoin-altcoin-returns-analysis.docx)
- [Raw prices (Excel)](Database.xlsx)
- [Cleaned data set (Excel)](CleanData_Set.xlsx)

## Limitations

- The regression uses same-day returns, so it shows how the assets move together. It does not forecast Bitcoin or prove cause.
- S&P 500 returns are set to zero on weekends and holidays.
- OLS assumes constant volatility, and crypto volatility comes in clusters. A GARCH model would be a sensible next step.

This is academic work, not investment advice.
