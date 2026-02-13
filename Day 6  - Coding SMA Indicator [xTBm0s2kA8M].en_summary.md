# Day 6    Coding SMA Indicator [xTBm0s2kA8M].en

*Summary generated from transcript*

---

# Day 6: Coding SMA Indicator [xTBm0s2kA8M].en - Video Summary

## 1. Overview
This video (Day 6 of an algorithmic trading bootcamp) demonstrates how to code a **Simple Moving Average (SMA)** indicator in Python. The presenter copies code from a pre-existing "risk file" and builds a reusable function that fetches OHLCV data, computes the SMA on closing prices, and adds bonus features like basic buy/sell signals, support/resistance levels, and current bid/ask prices. The focus is on practical implementation using pandas DataFrames, with strong emphasis on mastering pandas for algo trading. Example uses **15-minute timeframe**, **100-bar limit**, and **20-period SMA**. Code is promised in the video description. Output displays a DataFrame with computed columns for analysis.

## 2. Key Concepts & Technical Details
- **Simple Moving Average (SMA)**:
  - Definition: Average (mean) of the last **N closing prices** (e.g., N=20 bars).
  - Formula/Implementation: `df['SMA'] = df['close'].rolling(sma_period).mean()`
    - `rolling(sma_period)`: Window of last N bars.
    - `.mean()`: Arithmetic mean of closes in the window.
    - First **(sma_period - 1)** values are **NaN** (insufficient data for full window).
  - Dynamic column naming: Uses f-string (e.g., `df[f'SMA_{sma}']`) for flexibility based on input `sma` parameter. Could simplify to static like `df['SMA_20']`.

- **Trading Strategies/Signals (Bonus/Illustrative)**:
  - **Buy/Sell Signal**: Basic crossover logic using **current bid** vs. SMA.
    - If `SMA > bid`: Signal = **'sell'**.
    - If `bid > SMA`: Signal = **'buy'**.
    - Implemented via `df.loc` for conditional assignment:
      ```
      df.loc[df['SMA'] > bid, 'signal'] = 'sell'
      df.loc[bid > df['SMA'], 'signal'] = 'buy'
      ```
    - **Not production-ready**: Described as "not the crème de la crème" but a personal quick-check tool.
  - **Support/Resistance**:
    - **Support**: `df['close'].tail(2).min()` (minimum of last 2 closes).
    - **Resistance**: `df['close'].tail(2).max()` (maximum of last 2 closes).
    - Tail length (e.g., 2) is arbitrary; could use `.tail(1)` for latest close. Used in algos for dynamic levels.

- **Data Flow**:
  1. Fetch OHLCV bars.
  2. Build DataFrame.
  3. Compute SMA.
  4. Fetch current bid/ask.
  5. Add signal column.
  6. Compute support/resistance.
  7. Print/display DataFrame.

## 3. Development Tips & Best Practices
- **Coding Tips/Tricks**:
  - Use **f-strings** for dynamic column names (e.g., `f'SMA_{sma}'`) to make functions reusable.
  - Leverage `df.loc[condition, 'column'] = value` for efficient vectorized conditional assignments (faster than loops).
  - Convert timestamps early: `pd.to_datetime(df['timestamp'], unit='ms')` for human-readable dates (assumes millisecond Unix timestamps from API).
  - Start simple, then add bonuses: Core SMA first, then signals/support/resistance.

- **Best Practices**:
  - Build modular functions with defaults (e.g., `timeframe='15m'`, `limit=100`, `sma=20`) for easy testing.
  - Print debug info (e.g., `"printing indicators"`) to track execution.
  - Treat pandas DataFrames as "Excel for code": Stack multiple indicators (SMA, VWAP, etc.) in one DF for analysis.

- **Common Pitfalls to Avoid**:
  - NaN values in early SMA rows—handle by slicing (e.g., `df.dropna()`) or ignoring in logic.
  - Screen truncation in terminals: Rerun with wider display for full DataFrame preview.
  - Over-relying on basic signals: These are illustrative; not robust strategies.

- **Optimization Techniques**:
  - Pandas vectorization (rolling/mean/loc) is inherently efficient—no manual loops needed.
  - Limit data fetches (e.g., 100 bars) to avoid API rate limits/heavy computation.

## 4. Tools & Technologies
- **Libraries**:
  - **pandas**: Core for DataFrames, rolling windows, datetime conversion, loc indexing. Heavily emphasized—"spend an hour a day learning it"; "huge library but most important for algo trading".
- **APIs/Data Sources**:
  - **fex** (likely FTX, forex API like OANDA, or ccxt wrapper): `fetch_ohlcv(symbol, timeframe, limit)` for historical bars; implied `fetch_ticker` for current bid/ask.
- **Development Environment**:
  - Python (Jupyter/IPython shell shown for interactive testing/printing).
  - No IDE specified; focuses on console output.

## 5. Actionable Insights
- **Specific Steps to Implement**:
  1. Define function: `def indicators(symbol, timeframe='15m', limit=100, sma=20):`
  2. Fetch data: `ohlcv = fex.fetch_ohlcv(symbol, timeframe, limit=limit)`
  3. Create DF: `df = pd.DataFrame(ohlcv, columns=['timestamp', 'open', 'high', 'low', 'close', 'volume'])`
  4. Format time: `df['timestamp'] = pd.to_datetime(df['timestamp'], unit='ms')`
  5. Compute SMA: `df[f'SMA_{sma}'] = df['close'].rolling(sma).mean()`
  6. Get bid/ask: From API ticker (not shown in detail).
  7. Add signals: Use `df.loc` as above.
  8. Compute S/R: `support = df['close'].tail(2).min(); resistance = df['close'].tail(2).max()`
  9. Return/print `df`.

- **Configuration Details/Parameters**:
  | Parameter   | Default | Example    | Description                  |
  |-------------|---------|------------|------------------------------|
  | `timeframe` | '15m'  | '15m'     | Chart interval (e.g., 1m, 1h)|
  | `limit`     | 100    | 100       | Number of historical bars   |
  | `sma`       | 20     | 20        | SMA period (bars)           |

- **Testing/Validation**:
  - Call with defaults: `indicators('SYMBOL')`—verifies full pipeline.
  - Inspect output: Columns include `timestamp`, `o`, `h`, `l`, `c`, `v`, `SMA_20`, `signal`, support/resistance.
  - Check NaNs in first 19 rows for 20-period SMA.

## 6. Important Notes & Warnings
- **Risk Considerations**: No explicit trading risks discussed (educational focus). Basic signals are simplistic and **not recommended for live trading** without backtesting/risk management.
- **Limitations/Caveats**:
  - SMA lags price (inherent to moving averages).
  - Signals use **current bid** vs. historical SMA—may not align temporally; for real algos, compare price to SMA at each bar.
  - Support/resistance based on tiny sample (last 2 bars)—fragile; expand for robustness.
  - API-dependent: Assumes "fex" availability; handle errors/rate limits.
- **Edge Cases**:
  - **Low data**: If `limit < sma`, all SMA=NaN.
  - **Flat markets**: Bid ≈ SMA → no signal (NaN or None).
  - **Non-forex symbols**: Adjust for crypto/stock APIs if needed.
- **General Advice**: Master pandas fundamentals immediately—"if I had this earlier, I'd be further along." Use for stacking indicators (e.g., future VWAP videos). Bootcamp accelerates success; code from prior "risk file."