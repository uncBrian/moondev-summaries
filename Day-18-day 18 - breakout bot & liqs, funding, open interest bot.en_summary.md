# Day 18 day 18   breakout bot & liqs, funding, open interest bot.en

*Summary generated from transcript*

---

# Video Summary: Day 18 - Hyperliquid Breakout Bot & Liqs, Funding, Open Interest Bot

## Overview
This video is a **code review session** (Day 18 of a series) where the presenter shares **20-40 hours of live-streamed development work** on Hyperliquid perpetuals trading bots. Focuses on the **RBI process** (Research → Backtest → Implement) for a **breakout trading strategy** (hourly breakout above daily resistance, ideal for bull markets). Covers:
- **3 backtests** (single-symbol, optimized, multi-symbol) validating the strategy.
- Full **Hyperliquid breakout bot** implementation.
- Data trackers for **liquidations (liqs)**, **funding rates**, and **open interest (OI)** from Binance.
- A **combined liqs/OI/funding bot** using these signals.
Encourages **screenshots/typing code** for learning; full code/recording available in bootcamp. Not financial advice—backtests look solid but unproven live.

## Key Concepts & Technical Details
### Trading Strategies & Algorithms
- **Breakout Strategy**:
  - **Core Logic**: Identify **daily resistance** (highest high over last N daily bars, e.g., recent highs). Enter **long** on **hourly breakout** (current hourly close > daily resistance).
  - Bull market optimized: Simple breakouts perform well in trending regimes; no complex filters needed.
  - **Entry**: Hourly bar breaks daily resistance → adjust leverage/USD size → market order.
  - **Exit**: Via `open_order_deluxe` with built-in **TP/SL** (e.g., 3-6% TP, 8-12% SL from heatmaps).
- **Liqs/OI/Funding Bot Strategy** (Experimental, **not backtested**):
  - **Long Entry Conditions** (all must hold, no position open):
    - Long liqs > **2M USD** in last **30 minutes** (suggests higher threshold; indicates potential reversal).
    - BTC funding rate < **-0.05%** (or tunable threshold; negative = shorts pay longs → bullish).
    - OI < **8B USD** (low leverage interest → room for upside).
  - Uses **ask_bid** for precise pricing; `adjust_leverage_and_usd_size`; `open_order_deluxe`.
- **Data Signals**:
  - **Liquidations**: Track total long/short liqs (e.g., past 4hrs/30min). Large liqs (e.g., $1M-$15M) often act as **pivot points** (e.g., $14M long liq → +1% price spike).
  - **Funding Rates**: Exchange control mechanism (high positive → encourages shorts; low/negative → encourages longs).
  - **Open Interest**: Total leveraged positions (daily/minutely); spikes indicate leverage buildup.

### Technical Implementations & Code Approaches
- **Backtests** (bt_single.py, optimization.py, bt_multi.py):
  - Fetch OHLCV → rename columns → compute daily resistance → simulate hourly breakouts.
  - **Multi-symbol robustness**: Test across assets (e.g., SOL:42%, INJ:23%, NEAR:880%, BTC/ETH baselines).
  - **Optimization**: Grid search TP/SL; **heatmaps** visualize best params (e.g., darker = higher Sharpe; avoids overfitting by picking clusters like 3-6% TP).
  - Returns: 197% (single), 46% (opt), up to 21k% (skeptical—too good).
- **Bots Structure** (main.py + nice_funks.py):
  - Loop: `get_symbols()` → `calculate_resistance()` (daily) → `get_ohlcv()` (hourly) → `check_breakout()` → if true: `get_position()` (skip if open) → `adjust_leverage_and_usd_size()` → `open_order_deluxe()` (market + SL/TP).
  - **nice_funks.py Key Functions**:
    | Function | Purpose | Details |
    |----------|---------|---------|
    | `get_symbols()` | Fetch all Hyperliquid symbols | API call to `/info`. |
    | `get_ohlcv(timeframe='1h')` | Fetch OHLCV | Hyperliquid API; processes to DF. |
    | `process_data_to_df()` | Clean/rename cols (open,high,low,close,volume) | Essential for all bots. |
    | `calculate_resistance(df_daily)` | Daily high pivot | Max high over lookback. |
    | `check_breakout(df_hourly, resistance)` | Hourly close > resistance | Boolean signal. |
    | `adjust_leverage_and_usd_size(leverage, usd_amount, symbol)` | Compute size | Accounts for asset price/leverage (e.g., $100@10x BTC ≠ SOL). |
    | `get_position(symbol)` | Check current position | Hyperliquid API; handles szi, side, etc. |
    | `open_order_deluxe(symbol, side, size, sl_pct, tp_pct)` | Market order + SL/TP | Embeds SL/TP; uses `get_size_decimals()`, `get_price_decimals()`. |
    | `cancel_orders(symbol/all)` | Close orders/positions | Emergency utils. |
    | `fetch_ask_bid(symbol)` | Current mid-price | For precise sizing. |
  - **Data Trackers**:
    - **Funding**: Binance WS (async); symbols like BTCUSDT; store/print rates/colors.
    - **Liqs**: Binance API; aggregate long/short totals (e.g., last 30min); store in CSV/DF.
    - **OI**: Binance API; `fetch_open_interest()` per symbol.
