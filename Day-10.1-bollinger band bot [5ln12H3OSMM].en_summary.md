# d10 bollinger band bot [5ln12H3OSMM].en

*Summary generated from transcript*

---

# d10 Bollinger Band Bot on Hyperliquid - Comprehensive Summary

## 1. Overview
This educational video demonstrates building a **Bollinger Band bot** (despite initial mention of "SDZ bot.py" for supply/demand zones; actual implementation is Bollinger Bands) on **Hyperliquid exchange**. It assumes prior setup of CCXT bots and focuses on Hyperliquid's unified API for easy adaptation. The bot uses **pandas_ta** for Bollinger Bands calculation, places **passive limit orders** on the 11th bid/ask when bands are "tight," and includes risk controls like max positions (1), low leverage, and kill switches. Emphasis is on modularity via a `nice_funks.py` module for reusability across bots/exchanges. **Not intended for live trading without backtesting**—demo shows structure for custom strategies.

## 2. Key Concepts & Technical Details
### Trading Strategy
- **Core Signal**: Bollinger Bands (BB) on 15m timeframe.
  - Enters **both long and short passively** (limit orders at 11th bid/ask) **only if BB are "tight"** (low volatility, bands close together).
  - No entry if bands are "wide" (high volatility); instead, cancels orders and closes all positions.
- **Position Management**:
  - Max 1 position/symbol.
  - If in position: Cancel open orders, check P&L for close (max loss -10%).
  - Target: Arbitrary 5% (configurable).
- **Order Placement**:
  - Uses 95% of account balance, divided by 2 for dual-sided entries (long/short).
  - **Limit orders** at **11th bid (buy)** and **11th ask (sell)** from L2 orderbook snapshot (avoids top-of-book slippage).
- **Risk Controls**:
  - Kill switch if positions exceed max (closes all).
  - Max loss check per loop.
  - Low leverage (e.g., 2-3x).

### Mathematical/Statistical Concepts
- **Bollinger Bands** (via `pandas_ta.bbands`):
  - Standard: 20-period SMA, 2 std devs.
  - Calculates upper/lower bands, width (upper - lower), and type ("tight" if width < threshold, "wide" otherwise).
  - Custom thresholds for "tight/wide" classification (added in `calculate_bollinger_bands_DF`).
- **Position Sizing**:
  ```
  size = (account_value * 0.95 / price) * leverage
  position_size = round(size, appropriate decimals)
  final_size = position_size / 2  # For dual long/short
  ```
- **Data Fetching**:
  - OHLCV snapshot: End time = now, start = now - lookback_days (e.g., 1 day).
  - L2: 11th level bid/ask for entry prices.
- **P&L Check**: Monitors unrealized P&L; closes if max loss hit.

### Code Structure (Key Functions from `nice_funks.py`)
- `get_position_and_max_positions(symbol, account, max_positions=1)`: Fetches positions; if len(positions) > max_positions, triggers kill switch (closes all).
- `adjust_leverage_size_signal(leverage)`: Sets leverage, computes size (95% balance), returns (leverage, size).
- `ask_bid(symbol)`: Returns L2 snapshot [[bids], [asks]].
- `get_ohlcv_2(symbol, timeframe, lookback_days)`: Fetches candles using `timedelta`; converts to DF with lowercase columns + support/resistance.
- `process_data_to_df(snapshot_data)`: Parses OHLCV to pandas DF.
- `calculate_bollinger_bands_DF(df)`: Computes BB via `ta.bbands`; adds tight/wide flags.
- `calculate_bollinger_bands(df)`: Returns BB type ('tight'/'wide').
- `limit_order(symbol, is_buy, size, price, reduce_only=False, account)`: Places limit order.
- `cancel_all_orders(account)`: Cancels all open orders.
- `close_all_positions(account)`: Cancels orders + kills non-zero positions.
- Main loop: Every 30s, fetch data → signal → enter/exit.

