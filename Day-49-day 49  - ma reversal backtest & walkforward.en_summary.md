# Day 49 day 49    ma reversal backtest & walkforward.en

*Summary generated from transcript*

---

# Day 49: MA Reversal Backtest & Walkforward Summary

## Overview
This video presents a **simple moving average (MA) reversal strategy** tested primarily on BTC (10 years of data), with extensions to ETH and Solana. The creator experimented with a twist on basic SMA crossovers, achieving impressive backtest results (e.g., 192,000% return vs. 29,000% buy-and-hold). Emphasis is on **backtesting, optimization, in-sample/out-of-sample testing, and walk-forward analysis** to assess robustness. Code is shared on GitHub ("2x MA reversal") for unoptimized and optimized versions. The video walks through data fetching, strategy logic, backtest implementation, and robustness tests, warning against overfitting while encouraging experimentation.

## Key Concepts & Technical Details
- **Core Strategy: 2x SMA Reversal**
  - **Indicators**: Fast SMA (20-period), Slow SMA (40-period).
  - **Entry Rules**:
    - **Long**: Price above **both** SMAs.
    - **Short**: Price crosses **above fast SMA (20)** but **below slow SMA (40)** (reversal twist vs. standard crossover).
  - **Exits**: Fixed take-profit (TP) and stop-loss (SL) at **10%** (default/unoptimized). Optimized versions yield better results.
  - **Position Sizing**: No leverage mentioned; fixed or compounding bankroll in walk-forward tests.

- **Backtest Performance (Unoptimized on BTC, 10 years)**:
  | Metric          | Value          |
  |-----------------|----------------|
  | Total Return    | **192,000%**  |
  | Buy & Hold      | **29,000%**   |
  | Sharpe Ratio    | Decent (<1 preferred >1) |
  | Sortino Ratio   | Good (suits crypto; ignores upside volatility) |
  | Max Drawdown    | **-63%**      |
  | Profit Factor   | **2.0**       |
  | Expectancy      | **3.9**       |
  | Trades          | ~1,000 (optimized) |

  - Optimized: Even higher returns (unreadable scale), but flagged as suspicious.
  - Better on ETH/Solana (brief tests).

- **Robustness Testing**:
  - **In-Sample/Out-of-Sample**: Split data **70%/30%** chronologically.
  - **Walk-Forward Analysis**:
    - **Window**: ~3 months (train/optimize, then trade forward).
    - **Optimization**: Brute-force **grid search** on parameters (e.g., MA lengths, TP/SL).
    - **Variants**:
      - **Non-Compounding**: Reset bankroll to **$1M** per window.
      - **Compounding**: Carry forward equity (e.g., $1M → $1.5M scales position size proportionally).
    - Equity curves: Upward trend on BTC; compounding version highlighted as "pretty good."

- **Mathematical/Statistical Concepts**:
  - Standard SMA calculation (implied via code).
  - **P&L Curve**: Plotted for visual inspection.
  - **Metrics Calculation**: Custom prints (Sharpe, Sortino, DD, Profit Factor, Expectancy).
  - Grid search for hyperparameter optimization (MA periods, TP/SL %).

## Development Tips & Best Practices
- **Coding Tips**:
  - Rename DataFrame columns (e.g., lowercase to match strategy logic).
  - Loop API calls to append data chunks (bypass rate limits for "unlimited free data").
  - Use `try/except` for API failures.
  - Print stats/P&L before/after optimization for comparison.
  - Save artifacts (figures, equity curves) to folders post-walk-forward.

- **Best Practices**:
  - Start simple: Complex strategies ≠ better performance.
  - Test unoptimized first—if good, invest more time.
  - Always compare vs. buy-and-hold (at end, not mid-period).
  - Chronological splits for realistic OOS testing.
  - Brute-force grid search in walk-forward loops for robustness.

- **Common Pitfalls**:
  - **Overfitting**: Optimization yields "crazy" results; stick to unoptimized code.
  - Column naming mismatches (e.g., case sensitivity).
  - Selection bias: Tested top volume symbols (BTC/ETH/SOL); avoid cherry-picking.
  - API changes: Coinbase updated access—use signed requests with timestamps.

- **Optimization Techniques**:
  - Grid search on MA lengths (e.g., 20/40), TP/SL.
  - Walk-forward with train/trade windows to simulate real deployment.

## Tools & Technologies
- **Languages/Frameworks**: **Python** (core); custom backtest scripts (not Backtrader/VectorBT explicitly, but pandas-like DataFrames).
- **Libraries** (Inferred/mentioned):
  - Pandas (DataFrames, column renaming, splits).
  - Matplotlib/Plotly (P&L/equity curves).
  - `requests`, `hmac`/`hashlib` (API signing).
  - `dotenv` (`.env` for API keys/secrets).
- **Data Sources/APIs**:
  - **Coinbase Pro API**: Historical candles (OHLCV).
    - Endpoint: `exchange/get_historical_data`.
    - Granularity: Timeframe → seconds conversion (e.g., '1D' → 86400s).
    - Looping: Calculate time ranges, append until full period (e.g., 10 years BTC).
- **Development Environment**: Jupyter/IPython (zooming code, live demos); GitHub repo ("2x MA reversal").
- **Files Referenced**:
  - Data fetcher (looping Coinbase).
  - Data splitter (70/30).
  - Backtest (strategy + optimize).
  - Walk-forward (non-compound/compound).

## Actionable Insights
1. **Fetch Data**:
   - Load Coinbase API key/secret from `.env`.
   - Sign requests: Timestamp + payload → HMAC-SHA256.
   - Loop: `while start_time < end_time`, fetch chunks, append to DF.

2. **Split Data**:
   ```python
   split_idx = int(len(df) * 0.7)
   in_sample = df.iloc[:split_idx]
   out_sample = df.iloc[split_idx:]
   ```

3. **Implement Strategy**:
   - Compute SMAs: `df['sma20'] = df['close'].rolling(20).mean()`
   - Signals:
     ```python
     long = (close > sma20) & (close > sma40)
     short = (close > sma20) & (close <= sma40)  # Crossover fast but not slow
     ```
   - Simulate trades with TP=0.10, SL=-0.10.

4. **Run Backtest**:
   - Load data path (e.g., 100 weeks).
   - Print stats, plot P&L, then optimize.

5. **Walk-Forward Setup**:
   - Define windows: `train_start, train_end, trade_end`.
   - Grid search per window.
   - Compound: `bankroll = previous_bankroll * (1 + return)`
   - Plot/save equity.

6. **Test Configurations**:
   - Defaults: MA=20/40, TP/SL=10%.
   - Multi-asset: BTC-USD, ETH-USD, SOL-USD.

## Important Notes & Warnings
- **Risks**: High **max DD (-63%)**—use **small position sizes** if live trading.
- **Limitations/Caveats**:
  - Results "too good to be true"—skeptical even after tests.
  - Crypto-specific (upward bias in BTC); test broadly.
  - No leverage, but still volatile.
  - Overoptimization leads to curve-fitting.
- **Edge Cases**:
  - Short history for newer assets (e.g., Solana <10 years).
  - API rate limits/throttling—loop carefully.
  - Upward markets inflate long bias; reversal shorts may fail in bull runs.
- **Philosophy**: "Rest at the end"—keep iterating; simple > complex; build confidence via multiple tests (in/OOS, walk-forward). No guarantees—past performance ≠ future.