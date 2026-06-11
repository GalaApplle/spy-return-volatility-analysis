# SPY Return and Volatility Analysis

This project analyzes SPY, an exchange-traded fund that tracks the S&P 500. The goal of the project is to examine daily returns, daily volatility, cumulative growth, and the long-run trend behavior of SPY using R.

## Project Overview

The analysis uses historical SPY price data from Yahoo Finance through the `quantmod` package in R. The project calculates daily returns from closing prices, summarizes the average daily return and daily volatility, visualizes the distribution of returns, estimates rolling volatility, and models cumulative growth over time with a simple linear trend model.

## Main Methods Used

* Daily return calculation
* Summary statistics
* Histogram of daily returns
* Time series plots
* 30-day rolling volatility
* Cumulative growth using compounded returns
* Simple linear regression trend model

## Key Takeaway

SPY showed a small positive average daily return over the observed period, but daily returns varied much more than the average return itself. The cumulative growth plot and trend model showed a long-run upward pattern, while the daily return and rolling volatility plots showed that short-term market movement was still noisy and volatile.

## Files

* `Market-Trend-and-Return-Analysis.Rmd`: source R Markdown file
* `Market-Trend-and-Return-Analysis.html`: rendered project report

## Tools Used

* R
* R Markdown
* quantmod
* zoo