## 3. Development Tips & Best Practices
- **Modularity**: Build reusable `nice_funks.py` (import as `n`); functions stack (e.g., position checks → kill switch).
- **Risk-First Coding**:
  - Always check `if in position` before new entries.
  - Use subaccounts: Fund with max risk amount (e.g., $1k/account) for isolation.
  - Max positions=1 prevents over-exposure during absences.
- **Efficiency**:
  - Copy-paste prior code; focus on strategy research/backtesting (bot-building is "Lego").
  - Typing code manually aids learning (even if unclear initially).
  - Optimize later (no speed competition needed for this style).
- **Debugging**:
  - Print positions, ask/bid11, BB type for visualization.
  - Exception handling: `while True: try: schedule... except: print("Internet lost, retrying")`.
- **Common Pitfalls**:
  - Hyperliquid candle fetching tricky → use `timedelta` for start/end times.
  - Leverage adjustment loops programmatically.
  - Don't hardcode secrets; use env vars.
- **Learning Hacks**: Use ChatGPT for "5 analogies + 5 code examples" on confusing parts; repetition builds intuition.

## 4. Tools & Technologies
- **Exchange**: **Hyperliquid** (unified API; direct, not CCXT—praised for CCXT versatility elsewhere).
- **Language/Env**: Python (e.g., TFlow interpreter with installs).
- **Libraries**:
  - `pandas_ta as ta`: BB calculation (`ta.bbands(df['close'], length=20, std=2)`).
  - `pandas`: DataFrames.
  - `schedule`: `schedule.every(30).seconds.do(bot)`.
  - `datetime`: `from datetime import datetime, timedelta`.
- **Custom Module**: `nice_funks.py` (core toolkit; import `import nice_funks as n`).
- **Data**: Hyperliquid OHLCV/L2 snapshots; no external APIs mentioned.
- **Dev Workflow**: VS Code-like (go-to-definition); members-only code help Discord.

## 5. Actionable Insights
### Config Parameters
```
symbol = 'BTC'  # Arbitrary
timeframe = '15m'
sma_window = 20
lookback_days = 1
size = 1  # Initial?
max_loss = -10  # %
leverage = 2  # Or 3; low for safety
max_positions = 1
target = 5  # %
```

### Implementation Steps
1. Copy imports/setup from prior bots (account from private key/secret).
2. Define globals + `def bot():`.
3. `positions1 = n.get_position_and_max_positions(symbol, account1, max_positions)`
4. `leverage, position_size = n.adjust_leverage_size_signal(leverage); position_size /= 2`
5. If in position: Cancel orders, P&L check.
6. `l2_data = n.ask_bid(symbol); bid11 = float(l2_data[0][10]); ask11 = float(l2_data[1][10])`
7. `snapshot_data = n.get_ohlcv_2(symbol, timeframe, lookback_days)`
8. `bb_df = n.process_data_to_df(snapshot_data); bbdf = n.calculate_bollinger_bands_DF(bb_df)`
9. `bb_type = n.calculate_bollinger_bands(bb_df)`
10. If not in pos and `bb_type == 'tight'`: Cancel orders → `n.limit_order(symbol, True, position_size, bid11, False, account1)` + sell at ask11.
11. Else if wide: Cancel → `n.close_all_positions(account1)`
12. Run: `schedule.every(30).seconds.do(bot); while True: schedule.run_pending(); time.sleep(1)`

### Testing
- Dry-run prints (no real orders).
- Backtest BB logic + edges first.
- Scale: Small size → 30 days live → ramp up.

## 6. Important Notes & Warnings
- **Do NOT run live**: "Not profitable"; tweak/backtest your edge (e.g., combine with supply/demand).
- **Risks**: High leverage/volatility; use subaccounts, low lev (2x), max 1 pos. No FTX 2.0 guarantee—versatile code for quick exchange switches.
- **Limitations**: Arbitrary params (15m/20-SMA/1-day); not optimized for speed. Hyperliquid-specific (adapt for CCXT).
- **Edge Cases**: Internet/power loss (handled by retry); >max positions auto-kills; dual orders risk overfill if one side hits first.
- **Philosophy**: Research/backtest → implement → scale slowly. Use AI/Discord for gaps. Builds to full toolkit for any strategy/exchange.