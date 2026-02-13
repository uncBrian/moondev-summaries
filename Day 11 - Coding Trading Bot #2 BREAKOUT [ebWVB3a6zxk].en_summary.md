# Day 11   Coding Trading Bot #2 BREAKOUT [ebWVB3a6zxk].en

*Summary generated from transcript*

---

# Day 11: Coding Trading Bot #2 - BREAKOUT [ebWVB3a6zxk].en

## 1. Overview
This video introduces the **second trading bot in the series: a Breakout Bot**. It focuses on a **breakout strategy with retest confirmation** for entering trades on support/resistance breaks. The bot shorts on support breakdowns (after retest) and longs on resistance breakouts (after retest). Emphasis is placed on modular code structure using reusable functions, piecing together prior concepts (e.g., config files, P&L checks), and adapting the bot rather than running it as-is. The presenter stresses **customization** (e.g., evolving parameters, adding ML) and **backtesting before live use**. Code is provided for hands-on experimentation, building on previous bots.

## 2. Key Concepts & Technical Details
### Trading Strategy: Breakout with Retest
- **Core Logic**:
  - **Support Breakdown (Short)**: If price breaks **support** downward, wait for price to **retest** the support level, then enter **short** position.
  - **Resistance Breakout (Long)**: If price breaks **resistance** upward, wait for price to **retest** the resistance level (pullback), then enter **long** position.
- **Support/Resistance Calculation**:
  - Derived from a **dataframe (DF)** of close prices.
  - **Support** = `min(close prices)`
  - **Resistance** = `max(close prices)`
- **Breakout Detection**:
  - Uses custom functions: `get_retest()`, `get_breakout()`, `get_breakdown()`, `get_breakout_price()`.
  - **Breakout** = True if resistance broken upward (triggers long after retest).
  - **Breakdown** = True if support broken downward (triggers short after retest).
- **Threshold/Parameter**:
  - Uses **0.1%** (likely a buffer for break/retest confirmation, e.g., slippage, tolerance, or retest proximity; exact formula not specified but noted as tunable).
- **No Explicit Math/Stats**:
  - Simple min/max for levels (no rolling windows, ATR, or std dev mentioned).
  - Relies on real-time price vs. levels for breaks/retests.
- **Order Execution**:
  - If `breakout == True`: Create **buy/long order**.
  - If `breakdown == True`: Create **sell/short order**.
- **P&L and Position Integration**:
  - Pulls real-time **P&L**, **open positions**, and **close checks**.

## 3. Development Tips & Best Practices
- **Modular Code Structure**:
  - Create a **functions.py** file for reusable helpers (mirroring `config.py` from prior videos):
    - `get_ask_bid()`: Fetches current ask/bid prices.
    - `dfsm()`: Likely dataframe state manager or similar (for DF handling).
    - `open_positions()`: Checks/manages open trades.
  - **Always sequence calls**: Get ask/bid → get retest → get breakout/breakdown → get breakout price.
- **Debugging**:
  - Use **print statements** for feedback (e.g., "Breakout is True", support/resistance values).
- **Looping and Control Flow**:
  - Wrap logic in a **simple loop function** for continuous execution.
  - `if breakout/breakdown: create_order()` else: `sleep()`.
- **Anti-Overtrading**:
  - Implement **`sleep_on_close()`**: Pauses after close checks to avoid excessive trades.
- **Customization**:
  - **Parameters evolve**: 0.1% threshold, support/resistance windows change over time; integrate **machine learning** for dynamic adaptation.
  - **Build blocks**: Use as **Lego pieces**—combine with prior bots/lessons to create custom strategies.
- **Pitfalls to Avoid**:
  - Don't copy-paste blindly; **no universal "set-it-and-forget-it" code** due to market changes.
  - Skip unnecessary imports (e.g., **kill switch** not needed here).
- **Optimization**:
  - Reduces code duplication; easier maintenance/scaling.

## 4. Tools & Technologies
- **Language**: **Python** (inferred from DF, functions files, loops).
- **Libraries/Frameworks** (Inferred/Implied):
  - **Pandas** (for dataframes/DF with close prices, min/max).
- **Trading Infrastructure**:
  - Real-time **API** for ask/bid, orders (buy/sell), P&L, positions (likely crypto exchange like Binance, based on bot context).
- **Development Environment**:
  - Script-based (e.g., Jupyter, IDE with file imports).
  - **Config.py** and **functions.py** for separation of concerns.
- **No New Tools**: Builds on prior videos (e.g., P&L functions).

## 5. Actionable Insights
### Implementation Steps
1. **Setup Modularity**:
   - Create/import `functions.py` with: `get_ask_bid()`, `dfsm()`, `open_positions()`.
   - Calculate: `current_support = DF['close'].min()`, `current_resistance = DF['close'].max()`.
2. **Core Loop**:
   ```
   while True:
       ask_bid = get_ask_bid()
       retest = get_retest()
       breakout = get_breakout(retest)
       breakdown = get_breakdown(retest)
       breakout_price = get_breakout_price()

       if breakout:
           create_buy_order()  # Long
       elif breakdown:
           create_sell_order()  # Short
       else:
           sleep()  # Or sleep_on_close()

       # Print feedback: support, resistance, breakout status
   ```
3. **Imports/Initial Checks** (First in loop/script):
   - P&L, close checks, sleep_on_close, trade P&L close.
4. **Parameters**:
   - Retest threshold: **0.1%** (tune based on asset/volatility).
   - DF window: Not specified (use recent closes; experiment).
5. **Testing**:
   - **Backtest first** (detailed in next videos).
   - Play with code: Tweak retest logic, add filters.

## 6. Important Notes & Warnings
- **Risks**:
  - **Do NOT run live**: High risk without backtesting; markets evolve, parameters obsolete quickly.
  - False breakouts/retests common in ranging/choppy markets.
- **Limitations/Caveats**:
  - Support/resistance via simple min/max: **Static**, ignores volatility (add rolling windows/ATR for robustness).
  - No kill switch or advanced risk mgmt shown here.
  - Assumes clean data/DF; edge cases like gaps, low liquidity not addressed.
- **Edge Cases**:
  - **Retest failure**: Price breaks but doesn't retest (missed trades).
  - Overtrading without sleep_on_close.
  - **Dynamic adaptation needed**: Integrates ML in production; static version underperforms.
- **General Advice**:
  - **Learn iteratively**: Google unknowns (e.g., retest logic).
  - Foundation-focused bootcamp: Use 3 bots + lessons to build your own.
  - Questions: Email/YouTube comments.