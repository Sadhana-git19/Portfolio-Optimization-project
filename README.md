# Portfolio-Optimization-project
Python-based multi-asset portfolio optimization project using ETFs. Implements mean–variance optimization and a 36-month rolling backtest to compare equal weight, minimum volatility, and maximum diversification strategies across risk and return metrics.

**Project Overview**

This project explores the construction and evaluation of diversified multi-asset portfolios using ETFs as investable proxies for major asset classes:
- US Equities
- 7–10 Year US Treasuries
- US REITs
- Commodities

Using Python, the project implements mean–variance portfolio optimization under alternative return assumptions and evaluates practical portfolio strategies through a systematic rolling backtest framework. The goal is to understand how portfolio allocations and risk–return outcomes change under different assumptions and to derive implementation-focused insights for investors with varying risk preferences.

**Objectives**

The project aims to:
1. Construct optimal portfolios using classical Mean–Variance Optimization (MVO)
2. Compare allocations under:
    - Historical return assumptions
    - Equal-Sharpe ratio assumptions
3. Study sensitivity of allocations to:
    - Changing expected return views
    - Shifts in volatility and correlation regimes
4. Backtest practical risk-based strategies
5. Evaluate performance using multiple real-world metrics

**Tools and Data Sources**

Programming Language: Python

Key Libraries:
- pandas
- numpy
- scipy
- matplotlib
- yfinance
- pandas-datareader

**Data Sources:**
- ETF price data via Yahoo Finance (yfinance)
- Risk-free rate and macro data from FRED