- No explicit math/stats formulas shown, but implied: **Max high** for resistance, **grid opt** for TP/SL (e.g., % returns, Sharpe via heatmaps).

## Development Tips & Best Practices
- **Code Learning**: **Type out code** (don't copy-paste) to memorize/internalize.
- **Modularize**: Central `nice_funks.py` for reusable funcs (e.g., OHLCV processing took "forever").
- **Robustness Testing**: Multi-symbol backtests; heatmaps for param selection (clusters > single optima to fight overfitting).
- **Async for Streams**: Use `asyncio` for WS (funding/liqs).
- **VPN for Geo-Restricts**: Binance WS may need VPN (tested in US/PR).
- **Config Separation**: Private keys in `config.py` (e.g., `HYPERLIQUID_PRIVATE_KEY`).
- **Pitfalls Avoided**:
  - Hyperliquid decimals: Custom `get_size_decimals()`, `get_price_decimals()` (weird tick sizes).
  - Over-optimization: Use heatmaps, not point optima.
  - Live Coding Errors: Fridays for polished reviews.
- **Optimization**: Server deployment (e.g., non-US for Binance); loop efficiency (check positions first).

## Tools & Technologies
- **Platforms/Exchanges**: **Hyperliquid** (perps trading, API for symbols/OHLCV/orders/positions); **Binance** (liqs/OI/funding data via WS/API).
- **Languages/Libraries**: **Python**; implied: `requests`, `websockets`, `asyncio`, `pandas` (DFs), `numpy`? (heatmaps/opt); no explicit others.
- **Data Sources**: Hyperliquid `/info`, `/exchange/candles`; Binance WS (funding), API (liqs/OI).
- **Environments**: Local dev → server deploy; CSV/DF for storage/visuals (e.g., liqs tracker).

## Actionable Insights
1. **Implement Backtest**:
   - `bt_single.py`: Single symbol → opt → multi.
   - Run opt → heatmap → pick TP/SL cluster → test 10+ symbols.
2. **Build Breakout Bot**:
   - `main.py`: Loop symbols → fetch daily/hourly → check breakout → trade if signal + no position.
   - Config: Leverage (e.g., 10x), USD size (e.g., $100), TP/SL % from heatmap.
3. **Setup Trackers** (run separately):
   - Funding: Edit symbols list → `python funding_tracker.py`.
   - Liqs: `python liqs_tracker.py` → outputs CSV for bot.
   - OI: Similar, per-symbol.
4. **Liqs/OI/Funding Bot**:
   - Thresholds: liqs=2e6, funding=-0.0005, oi=8e9 → tune/backtest.
   - Integrate: Run trackers → bot reads CSVs.
5. **Testing**:
   - Backtest first (past performance ≠ future).
   - Paper trade: Monitor signals without orders.
   - Validate: Multi-regime/symbol; heatmap visuals.

## Important Notes & Warnings
- **Risks**: **High leverage** (e.g., 10x); perps = unlimited loss. Backtests (e.g., 197%) **not live guarantees**—e.g., 21k% "too good to be true."
- **Limitations**: Breakout bot bull-biased; liqs/OI/funding strategy **unbacktested/experimental** (e.g., "I don't know the rhyme/reason"). Geo-blocks (VPN). No spoon-fed edges—**customize with your ideas**.
- **Caveats**: Bots for **idea generation**; build your own. Overfitting risk in opts. Large liqs as pivots **observational**, not proven alpha. **Not financial advice**—DYOR, risk only what you can lose.
- **Edge Cases**: Low-volume assets (bad breakouts); high funding extremes; OI spikes (leverage flush); position conflicts (check `get_position()`). Run on server for 24/7.