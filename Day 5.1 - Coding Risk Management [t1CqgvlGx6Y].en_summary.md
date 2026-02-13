# Day 5.1   Coding Risk Management [t1CqgvlGx6Y].en

*Summary generated from transcript*

---

# Day 5.1: Coding Risk Management [t1CqgvlGx6Y].en - Video Summary

## 1. Overview
This video focuses on coding **risk management functions** for algorithmic trading bots, primarily a **kill switch** to emergency-exit positions. It demonstrates Python implementation using an exchange API (likely Bybit futures via ccxt library, referenced as "fex" or "femix"). The speaker pastes and explains code line-by-line, resolving errors, and highlights **helper functions** (`get_open_positions` and `ask_bid`). Emphasis on **real-world risk handling**: use tiny portfolio percentages for testing, forward-test extensively before scaling. Video ends by teasing two more functions (in a follow-up video) that build on the kill switch. Includes VSCode shortcuts and study recommendations.

## 2. Key Concepts & Technical Details
- **Core Strategy: Kill Switch**
  - Emergency function to close **all open positions** for a given symbol (or default).
  - Loops `while open_position == True` until fully closed.
  - Steps:
    1. Cancel all open orders: `client.cancel_all_orders(symbol)`.
    2. Fetch current open position size via `get_open_positions(symbol)` **(critical: uses actual filled size, not intended size)**.
    3. Fetch ask/bid prices via `ask_bid(symbol)`.
    4. If **short position** (`long == False`): Place **limit buy order** to close at **ask price** (maker fee rebate on Bybit).
    5. Sleep 30 seconds: `time.sleep(30)`.
    6. If **long position** (`long == True`): Place **limit sell order** to close at **bid price**.
    7. Else: Print error message (handles unexpected states).
  - Uses `pandas.DataFrame` optionally for logging (not required).

- **Helper Function: `get_open_positions(symbol=None, index_position=None)`**
  - Fetches `client.fetch_balance()` → dictionary → `info['data']['positions'][index_position]`.
  - Determines:
    | Key Output | Description |
    |------------|-------------|
    | `open_pos` | `True` if `'side'` is `'buy'` or `'sell'`, else `False`. |
    | `pos_size` | `float(info['size'])` (actual open contracts). |
    | `long` | `True` if `'side' == 'buy'`, `False` if `'sell'`, else `None`. |
    | `index_pos` | Symbol's index in positions list (e.g., BTC=4; **exchange/symbol-specific**). |
  - Prints debug info (side, size, etc.).
  - **If-statements** for side parsing; returns tuple `(open_pos, pos_size, long, index_pos)`.
  - Default symbol if none passed (e.g., `'UBTCUSD'`).

- **Helper Function: `ask_bid(symbol=None)`**
  - Fetches order book: `client.fetch_order_book(symbol)`.
  - Extracts top levels: `ask = order_book['asks'][0][0]`, `bid = order_book['bids'][0][0]`.
  - Prints with **f-string**: `f"Ask: {ask}, Bid: {bid}"`.
  - Returns `(ask, bid)` tuple.

- **Mathematical/Quantitative Concepts**:
  - No explicit formulas, but emphasizes **dynamic position sizing**: `kill_size = current_open_size` (avoids over-closing).
  - **Maker vs. Taker Fees**: Limit orders at bid (sell) / ask (buy) to **provide liquidity** (earn rebate on Bybit) vs. market orders (take liquidity, pay fee).

- **Dependencies**:
  - Exchange client setup (e.g., `exchange = ccxt.bybit({...})`).
  - Default symbol: `'UBTCUSD'` (perpetual futures).

