# Bitcoin & Altcoin Returns Analysis

## Overview
This project investigates the determinants of Bitcoin (BTC) returns using a 
quantitative regression approach, completed as part of the Analytics in Finance 
and Accounting module (MSc Finance, Accounting and Management, University of 
Bradford).

## Data
Daily price data for six major cryptoassets — Bitcoin, Ethereum, Litecoin, 
Cardano, Bitcoin Cash, and XRP — covering 1 January 2019 to 30 September 2025 
(2,465 daily observations). Prices were sorted chronologically, converted to 
daily logarithmic returns, and cleaned to address missing data and asynchronous 
trading calendars.

## Method
- Descriptive and correlation analysis to profile risk-return characteristics
- Multiple linear (OLS) regression in Excel (INDEX/LINEST) to identify the 
  determinants of Bitcoin returns
- Robustness check incorporating the S&P 500 as a macroeconomic control variable

## Key Findings
- The model achieved an adjusted R² of 0.56
- Ethereum returns were the strongest predictor of Bitcoin performance 
  (correlation of 0.70)
- Findings held after controlling for broader market sentiment (S&P 500)

## Files
- Raw and cleaned datasets (Excel)
- Full analysis report to follow

## Tools
Excel (LINEST, Pivot Tables), correlation and regression analysis
