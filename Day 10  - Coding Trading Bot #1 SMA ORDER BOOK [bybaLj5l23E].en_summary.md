# Day 10    Coding Trading Bot #1 SMA ORDER BOOK [bybaLj5l23E].en

*Summary generated from transcript*

---

# Summary: Day 10 - Coding Trading Bot #1 SMA ORDER BOOK

## 1. Overview
This video (part of an algorithmic trading bootcamp) demonstrates the coding of a **first example trading bot** using **Simple Moving Average (SMA) crossovers** for entry signals combined with **order book analysis** for exit decisions. The bot is presented as a **template ("Lego blocks")** for learners to study, modify, backtest, and forward-test their own strategies—**not for live deployment**. It builds on prior videos (e.g., SMA calculation, P&L management, kill switch). The bot runs in a loop (~28 seconds per iteration), manages positions on configurable symbols (e.g., futures with high leverage), enforces risk limits (max loss, stops/targets), and includes anti-overtrading features. Total code: ~499 lines. Emphasis on customization (days, times, leverage, amounts) as the instructor cannot share live parameters.

## 2. Key Concepts & Technical Details
### Trading Strategies & Algorithms
- **Core Strategy (Trend-Following SMA)**:
  - Uses **price vs. SMA** for directional bias:
    | Condition | Action |
    |-----------|--------|
    | **Current price > SMA** | Open **buy (long) orders** (2 limit buys). |
    | **Current price < SMA** | Open **sell (short) orders** (2 limit sells). |
  - **Current price** = **bid price** (defined early in bot).
  - Signal generated from **dataframe (DFD)**: Custom logic (e.g., `signal = 'buy'` or `'sell'` based on SMA comparison).
  - **Only one direction per condition**: No counter-trend trades (e.g., no buys if under SMA).
- **Order Book Exit Logic**:
  - Fetches **order book data** repeatedly (e.g., **12 iterations × 5s sleep = 60s collection window**).
  - Analyzes **buy/sell volume stacks** (focuses on "buyers behind me" for longs, sellers for shorts).
  - **Exit Rule**: 
    - **Long position**: Do **not** exit if **high buy volume** (millions in USD) stacked behind (momentum continuation).
    - **Short position**: Do **not** exit if **high sell volume** stacked behind (inverse momentum).
  - Loops from index 0; configurable range (e.g., `range(12)` → 11 for 12 fetches; tweak for longer windows).
- **Position Management**:
  - **Pyramiding**: If **current position size < target size**, add to position (buy/sell function after canceling orders).
  - **In-Position Check**: Always verify `in_position()` before opening new orders (critical to avoid errors/losses).
