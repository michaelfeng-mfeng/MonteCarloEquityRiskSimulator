# Monte Carlo Equity Valuation & Risk Simulator

A Python simulation engine that models **10,000 possible one-year price paths** for a stock and turns them into a probability distribution of outcomes, instead of relying on a single forecast.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/michaelgfeng-creator/monte-carlo-equity-risk-simulator/blob/main/Monte_Carlo_Equity_Risk_Simulator.ipynb) · Built with Python, NumPy, pandas, SciPy, Matplotlib, yfinance

## Why it matters
A single price target hides the most important thing an investor needs to know: how wide the range of outcomes is and how bad the downside can get. This project quantifies that uncertainty.

## What it does
1. Pulls adjusted daily prices from **Yahoo Finance** and the 3-month Treasury rate from **FRED**.
2. Estimates annualized volatility and expected return (with a confidence interval on the return estimate).
3. Tests whether daily returns are actually normally distributed (skewness, kurtosis, Jarque-Bera test, Q-Q plot).
4. Simulates 10,000 paths with **Geometric Brownian Motion**, fully vectorized in NumPy.
5. Reports expected and median price, percentile ranges, probability of losses over 10/20/30%, **Value-at-Risk** and **Conditional VaR**.
6. Validates the simulation against the closed-form GBM solution.
7. Compares GBM with a **block-bootstrap** simulation (keeps fat tails and volatility clustering) and with actual historical one-year returns.
8. Stress-tests volatility and drift, including a risk-neutral scenario.

## Sample results (AAPL, run December 2026)
| Metric | Value |
|---|---|
| Starting price | $337.76 |
| Median simulated price in 1 year | $421.79 |
| P(loss > 20%), GBM | 6.0% |
| P(loss > 20%), block bootstrap | 5.3% |
| Excess kurtosis of daily returns | 6.2 (fat tails) |
| 95% confidence interval on annual drift | 10.0% to 42.4% |

**Key takeaway:** daily returns have much fatter tails than a normal distribution, and the expected-return estimate is extremely uncertain, so the model's downside numbers should be read as a range under assumptions, not a prediction.

## How to run
1. Open `Monte_Carlo_Equity_Risk_Simulator.ipynb` in Google Colab (or Jupyter).
2. Change `TICKER` in the configuration cell to any Yahoo Finance symbol.
3. Run all cells (about 30 seconds).

To run locally: `pip install -r requirements.txt`, then open the notebook in Jupyter.

## Limitations and next steps
- Constant volatility: next step is a GARCH(1,1) model.
- Normal shocks miss crashes: next step is Student-t shocks or jump-diffusion.
- Historical drift is a weak predictor of future returns (and favors past winners).
- Single asset: next step is a correlated multi-asset simulation using Cholesky decomposition.

*Educational project, not investment advice.*
