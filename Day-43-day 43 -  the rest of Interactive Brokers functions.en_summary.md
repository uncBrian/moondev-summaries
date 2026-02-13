# Day 43 day 43    the rest of Interactive Brokers functions.en

*Summary generated from transcript*

---

# Day 43: The Rest of Interactive Brokers Functions

## Overview
This video (Day 43) builds on Day 41's introduction to Interactive Brokers (IBKR) basics like market and limit orders. It dives deeper into essential IBKR API functions for algorithmic trading of **stocks** and **futures** (crypto covered previously). Focuses on utility scripts for closing positions, monitoring orders/positions, stop orders, and a comprehensive "nice_funks.py" utility file. All code is available in the **Quant Elite GitHub repo** (bots/IBKR section). Emphasizes avoiding overnight risk, real-time monitoring, and free data access. Targets practical implementation for live/paper trading bots.

## Key Concepts & Technical Details
- **Close and Cancel All Positions/Orders**:
  - Script closes **all futures and stock positions** and cancels **all open orders** via market orders.
  - Fetches positions using `get_positions()`, drops duplicates, determines buy/sell direction based on position quantity (positive = sell to close, negative = buy to close).
  - Skips if `quantity == 0`.
  - Uses `nextValidId()` for unique order IDs per order.
  - Reusable IBKR wrapper class handles connection, contract creation (e.g., futures like liquid ones), and order status checks.
  - Ideal for end-of-day execution to eliminate overnight risk.

- **Get Open Orders**:
  - Fetches and concatenates open orders into a Pandas DataFrame for printing/monitoring.
  - Uses `reqOpenOrders()` callback; retries if needed.
  - Essential for any algo to track pending orders.

- **Position Details**:
  - Uses `portfolio` callback from `reqPositions()` to fetch and display current positions (symbol, quantity, avg cost, etc.).
  - Prints formatted summary; critical for algo decision-making (e.g., next trade based on current holdings).

- **Stop Order (Stop-Loss)**:
  - 105-line script for **stop-loss orders**.
  - Creates contract, sets `action='SELL'`, `orderType='STP'`, `auxPrice=stop_price` (trigger price).
  - Waits for `nextValidId()`, places order via `placeOrder()`.

- **Nice Funks (Comprehensive Utility File)**:
  - Pulls together all IBKR functions; rebuilt from crypto "nice_funks" for stocks/futures.
  - **Key Functions**:
    | Function | Description | Key Parameters/Logic |
    |----------|-------------|----------------------|
    | `get_tick_price(contract)` | Gets current tick price. | Uses `reqMktData()` tickPrice callback. |
    | Historical data | Fetches bars (OHLCV). | Free; saves to CSV for backtesting. |
    | `get_current_price()` | Current last price. | `reqMktData()` last callback. |
    | Bid/Ask | `get_bid()`, `get_ask()`; constantly call for live pricing. | `reqMktData()` bid/ask callbacks. |
    | `cancel_all_orders()` | Cancels everything. | Loops over open orders. |
    | `cancel_close_all_positions()` | Closes positions + cancels orders. | Integrated from close script. |
    | `cancel_orders_by_symbol(symbol)` | Cancels specific symbol's orders. | Filters open orders by contract symbol. |
    | `get_ohlcv(symbol, duration='1 D', bar_size='1 min')` | Free **OHLCV** (Open, High, Low, Close, Volume). | `reqHistoricalData()`; cleans dates, saves CSV; handles market hours. |
    | `is_market_open(symbol)` | Checks if market is open (e.g., pre-9:30 AM ET issues). | Uses contract details; prevents failed orders outside hours. |
  - Order creation: Reuses market/limit/stop from Day 41.
  - Contract setup: `Stock('AAPL', 'SMART', 'USD')` or futures (e.g., liquid ones).

- **No explicit strategies/algos**; focuses on building blocks. Mentions backtesting strategies across markets (stocks/futures/crypto similar: buy low/sell high).
- **No math/stats/formulas**; pure API implementation.

## Development Tips & Best Practices
- **Reusable Wrappers**: Use `TradeWrapper` class for connection, `nextValidId()` (increment per order), error handling, and status callbacks.
- **Monitoring Loop**: **Constantly check** open orders (`reqOpenOrders()`) and positions (`reqPositions()`) in algos.
- **Paper vs. Live**: Set `paper=True` for testing; `False` for live (in connection params).
- **Data Handling**: Pandas for DataFrames (drop duplicates, format/print); save OHLCV to CSV for reuse.
- **Overprinting**: Presenter likes verbose prints for debugging (positions, orders).
- **Modularize**: Put utils in "nice_funks.py"; import for bots.
- **Pitfalls Avoided**:
  - Always use unique `orderId` via `nextValidId()`.
  - Check market hours before orders (markets closed = failed trades).
  - Handle position qty=0 (already closed).
- **Optimization**: Free IBKR OHLCV for backtesting/live; test stock ideas alongside crypto.

## Tools & Technologies
- **Platform**: **Interactive Brokers (IBKR)** API (TWS/Gateway required).
  - Paper port for testing; live port for production.
- **Libraries**:
  - `ibapi` (IBKR Python API): Core for connections, contracts, orders.
  - **Pandas**: DataFrames for positions/orders/OHLCV.
  - `backtesting.py`: Same library for IBKR/crypto backtests.
- **Data Sources**: Free IBKR **OHLCV** (stocks/futures worldwide); real-time tick/bid/ask.
- **Environment**: Python scripts; GitHub repo (Quant Elite); run via `python script.py`.

## Actionable Insights
1. **Setup Connection**:
   ```
   app = TradeWrapper()
   app.connect('127.0.0.1', 7497, clientId=1)  # 7497=paper, 7496=live
   app.run()
   ```
2. **Close All (End-of-Day)**: Run `close_cancel_all.py` → Select paper/live → Executes market closes.
3. **Monitor**:
   - Open orders: `reqOpenOrders()` → Print DF.
   - Positions: `reqPositions()` → Portfolio callback → Print summary.
4. **Place Orders**:
   - Market: `orderType='MKT'`.
   - Limit: `orderType='LMT', lmtPrice=price`.
   - Stop: `orderType='STP', auxPrice=stop_price`.
   - `placeOrder(nextValidId(orderId), contract, order)`.
5. **OHLCV Fetch**:
   ```
   df = get_ohlcv('AAPL', duration='1 D', bar_size='1 min')
   df.to_csv('data.csv')
   ```
6. **Test Utils**: In `nice_funks.py`, pass booleans (e.g., `test_positions=True`) to run specific functions.
7. **Full Bot**: Import `nice_funks`; use for data/orders in loop.

## Important Notes & Warnings
- **Overnight Risk**: Use close/cancel script for day-trading strategies; skip for others.
- **Market Hours**: US stocks/futures open ~9:30 AM ET; **check `is_market_open()`** or orders fail (common pitfall).
- **Edge Cases**:
  - Pre-market orders fail silently.
  - Qty=0 positions: Skip to avoid invalid orders.
  - Liquid futures/stocks only for reliability.
- **Limitations**: IBKR not 24/7 like crypto; backtest with `backtesting.py` first. No raw strategies—build your own.
- **Access**: Full code GitHub (Quant Elite); screenshots otherwise. Paper trade extensively before live (`paper=False`).