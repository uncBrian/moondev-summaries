# d11 supply and demand zone bot (hyperliquid) [IFbp pS5ZRs].en

*Summary generated from transcript*

---

# d11 Supply and Demand Zone Bot (Hyperliquid) Video Summary

## Overview
This video demonstrates building a **supply and demand (S&D) zone trading bot** for the **Hyperliquid exchange** using Python. It reuses code from prior bots (e.g., Binger bot) in a `nice_functions.py` file. The bot identifies S&D zones on 5-minute charts, enters **limit orders** near the mean price of demand (buy) or supply (sell) zones based on which zone the current price is closest to. It handles positions, partial fills, PnL targets, SMA filters, and loops every 30 seconds. Emphasis on **educational coding**—write code manually, backtest thoroughly, and customize strategy. **Not for live trading without edge validation**.

## Key Concepts & Technical Details
- **Core Strategy**:
  - Fetch **supply zones** (`sddf_5min_sz`) and **demand zones** (`sddf_5min_dz`) using `supply_demand_zones_hl(symbol, timeframe='5m', lookback_days=1)`.
    - Supply zone: High = max high of bar; Low = min low of bar (resistance area).
    - Demand zone: High = max high; Low = min low (support area).
    - Data from `fetch_ohlcv_2` or `fetch_candle_snapshot` (OHLCV).
    - Output: Pandas DataFrame with columns like `'supply_low'`, `'supply_high'`, `'demand_low'`, `'demand_high'`.
  - **Buy price** = `sd_df_5min_dz.mean()` (mean of demand zone levels).
  - **Sell price** = `sd_df_5min_sz.mean()` (mean of supply zone levels).
  - Current **price** = ask price (`n.ask_bid()` or similar).
  - **Entry logic**: 
    - `diff_to_buy = abs(price - buy_price)`
    - `diff_to_sell = abs(price - sell_price)`
    - If `diff_to_buy < diff_to_sell`: **Buy** limit order at `buy_price`.
    - Else: **Sell** limit order at `sell_price`.
  - **SMA Filter**: Uses `get_latest_sma(symbol, timeframe, sma_window, lookback_days=2)` before entry (prints if valid, skips if None).
    - Fetches candles via `fetch_candle_snapshot(symbol, interval)`.
    - Calculates SMA as rolling mean of closes over window.

- **Position Management**:
  - `get_position(symbol, account)`: Returns dict with `position_size`, `entry_price`, `pnl_pct`, etc.
  - Check `n.pnl_close(account)`: Closes if target profit or max loss hit.
  - **Partial positions**: If `position_size < target_size`, reset `position_size = target_size - current_size`; set `in_position = False` to allow top-up.

- **Order Flow**:
  - Cancel all orders: `n.cancel_all_orders(account)`.
  - Place limit: `n.limit_order(symbol, is_buy=True/False, size=position_size, price=..., reduce_only=False, account)`.
  - No market orders; limit only.

- **Mathematical/Quantitative Methods**:
  - **Zones**: Min/max of OHLC extremes over lookback.
  - **Proximity**: Absolute difference (`abs()`) to decide buy/sell.
  - **SMA**: `df['close'].rolling(window=sma_window).mean().iloc[-1]`.
  - No advanced stats; simple means/quartiles suggested for optimization (e.g., lower quartile instead of mean).

## Development Tips & Best Practices
- **Coding Workflow**:
  - Reuse modular functions from `nice_functions.py` (e.g., `adjust_leverage`, `get_position`, `limit_order`).
  - **Type everything manually**: Builds muscle memory; fingers "understand before you do."
  - Use **f-strings** for dynamic params (e.g., `f"{timeframe}"` in function calls to avoid hardcoding).
  - **Debugging**:
    - Print positions, S&D DataFrames, SMA, prices/diffs.
    - Run without sleep initially (`time.sleep(30)`) to catch errors fast.
    - Handle KeyErrors (e.g., wrong timeframe) by printing upstream data.
  - **Error Resilience**: Loop with try-except; retries on internet/SMA fetch failures.
  - **Modularity**: Keep in one file or `nice_functions.py`; avoid too many files to reduce confusion.
  - **Live Setup**: Comment out initial `bot()` call during debug; enable loop for production.
