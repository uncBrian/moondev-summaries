# d12 vwap trading bot [J6QOhsI KtY].en

*Summary generated from transcript*

---

# d12 vwap trading bot [J6QOhsI KtY].en - Comprehensive Summary

## 1. Overview
This video tutorial builds a **VWAP (Volume Weighted Average Price) trading bot** for **Hyperliquid** (perp trading), extending previous bots in a series. It emphasizes modularity using a `nice_functions.py` file for reusable code (e.g., positions, orders, indicators). The bot implements a **simple probabilistic quoting strategy** biased 70% long / 30% short based on price vs. 15-minute VWAP, placing **passive limit orders** at the **11th bid/ask level** from L2 orderbook data. Designed as an educational example for building custom edges, not a plug-and-play profitable strategy. Runs in a loop with risk controls like max positions and order cancellation. Prepares viewers for backtesting focus in future videos, following the **RBI system** (Research → Backtest → Implement).

## 2. Key Concepts & Technical Details
### Trading Strategies & Algorithms
- **Core Strategy**: Mean-reversion around VWAP.
  - Fetch **latest_vwap** from **15-minute OHLCV data**.
  - **Long bias (70% probability)**: If `price (ask11 or bid11) > latest_vwap`, go long (prints "price above VWAP").
  - **Short fallback (30% probability)**: Else, go short (prints "price below VWAP").
  - Uses `random.random() <= 0.7` for long bias; `random.random() <= 0.3` for short to add slight randomness/unbias.
- **Quoting Approach**: **Passive limit orders** at L2 depths (not market orders).
  - Long: Buy limit at **bid11** (11th bid level).
  - Short: Sell limit at **ask11** (11th ask level).
- **Position Management**:
  - Check if in position via `get_positions_check_max_positions(symbol, account, max_positions)`.
  - Returns dict: `{num_positions, long_pnl, entry_price, position_symbol, my_position_size, in_position}`.
  - Only enter if `not in_position`.
- **Risk Controls**:
  - Max positions limit.
  - Cancel all orders before new entry to avoid floating orders skewing size/PnL.
  - Close position if PnL check triggers (code snippet shown but not fully detailed here).

### Technical Implementations & Code Approaches
- **Bot Structure** (`vwap.py`):
  ```python
  # Imports (from previous bots + random)
  import random  # For probabilistic signals

  # Config
  symbol = "LINK"  # Example; flexible
  timeframe = "1m"  # Lower TFs harder vs. big players
  size_target = random_value  # Arbitrary
  leverage = adjust_leverage(symbol)  # Dynamic
  max_positions = X  # Risk param

  # Setup
  account = get_account("account1")
  positions = get_positions_check_max_positions(symbol, account, max_positions)
  lev, position_size = get_info(symbol)  # 95% account hardcoded; customizable

  if in_position: close_after_cancel_all(symbol, account)  # PnL-based exit

  # Market Data
  l2_data = n.ask_bid(symbol)  # Full L2 orderbook (free on Hyperliquid/crypto)
  bid11 = float(l2_data['bids'][10][0])  # 11th bid (0-indexed)
  ask11 = float(l2_data['asks'][10][0])  # 11th ask

  # VWAP Calc (via nice_functions.py)
  latest_vwap = n.calculate_vwap(symbol, position=1)  # Returns scalar latest value from DF

  # Signal Logic
  random_chance = random.random()
  if random_chance <= 0.7:
      going_long = (ask11 > latest_vwap)  # Or bid11; prints status
  else:
      going_long = (bid11 < latest_vwap)

  # Entry Logic
  if not positions['in_position'] and going_long:
      cancel_all_orders(symbol)
      n.limit_order(symbol, True, position_size, bid11, False, account)  # Buy limit
      print(f"Placed buy at bid11")
  elif not positions['in_position'] and not going_long:
      cancel_all_orders(symbol)
      n.limit_order(symbol, False, position_size, ask11, False, account)  # Sell limit
      print(f"Placed sell at ask11")
  else:
      print("In position; skipping")

  # Loop
  while True:
      bot_run()  # Above logic
      time.sleep(10)
  ```
- **VWAP Calculation** (`nice_functions.py` → `calculate_vwap(symbol, position=1)`):
  ```python
  def calculate_vwap(symbol):
      snapshot_data = n.fetch_snapshot_data(symbol, "15m")  # 15m VWAP; customizable
      df = vwap_process_data(snapshot_data)  # Datetime parse, OHLC numeric, dropna, sort
      df.ta.vwap(append=True)  # pandas_ta.vwap() on DF
      return df if position is None else df['VWAP'].iloc[-1]  # Full DF or latest scalar
  ```
  - `vwap_process_data`: Converts to human-readable datetime, `pd.to_numeric()` on OHLCV, `dropna()`, `sort_values('timestamp')`.