- **Risk Management**:
  - **P&L Close**: Checks for **take-profit targets**, **stop-loss**, or **max loss** (e.g., set to **8-9%**, but demo lowers it).
  - **Kill Switch**: Gracefully closes positions (from prior videos).
  - **Max Loss**: Global parameter (high in instructor's live bots).

### Technical Implementations
- **SMAs**: 
  - **15-minute SMA** and **daily SMA** on **separate dataframes** (fetched/configured via prior code).
  - Compares **current price** to "**last SMA**" (most recent value).
- **Data Handling**:
  - Multiple **dataframes** for different timeframes.
  - **Ask/Bid Spreads**: Configurable (from prior videos).
- **Order Placement**:
  - **Cancel all open orders** before new ones.
  - Places **2 limit orders** at custom **buy/sell prices** (passed as params with symbol, etc.).
- **Loop Structure**:
  - Main bot loop: ~**28 seconds** per iteration.
  - Sleep **10 minutes** if no action (e.g., already in position, rules not met).

### Mathematical/Quantitative Methods
- **SMA**: Standard calculation (from prior videos; no new formulas).
- **Order Book Aggregation**: Cumulative volume analysis over time window (no explicit formula; threshold-based, e.g., "millions of dollars" in buy/sell depth).
- No advanced stats; focuses on simple thresholds.

## 3. Development Tips & Best Practices
- **Modular Code**:
  - Do **most work in helper functions** (e.g., P&L close, sleep_on_closes, order_book, signal gen) **before main bot loop** → Easier testing/reuse.
  - **Lego Block Approach**: Combine reusable functions (open positions, kill switch, SMAs) across bots.
- **Anti-Overtrading**:
  - **`sleep_on_closes()`**: Fetches recent closed orders; sleeps if last trade < configurable **minutes since last trade** (e.g., 20 min rule → sleep 5 min if 15 min ago).
- **Position Sizing/Checks**:
  - Always check **`in_position()` before** and **`current_size < target_size`** to pyramid safely.
  - **Lost money tip**: Forgetting `in_position()` check caused losses.
- **Order Book Tweaks**:
  - Adjust **loop range** (e.g., `range(12)` for 12 fetches; use 11 for 12x).
  - Adjust **sleep time** (e.g., 5s) → Controls data collection window (e.g., 12×5s=60s).
- **Loop Efficiency**:
  - Sleep strategically (10 min idle, 28s active) to reduce API calls.
- **Common Pitfalls**:
  - Don't hardcode live params (leverage, times, amounts).
  - Overtrading without sleep_on_closes.
  - Exiting against order book momentum.

## 4. Tools & Technologies
- **Language**: **Python** (inferred from code structure, dataframes, functions).
- **Libraries/Frameworks** (from context/prior videos):
  - **Pandas**: Dataframes, SMA calc.
  - Exchange API (e.g., **CCXT** or Binance Futures): Order book fetch, positions, orders, P&L.
- **Data Sources**:
  - **Live order book** (real-time bids/asks).
  - **OHLCV dataframes** (15m, daily timeframes).
- **Development Environment**:
  - **Config file import** for symbols, params (max loss, leverage, spreads).
  - IDE/Jupyter (code editing shown; ~499 lines total).
- **No new tools**; builds on course priors (e.g., open_positions(), kill_switch()).

## 5. Actionable Insights
1. **Setup Config**: Import config → Set **symbols**, **max_loss=8-9%** (lower for testing), **high leverage**, **ask/bid spreads**.
2. **Fetch Data**: Get **2 dataframes** (15m SMA, daily SMA).
3. **Main Bot Loop** (pseudocode flow):
   ```
   while True:
       pnl_close()  # Check targets/stop/max_loss → cl_orders()
       sleep_on_closes(minutes_since_last_trade)  # e.g., 20 min cooldown
       df_15m, df_daily = get_dataframes()
       ask, bid = get_ask_bid()
       current_price = bid
       signal = get_signal(df)  # 'buy' if price > SMA, 'sell' if < SMA
       pos_size = get_open_size()
       if in_position():
           order_book_check()  # Momentum exit?
       if current_size < target_size:
           cancel_all_orders()
           if signal == 'buy' and current_price > SMA:
               place_2_buy_orders(prices, symbol, params)
           elif signal == 'sell' and current_price < SMA:
               place_2_sell_orders(prices, symbol, params)
       else:
           sleep(10 * 60)  # 10 min
           print("Already in position")
       sleep(28)  # Loop delay
   ```
4. **Test**: Backtest strategies, forward-test **small amounts**.
5. **Customize**: Tweak SMA periods, order book range/sleep, cooldown mins.

## 6. Important Notes & Warnings
- **Do NOT Run Live**: Unknown instructor params (on/off times, leverage, amounts). **High risk** of losses.
- **Risks**: High leverage amplifies losses; overtrading; exiting against momentum (mitigated by order book).
- **Limitations**:
  - Bot-specific signal (DFD); adapt for your needs.
  - Assumes futures/perpetuals (leverage, shorts).
  - No backtesting shown (coming later in course).
- **Edge Cases**:
  - **Too many orders**: sleep_on_closes prevents API limits/throttling.
  - **Rapid markets**: Order book window (60s) may lag; tweak sleeps.
  - **No position but rules unmet**: Idle sleep (10 min).
- **Philosophy**: Build/test **your own** via templates; constant iteration key to success.