- **Optimization**:
  - Pass `timeframe` dynamically to S&D/SMA funcs.
  - Backtest drawdown to set leverage (e.g., 3x if DD <10%).
  - Customize means (e.g., quartiles) via backtesting.
- **Pitfalls**:
  - Hardcoded timeframes cause KeyErrors—use f-strings.
  - Small position sizes (<$10 min value on Hyperliquid).
  - Partial positions without reset lead to no new entries.

## Tools & Technologies
- **Platform**: **Hyperliquid** exchange (perp futures, ETH symbol example).
- **Language/Libraries**:
  - Python (std: `time`, `abs`).
  - Pandas (`pd`): DataFrames for zones/SMA (`pd.to_numeric(errors='coerce')`).
  - Custom `n.*` (nice_functions): `account.from_key`, `adjust_leverage`, `get_position`, `pnl_close`, `ask_bid`, `cancel_all_orders`, `limit_order`, `supply_demand_zones_hl`, `get_latest_sma`, `fetch_candle_snapshot`, `fetch_ohlcv_2`.
- **Data Sources**: Hyperliquid API (candles: OHLCV snapshots, 1-5min intervals, 1-2 day lookback).
- **Environment**: Local script; no backtesting framework shown (manual recommended).

## Actionable Insights
1. **Setup**:
   - `account1 = n.account.from_key(..., secret)`
   - `n.adjust_leverage(symbol, leverage=3, account1)`
   - Define `position_size = ...` (e.g., adjust for min $10).

2. **Main Bot Loop** (`def bot()`):
   ```
   positions = n.get_position(symbol, account1)
   if positions:  # Check PnL, partials
       n.pnl_close(account1)
       if partial: position_size -= current_size; in_position = False
   sma = n.get_latest_sma(symbol, '5m', window=..., lookback_days=2)
   if not in_position and sma:
       price = n.ask_bid()[0]  # Ask
       sddf_dz = n.supply_demand_zones_hl(symbol, '5m', 1)['demand']  # pd.to_numeric
       sddf_sz = ...['supply']
       buy_price = float(sddf_dz.mean())
       sell_price = float(sddf_sz.mean())
       diff_buy = abs(price - buy_price)
       diff_sell = abs(price - sell_price)
       n.cancel_all_orders(account1)
       if diff_buy < diff_sell:
           n.limit_order(symbol, True, position_size, buy_price, False, account1)
       else:
           n.limit_order(symbol, False, position_size, sell_price, False, account1)
   ```
3. **Run**: `while True: bot(); time.sleep(30)`

4. **Testing**:
   - Print all vars; fix typing/timeframe mismatches.
   - Backtest strategy variations (mean vs. quartile).
   - Simulate partials, errors.

## Important Notes & Warnings
- **Risks**:
  - **Leverage**: Max 3x; scale to backtest DD (e.g., 10% DD → 3x = 30% loss → liquidation).
  - Exchanges "take money quicker" with leverage.
  - **No proven edge**: Uses "random" means—**backtest your own** (RBI process).
- **Limitations/Caveats**:
  - Fetches fail occasionally (SMA, candles)—handle with `if not None`.
  - Min order value $10; scale `position_size`.
  - 5min timeframe hardcoded example; dynamize for robustness.
  - **Don't run live**: "Turn your account off"; customize strategy or lose money.
- **Edge Cases**:
  - Partial fills: Reset size.
  - No position/SMA: Skip entry.
  - Internet errors: Loop retries.
  - Zone DF empty/KeyError: Print/debug upstream data.