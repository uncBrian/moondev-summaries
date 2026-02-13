# Day 12    Coding Trading Bot #3 ENGULFING [kYbCFkX8tOk].en

*Summary generated from transcript*

---

# Day 12: Coding Trading Bot #3 - ENGULFING Candle Strategy

## Overview
This video (Day 12 in a trading bot coding series) demonstrates building a concise **91-line trading bot** implementing an **engulfing candle strategy**. It emphasizes code **reuse via modular "Lego blocks"** from a custom `nice_functions` file, contrasting with prior bots (Bot #1: 500 lines; Bot #2: 164 lines). The bot is more advanced yet shorter due to imported utilities. Focus is on **bullish/bearish engulfing patterns** combined with **SMA filters** for entry signals. Philosophy: Don't copy-paste; use as building blocks for custom strategies, backtesting, and live trading. Ends with Kobe Bryant motivation on compounding daily coding efforts and teases backtesting with Backtrader.

## Key Concepts & Technical Details
- **Engulfing Candle Strategy**:
  - **Definition**: A "bigger candle" where the current bar **fully engulfs** the prior bar (next bar closes higher/lower than the previous bar's range).
    - **Bullish Engulfing**: Current candle's body fully covers previous candle's body (after imports/data fetch).
    - **Bearish Engulfing** ("the other way, the short side"): Symmetric for downside.
  - Combined with **trend filter**: Entry only if current `bid` > `last_close` **and** `bid` > **SMA (likely 20-period and/or 15-period)** (transcript: "SMA 2015" – probable reference to SMA20/SMA15 crossover or dual SMAs).
  - **Entry Logic** (Long example):
    - If condition met: Print signal, **cancel all open orders**, refresh `ask/bid`.
    - Place **limit buy order** at `bid * 0.9998` (0.02% below bid for slippage/aggression).
  - Symmetric short-side logic implied.
- **P&L Management**:
  - `p&l_close()`: Checks if profit targets or stop-loss hit; closes positions if needed.
- **Data Handling**:
  - Fetch **OHLCV DataFrame (DF)** via `n.df()` (modular shortcut).
  - `last_close`: Most recent closing price.
  - `open_positions()`: Retrieves current positions.
- **No explicit formulas**, but engulfing typically checks:
  - Bullish: `prev_low > curr_low` and `prev_high < curr_high` (or body-focused: `prev_close < prev_open` and `curr_close > curr_open` with curr body engulfing prev).
  - Implementation hidden in code (imported data required prior).
- **Loop**: `time.sleep()` for continuous monitoring.

## Development Tips & Best Practices
- **Modular Code Reuse**:
  - Import `nice_functions as n` (custom file aggregating all prior video functions: `n.df()`, `n.get_ask_bid()`, `n.open_positions()`, etc.).
  - Reduces 1000+ lines to **91 lines**; **reuse > rewrite**.
- **Progression Teaching**:
  - Bot #1: Verbose (every function inline).
  - Bot #2: Shorter intro to modularity.
  - Bot #3: Advanced strategy, ultra-concise via imports.
- **Dynamic Parameters**:
  - Adjust slippage (`0.9998` vs. `0.999` or `0.1% lower`); **never hardcode blindly** – market conditions change.
- **Pitfalls to Avoid**:
  - Don't copy-paste bots live; **always tweak/backtest**.
  - Over-reliance on fixed strategies (author's "winning strategies are always changing").
- **Optimization**:
  - Build **personal library** (`nice_functions`): Add your functions daily.
  - Compound efforts: Each day's 4 hours builds on prior code (Kobe analogy: Yesterday's work doubles today's impact).
- **Coding Mindset**: "Method behind the madness" – Start verbose, modularize for scalability.

## Tools & Technologies
- **Core Libraries** (implied from series):
  - `ccxt`: Exchange connection (e.g., Binance/crypto spot).
  - `pandas`: DataFrames (`DF`).
  - `numpy`/`pandas_ta` or `ta-lib`: SMA calculation.
  - `time`: `time.sleep()` for bot loop.
- **Custom**:
  - `nice_functions.py` (as `n`): Wrapper for DF fetch, ask/bid, positions, P&L checks.
- **Backtesting** (teased):
  - **Backtrader**: Author's tool for strategy validation (next video).
- **Environment**: Python scripting; live trading on crypto exchange.

## Actionable Insights
- **Bot Skeleton** (91-line structure):
  1. `import nice_functions as n`
  2. Connect to exchange, store in vars.
  3. `p&l_close()` (check targets/stop-loss).
  4. `df = n.df()`; print(df).
  5. `ask, bid = n.get_ask_bid()`
  6. `positions = n.open_positions()`
  7. Compute **SMA** (e.g., `sma20 = df['close'].rolling(20).mean()`; similar for 15?).
  8. `last_close = df['close'].iloc[-1]`
  9. **Long Signal**: `if bid > last_close and bid > sma20 (and > sma15?):`
     - Print("bid is bigger than SMA 2015")
     - `cancel_all_orders()`
     - Refresh ask/bid.
     - Buy limit: `place_order(side='buy', price=bid*0.9998)`
  10. **Short Signal**: Symmetric (engulfing short).
  11. `time.sleep(X)` (loop delay).
- **Parameters**:
  - Slippage: `0.9998` (tune per volatility).
  - SMA Periods: 20 & 15 (inferred).
- **Testing**:
  - **Backtest first** (Backtrader incoming).
  - Run dry/paper mode before live.
- **Customization Steps**:
  1. Download code (promise to modify).
  2. Build `nice_functions` from prior videos.
  3. Add engulfing detector (e.g., `def is_bullish_engulfing(df): ...`).
  4. Backtest variations.

## Important Notes & Warnings
- **Risks**:
  - **Your responsibility**: Live trading losses are on you.
  - No guarantees; strategies evolve (don't chase "winning" bots).
- **Limitations/Caveats**:
  - Crypto spot trading (high volatility; slippage critical).
  - Relies on real-time data quality; lags/liquidity issues unaddressed.
  - Engulfing alone simplistic; **must combine with filters** (SMA here).
- **Edge Cases**:
  - Frequent order cancels (if signals spam).
  - Ranging markets (false engulfings).
  - **Don't run live without backtests/tweaks** – author insists.
- **Ethical**: Learn/build, don't plagiarize code. Focus on **daily compounding** for mastery.