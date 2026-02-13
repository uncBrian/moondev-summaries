# Day 45 day 45   liquidation cascade trading bot.en

*Summary generated from transcript*

---

# Liquidation Cascade Trading Bot Summary
**Video Title**: Day 45 - Liquidation Cascade Trading Bot  
**Target Audience**: Intermediate quantitative developers building crypto perp trading bots on platforms like Hyperliquid.

## 1. Overview
This video demonstrates a Python-based trading bot that anticipates **liquidation cascades** by analyzing clusters of leveraged positions close to liquidation prices *before* they trigger. The bot identifies imbalances (e.g., $22M longs vs. $700K shorts within 3% of current price) and trades **towards** the larger liquidation cluster for small, quick profits, assuming market makers push price to liquidate them. It uses pre-liquidation data visualization (e.g., Hyperliquid liq prices) and enters on opposite-side liquidations for better pricing. Backtests show promise, but live execution faces slippage/competition. Code walkthrough includes full bot logic, configs, API integration, and helper functions. Emphasizes testing small sizes first and running opposite biases.

## 2. Key Concepts & Technical Details
### Trading Strategies & Algorithms
- **Core Premise**: Trade towards dense liquidation clusters (e.g., if heavy long liqs nearby, short towards them). Market makers/exchanges (e.g., Hyperliquid, Binance) hunt these for profit.
- **Bias Determination** (`analyze_market`):
  - Filter positions by size (min value, top 25).
  - Sort longs/shorts by distance to liq price.
  - Identify **risky positions** within **3%** of current price (e.g., for price=100k, scan 97k-103k).
  - Compute **liquidation imbalance**: Total value of long liqs vs. short liqs in cluster → set bias (long/short/none).
- **Entry Logic** (`should_enter_trade`):
  - Trigger if clustered liqs exceed **threshold** (e.g., $100k one side).
  - Wait for **opposite-side recent liqs** (e.g., for short bias, wait for short liqs to confirm downside momentum/better entry).
  - Place **limit order** in bias direction.
- **Exit Logic**:
  - **Take Profit (TP)**: 1% (configurable).
  - **Stop Loss (SL)**: 6% (configurable).
  - PnL monitoring + kill switch for elegant closes.
- **Cascade Exploitation**: Assumes liqs cause price disruption; bot aims for small edges pre-cascade.

### Mathematical/Quantitative Methods
- **Distance to Liquidation**: `distance = abs(current_price - liq_price) / current_price * 100` (percentage).
- **Imbalance Ratio**: Sum(liq_values_long_in_cluster) vs. Sum(liq_values_short_in_cluster).
- **Risky Cluster**: Positions where distance ≤ 3%.
- No explicit formulas shown, but sorting/filtering via Pandas DataFrames on liq data.

### Code Approaches
- Main loop: Analyze → Check position/PnL/TP/SL → Classify recent liqs → Enter if conditions met.
- `analyze_market()`: Fetches positions, current prices, sorts by distance/imbalance, displays top longs/shorts/risky.
- Recent liqs via API (`get_recent_liquidations`): Classify as long/short lick based on side ('sell'→long lick).
- Trading flow: `if should_enter and not in_position: adjust_leverage() → cancel_all_orders() → limit_order()`.

## 3. Development Tips & Best Practices
- **Coding Tips**:
  - Heavy use of **prints** for debugging (e.g., positions, distances, imbalances) → Remove for production servers.
  - Modular helpers in `nice_funks.py`: `get_current_price()`, `get_ask_bid()`, `get_position()`, `limit_order()`, `kill_switch()`, `pnl_close()`, `cancel_all_orders()`, `adjust_leverage_usd_size()`, `get_size_px_decimals()`.
  - Use **limit orders** for entries (better than market).
- **Best Practices**:
  - Start with **$10 position size**, low leverage → Scale only after proving small.
  - Config-driven: Externalize params (size, lookback mins, trigger $, TP/SL %, min pos value).
  - Dual bots: Run one per bias (towards liqs vs. opposite).
  - Store liq data in **CSV/Pandas DataFrame** for backtests.
- **Common Pitfalls**:
  - Backtests assume **perfect fills** at exact liq price → Reality: Slippage, front-running by exchanges.
  - Over-reliance on historical data; test live with small sizes.
- **Optimization**:
  - Lookback: 5+ mins of recent liqs via websocket.
  - Filter top 25 positions to focus on high-impact.

## 4. Tools & Technologies
- **Languages/Libraries**:
  - Python (Pandas for DataFrames/CSV liq storage).
- **Exchanges/APIs**:
  - **Hyperliquid**: Core trading (SDK methods: `exchange.update_leverage()`, `exchange.info.open_orders`, `limit_order` via helpers).
  - **Moondev API** (Quan Elite): `get_liquidation_data()`, `get_recent_liquidations()` (paid; recreate via free Binance websocket).
  - **Binance Websocket**: Free real-time/historical liqs (collect past data).
- **Development**:
  - `.env` for keys (e.g., `HYPERLIQUID_KEY`).
  - GitHub repo (Quant Elite access; full code shown in video).
  - Terminals for live liq feeds/visuals (pre/post-liq).
- **No ML/stats libs** mentioned; pure rule-based.

## 5. Actionable Insights
### Implementation Steps
1. **Setup**: Clone code/GitHub → `.env` with Hyperliquid key → Import Hyperliquid SDK.
2. **Data Collection**: Use Binance websocket or Moondev `get_liquidation_data()` → Store in Pandas/CSV.
3. **Config** (example):
   ```
   position_size_usd = 10
   liq_lookback_mins = 5
   liq_trigger_amount = 100000  # $100k one side
   tp_pct = 0.01  # 1%
   sl_pct = 0.06  # 6%
   min_pos_value = ?  # Track high-value pos
   top_positions = 25
   ```
4. **Run Cycle**:
   - `analyze_market()` → Set bias → Display stats.
   - Fetch recent liqs → If trigger + opposite liq → Enter limit order.
5. **Key Functions to Implement**:
   | Function | Purpose |
   |----------|---------|
   | `get_ask_bid()` | Fetch ask/bid from Hyperliquid. |
   | `get_size_px_decimals()` | Calc precise size (uses ask/bid). |
   | `limit_order(side, size)` | Place limit (uses get_position()). |
   | `kill_switch()` | Close position elegantly. |
6. **Testing**:
   - Backtest on 1-year liq data.
   - Live: Small size, monitor server logs (no visuals).
   - Validate: Check fills vs. backtest assumptions.

## 6. Important Notes & Warnings
- **Risks**:
  - **Unpredictable Direction**: Could be opposite (e.g., fakeouts); test both biases.
  - **Competition**: Exchanges (Hyperliquid/Binance) front-run liqs with perfect fills → Retail bots get slippage.
  - **No Guarantees**: "I don't know everything" – Markets humble; backtests optimistic.
- **Limitations/Caveats**:
  - Relies on accurate liq data; websocket lag possible.
  - Visuals for demo; strip for prod.
  - Multi-token tracking (e.g., top coins) → High data volume.
- **Edge Cases**:
  - No recent liqs: Fall back to largest cluster.
  - In position: Skip entry, monitor TP/SL/PnL.
  - Low-volume clusters: Ignore via min trigger.
- **General**: Prove on $10/small leverage first. Sparks ideas for copy-trading liq hunters.