## 3. Development Tips & Best Practices
- **VSCode Shortcuts**:
  | Shortcut | Action |
  |----------|--------|
  | `Cmd+B` | Toggle sidebar. |
  | `Shift + Click` | Multi-line select. |
  | `Cmd + [` / `]` | Indent/outdent selected code. |
  | `Cmd + \` | Comment/uncomment selected lines. |

- **Coding Practices**:
  - **Return tuples** from functions for multi-value usage (e.g., unpack in kill switch).
  - Use **f-strings** (`f"..."`) for debug prints with variables.
  - **Loop until closed**: `while open_pos:` ensures full exit.
  - **Cancel orders first**: Prevents interference.
  - **Hardcode index if needed**: Comment out symbol finder, set `index_position=4` (e.g., for BTC).
  - **Study Fundamentals**:
    - Pandas (highly recommended).
    - Dictionaries (API responses).
    - If-statements.
    - Returning values.
    - **Rule of 3**: Cross-reference 3 articles/videos per concept.
  - **Modular Design**: Functions accept `symbol` param (defaults to global); chain helpers (e.g., kill switch calls `get_open_positions` and `ask_bid`).
  - **Debug Prints**: Everywhere for transparency (position info, orders placed).

- **Common Pitfalls Avoided**:
  - Closing **fixed/intended size** (e.g., 10 contracts) instead of **actual filled size** (e.g., 8/10 filled → trying to close 10 reverses to short).
  - Taker fees: Always use limit at bid/ask.

- **Optimization**:
  - Sleep between orders (30s) for fill confirmation.
  - No DataFrame if unneeded (lightweight).

## 4. Tools & Technologies
- **Language**: Python.
- **Libraries**:
  - `pandas` (import for DataFrame logging).
  - `ccxt` (implied: `fetch_balance()`, `fetch_positions(symbol)`, `cancel_all_orders(symbol)`, `fetch_order_book(symbol)`, `create_limit_buy_order(symbol, amount, price)`, `create_limit_sell_order(symbol, amount, price)`).
  - `time` (for `sleep(30)`).
- **Exchange**: Bybit futures ("fex"/"femix"); USD-settled contracts (e.g., BTC, ETH, SOL).
- **IDE**: VSCode (shortcuts mentioned).
- **Data Sources**: Live exchange API (balances, positions, order book).

## 5. Actionable Insights
- **Implementation Steps**:
  1. Set up exchange client with API keys.
  2. Define global `symbol = 'UBTCUSD'`.
  3. Implement `get_open_positions(symbol)` → handle index finding or hardcode.
  4. Implement `ask_bid(symbol)`.
  5. Implement `kill_switch(symbol)` → call helpers in loop.
  6. Test: `kill_switch('UBTCUSD')`.
- **Configuration**:
  | Param | Default | Notes |
  |-------|---------|-------|
  | `symbol` | `'UBTCUSD'` | Perpetual futures. |
  | `index_position` | Auto-find | e.g., 4 for BTC; exchange-specific. |
- **Testing**:
  - Run in live account with **tiny position** (e.g., 1 contract).
  - Monitor prints for side/size/index.
  - Verify loop exits (no open pos).
  - Forward-test long-term before scaling.

## 6. Important Notes & Warnings
- **Risk Considerations**:
  - **Risk is everything**: Start with **tiny % of portfolio**; don't scale until **long forward-testing**.
  - Kill switch for PnL hits or emergencies (e.g., bot signals "get out").
- **Limitations/Caveats**:
  - **Exchange-Specific**: Symbol index in `positions` list varies (play/test per exchange/symbol).
  - USD contracts only (balances in USD regardless of asset).
  - Code "not perfect" – adapt/learn from it.
  - Assumes ccxt-compatible exchange; tweak API paths (e.g., `info['data']['positions']`).
  - **Partial Fills**: Always requery size – root cause of early losses.
- **Edge Cases**:
  - No open position: Prints error, exits.
  - Zero size but 'buy'/'sell' side: Handled by size check.
  - Order book empty: Not handled (assume liquid markets).
  - Sleep may miss fast markets; adjust as needed.
- **Teaser**: Next video covers 2 more risk functions building on kill switch (code provided below video).