### Mathematical/Statistical Concepts
- **VWAP**: `ta.vwap(high, low, close, volume)` – Volume-weighted avg price over period.
- **Probabilistic Bias**: `random.random() <= threshold` for directional bias (70/30 split).
- No advanced stats; simple threshold comparison (`price >/< VWAP`).

## 3. Development Tips & Best Practices
- **Coding Tips**:
  - **Type code manually** – "Fingers learn before you do."
  - Reuse `nice_functions.py` for DRY (Don't Repeat Yourself): positions, orders, indicators → bots get "quicker."
  - Print everything: positions, VWAP, signals, orders for debugging.
  - Copy-paste carefully (e.g., flip `True/False` for buy/sell, bid/ask).
- **Best Practices**:
  - **Always cancel_all_orders()** before new entries – Prevents floating orders from prior bots/hand-trades skewing positions.
  - Dynamic leverage/position sizing (95% account default; customize per strategy).
  - Use **L2 full orderbook** for passive quoting (crypto advantage vs. stocks).
  - Avoid 1st bid/ask; use deeper levels (e.g., 11th) to be passive.
- **Common Pitfalls**:
  - Floating orders → oversized positions on restart.
  - Hardcoding sizes/leverage – Make configurable.
  - Lower timeframes (e.g., 1m) compete with "bigger players."
  - Random signals without **your own edge** → Not profitable long-term.
- **Optimization**:
  - Pandas_ta for live (vs. TA-Lib for backtest) – Integrates seamlessly with DataFrames.
  - Exception handling: `try/except` → sleep 30s on errors (e.g., internet).

## 4. Tools & Technologies
- **Libraries**:
  - `ccxt` – Universal exchange connector (shown in prior bots; adaptable here).
  - `pandas`, `pandas_ta` – Data processing & VWAP calc (preferred for live; "CSV for data scientists").
  - `random` – Probabilistic signals.
  - Custom `nice_functions.py` – Centralized utils (fetch_data, limit_order, etc.).
- **Platforms/APIs**:
  - **Hyperliquid** – Direct API (via docs; L2 free). Example: `n.ask_bid(symbol)`, `limit_order`.
  - CCXT for any exchange (e.g., Binance, Bybit, Coinbase).
- **Development**:
  - Python scripts.
  - No specific IDE mentioned; assumes Jupyter-like typing.

## 5. Actionable Insights
- **Implementation Steps**:
  1. Copy prior bot skeleton + add VWAP func to `nice_functions.py`.
  2. Set params: symbol, TF=1m/15m, max_pos, lev.
  3. Fetch L2 → bid11/ask11.
  4. Calc VWAP(15m) → compare price.
  5. Probabilistic signal → conditional limit_order at depth 11.
  6. Loop: `while True: bot_run(); sleep(10)`.
- **Configuration**:
  | Param | Default/Example | Notes |
  |-------|-----------------|-------|
  | `position_size` | 95% account | Hardcoded; customize in `get_info()`. |
  | Long bias | 0.7 | `random.random() <= 0.7`. |
  | VWAP TF | 15m | Change in `fetch_snapshot_data`. |
  | Order depth | 11th | `l2_data['bids'][10][0]`. |
- **Testing**:
  - Print all vars/states.
  - Run dry (no real orders) first.
  - Fix errors iteratively (video shows live run).

## 6. Important Notes & Warnings
- **Risk Considerations**:
  - **High leverage** → Customize; 95% account aggressive.
  - Floating orders can **explode position sizes** – Always cancel.
  - Lower TFs: "Competing against bigger players."
  - Random/demo strategy: **Not profitable standalone**; "build your own edge."
- **Limitations/Caveats**:
  - Biased long; specific arbitrage/volume use-case originally.
  - Relies on free L2 (Hyperliquid perk; costly in stocks).
  - No advanced exits (just PnL close snippet).
- **Edge Cases**:
  - Restart after manual trades → Cancel orders first.
  - Market gaps → Passive quoting safer than market orders.
  - **RBI Mandate**: Backtest 5+ winners before live. "Don't run anybody else's bots" – Risk of wallet drains from GitHub scams.
  - Emotions > bots bad; code as "great equalizer." Focus research/backtest for alpha (90% value there).