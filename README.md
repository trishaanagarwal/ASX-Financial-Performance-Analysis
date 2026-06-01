# ASX Listed Company Financial Performance Analysis

## Overview
A data analysis project examining the performance of 16 ASX-listed companies across 4 sectors (Banks, Mining, Healthcare, Retail) from 2022 to 2024.

## Viewing the Notebook
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/trishaanagarwal/ASX-Financial-Performance-Analysis/blob/main/AXS-Financial-Performance-Analysis.ipynb)

## Tools Used
- Python (pandas, numpy, plotnine)
- SQLite3 for data storage and querying
- yfinance for pulling live ASX stock data

## Questions Answered
1. What is the average closing price of each stock over the 3 year period?
2. Which stock had the highest and lowest total price growth?
3. Which stock had the highest average trading volume?
4. Which stock was the most volatile?
5. Which year was the most volatile for each sector?
6. What was the average closing price per sector per year?
7. Which sector had the highest total trading volume?
8. How correlated are the 4 bank stocks with each other?
9. How correlated are mining stocks vs bank stocks?
10. Which stock gave the best average daily return?

## Key Findings
- JBH.AX gave the best average daily return over the 3 year period
- MIN.AX was the most volatile stock with a 3.04% average daily price swing
- All 4 bank stocks are highly correlated with each other (above 0.94)
- The mining sector had the highest total trading volume
- MIN.AX and SHL.AX were the only stocks with negative average daily returns

## Data
- 16 ASX stocks across Banks, Mining, Healthcare and Retail sectors
- Daily price data from January 2022 to December 2024
- Source: Yahoo Finance via yfinance library
