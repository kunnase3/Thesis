# Sparse Index Tracking of the OMXH25

Code for the bachelor's thesis *Sparse Portfolio Optimization; Index Tracking of the OMXH25* (Erin Kunnaspuro, Aalto University, 2026).
Compares full tracking, two-step methods and IRL1 in tracking the OMXH25 index with few stocks.

# Usage
    pip install -r requirements.txt
    jupyter notebook omxh25.ipynb
The script downloads daily prices from Yahoo Finance, runs the rolling backtest
(lookback 504 days, rebalancing every 126 days) and saves tables (CSV) and figures (PDF)
to `omxh25_results/`.

# Settings
Set at the top of the script: `K` (number of stocks, default 5), `LAMBDA_VAL` (penalty of IRL1,
calibrated if `None`), `EVAL_START` (start of the sub-period evaluation) and `OUT` (output folder).

# Notes
The stock universe is the current OMXH25 constituents.
