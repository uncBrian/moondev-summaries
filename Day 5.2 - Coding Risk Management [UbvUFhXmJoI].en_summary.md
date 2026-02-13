# Day 5.2   Coding Risk Management [UbvUFhXmJoI].en

*Summary generated from transcript*

---

# Day 5.2: Coding Risk Management [UbvUFhXmJoI].en - Video Summary

## Overview
This video focuses on implementing **robust risk management functions** in algorithmic trading bots, emphasizing P&L monitoring, position sizing limits, and emergency kill switches. The instructor stresses that risk management is foundational—without it, trading is gambling. Covers two core functions: **P&L Close** (profit/loss checks every loop) and **Size Kill** (position size limits). Builds on prior videos (e.g., positions fetching, kill switch). Code is provided for adaptation, not blind copying. Targets Python-based bots looping ~every 28 seconds on futures exchanges like Bybit ("fex").

## Key Concepts & Technical Details
- **P&L Close Function**:
  - **Inputs**: `target` (e.g., **9%** profit), `max_loss` (e.g., **-8%** loss), `symbol`.
  - Fetches open positions via `fetch_positions()` (exchange-specific; may vary).
  - Extracts from position dict: `side` (long/short), `size`, `entry_price` (converted to **float**).
  - Gets current `ask`/`bid` prices.
  - Prints diagnostics: side, entry_price, leverage.
  - **P&L Calculation** (percentage):
    ```
    if long: difference = ask - entry_price
    if short: difference = entry_price - bid
    pnl_pct = round((difference / entry_price) * leverage * 100, 10)  # Rounded to 10 decimals
    ```
    - Uses **try-except** for rounding (fallback if fails).
    - Float vs. int: Floats handle decimals (critical for prices/P&L).
  - Logic:
    - If `pnl_pct >= target` or `pnl_pct <= max_loss`: Trigger **kill switch** (close position).
    - Returns `p_and_l_close` (boolean: True if triggered, for bot pausing).
  - Checked **every loop** to avoid exceeding limits.

- **Size Kill Function**:
  - **Input**: `max_risk` (e.g., **$1,000**; adjustable for strategy risk).
  - Fetches position: `side`, `size`, `cost` (position value).
  - **Try-except**: If no position, sets values to 0.
  - If `position_cost > max_risk`: Prints "Emergency kill activated due to current position size [X] over Max risk [$Y]", triggers **kill switch** (optionally pass `symbol`).
  - Prevents oversized positions from bugs (e.g., repeated entries exhausting account).

- **Kill Switch** (pre-built, referenced):
  - Cancels all orders, closes all positions immediately.
  - Used universally; can pass `symbol` or use default.

- **No explicit math/stats beyond P&L formula**; focuses on real-time monitoring vs. backtesting.

## Development Tips & Best Practices
- **Loop Integration**: Call P&L Close and Size Kill **every iteration** (e.g., 28s loops) before trading logic.
- **Customization**: Tune `target`/`max_loss` (e.g., 20%/-80% risky vs. 9%/-8% conservative). Don't copy others' params blindly—unknown trade frequency/ROI context.
- **Error Handling**: Use **try-except** liberally (e.g., no position → zero out; rounding fails).
- **Logging**: Print diagnostics (side, entry, leverage, P&L) for debugging/self-monitoring.
- **Floats Everywhere**: Convert prices/sizes to **float** for precision.
- **Build, Don't Copy**: Understand internals to tweak (e.g., add `time.sleep(300)` post-kill for cooldown).
- **Pitfalls Avoided**:
  - Blind code copy: Unknown vars (e.g., profit targets) lead to blowups.
  - No per-loop checks: Misses drawdowns.
  - Oversized positions: Bugs cause repeated entries (e.g., $500 x many → account drain).
- **Optimization**: Simple, lightweight—runs fast in loops. Remove unused advanced features (e.g., instructor cuts experimental trailing stops).

## Tools & Technologies
- **Language**: **Python**.
- **Libraries/Frameworks**:
  - Exchange API (likely **CCXT**): `fetch_positions()`, position dict (`side`, `size`, `entry_price`, `cost`).
  - Bybit Futures ("fex") implied; adapt for others (e.g., index position dict varies).
- **No specific data sources/APIs** beyond exchange positions/orders.
- **Dev Environment**: IDE with screen-sharing (e.g., VS Code); code posted in comments/video desc.

## Actionable Insights
1. **Implement P&L Close**:
   - Def `p_and_l_close(target, max_loss, symbol)` → Fetch positions → Calc PNL → If hit limits: `kill_switch(symbol)` → Return boolean.
2. **Implement Size Kill**:
   - Def `size_kill(max_risk)` → Try fetch position → If `cost > max_risk`: `kill_switch(symbol)` (log details).
3. **Main Bot Loop**:
   ```
   while True:
       if p_and_l_close(0.09, -0.08, symbol): break  # Or pause
       size_kill(1000)
       # Trading logic here
       time.sleep(28)
   ```
4. **Test**: 
   - Simulate bugs (e.g., force large position).
   - Validate PNL: Long/upward=profit; adjust leverage multiplier.
   - Params: Start conservative (e.g., max_risk=$100 for high leverage).
5. **Post-Kill**: Add `time.sleep(300*60)` (5hrs) to pause until manual review.

## Important Notes & Warnings
- **Risk Layers** (Instructor's Stack):
  1. **Account Sizing**: ≤**1-2%** of portfolio per exchange (lose it? Minor hit).
  2. **P&L Checks**: Every loop, max_loss e.g., -8%.
  3. **Kill Switch**: Everywhere imaginable.
  4. **Size Kill**: Catches code bugs.
- **Caveats**:
  - Exchange-specific (e.g., Bybit `fetch_positions`); test/adapt.
  - Try-except "risky" if overused—handle specific exceptions.
  - No backtesting here; forward-test live with tiny capital.
- **Edge Cases**:
  - No position: Zero PNL/cost (via try-except).
  - Rounding fails: Fallback in try-except.
  - Bot runaway: Repeated entries → Size Kill triggers.
  - Leverage amplifies PNL: Formula accounts for it.
- **Warnings**: Past blowups from code bugs/copying. "I've been burnt." Risk > returns. Test aggressively: "More shots → more scores," but managed risk first. Email for questions: moevonyoutube@gmail.com.