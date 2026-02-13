# Day 41 day 41   interactive brokers for trading stocks and futures mkt, limit, bracket order & ohlcv.en

*Summary generated from transcript*

---

# Day 41: Interactive Brokers for Trading Stocks and Futures (Market, Limit, Bracket Orders & OHLCV)

## Overview
This video introduces **Interactive Brokers (IBKR)** as a robust platform for algorithmic trading of **stocks** and **futures**, emphasizing its powerful API for order placement and free historical data access (e.g., **30 years of 15-minute Apple data**). The instructor shares pre-built Python code files for quick implementation, following an **RBI system** (Research → Backtest → Implement bots only after validation). Covers setup quirks like requiring a brokerage account and **Trader Workstation (TWS)** running. Demonstrates paper trading examples (long Lumber, short Roku). No advanced strategies; focus on foundational order types and data retrieval to accelerate development vs. crypto APIs.

## Key Concepts & Technical Details
- **Order Types**:
  - **Market Orders (Stocks & Futures)**: Instant buy/sell at current price. Example: Buy 10 shares → position +10; sell 20 → closes and shorts -10 (net zero).
  - **Limit Orders (Stocks)**: Buy/sell at specified price/quantity. Configurable via `limit_price`, `quantity`, `action` ('BUY'/'SELL'), `symbol`.
  - **Futures Market Orders**: Handles liquid contracts (ES, NQ, CL, GC, etc.). Requires `get_active_futures_contracts()` to fetch nearest expiry (trickiest due to date-based contracts).
  - **Bracket Orders (Stocks)**: Single call for **entry (limit) + stop-loss + take-profit**. Example: SNAP entry@1050, SL@1040 (10 pts), TP@1060. Places three linked orders simultaneously (parent entry + child SL/TP).
- **Futures Contracts**:
  - Symbol-specific multipliers/exchanges (e.g., ES: multiplier=50, exchange='GLOBEX'; micro E-mini: multiplier=5).
  - Fetch contract details via `reqContractDetails()`, filter active by current date/expiry.
  - Big liquid ones: ES (E-mini S&P), NQ (E-mini NASDAQ), SMP (micro E-mini), crude oil (CL).
- **Data Retrieval (OHLCV)**:
  - `get_historical_ohlcv()`: Fetches **open, high, low, close, volume** bars.
  - Parameters: `duration` (e.g., '1 D' for 1 day), `bar_size` (e.g., '1 min', '15 mins').
  - Example: 30+ years of AAPL 15-min data **for free** (no funded account needed).
  - Converts to **Pandas DataFrame**: `pd.DataFrame(data)`, clean `date` column (`pd.to_datetime`), `sort_values('date')`, save as CSV.
- **API Flow (Common to All)**:
  - Connect: `app.connect('127.0.0.1', 7497 or 7496 for paper, clientId)`.
  - `nextValidId()` for unique **order ID** per order (mandatory).
  - `reqContract()` + `placeOrder(order)`.
  - `app.run()` in thread.
- No mathematical/statistical concepts, formulas, or strategies discussed—pure execution plumbing.

## Development Tips & Best Practices
- **Code Structure**:
  - Use `IBApp` class inheriting `EWrapper/EClient` for callbacks (`orderStatus`, `error`, `nextValidId`).
  - Toggle `paper_port=True` (port 7497) for sim vs. live (7496).
  - Always request `nextValidId()` before orders; increment for multiples.
  - Futures: Hardcode popular contracts or dynamically fetch via expiry logic (`contract.lastTradeDateOrContractMonth`).
- **Testing**:
  - Run TWS in paper mode; monitor trades in TWS UI.
  - Opposite-side sells to close (e.g., buy 10 → sell 10).
  - Bracket: Verify all three orders appear in TWS (A: entry, B: TP, C: SL).
- **Pitfalls to Avoid**:
  - TWS **must be open** (full version shown; lighter IB Gateway later).
  - Futures expiry: Don't hardcode; use `get_active_futures_contracts()` to avoid invalid contracts.
  - Order IDs: Reuse causes failures—always fresh `nextValidId`.
  - No limits on futures shown (markets suffice due to liquidity: "$1M+ without slippage").
- **Optimization**:
  - Batch historical requests; save CSVs for backtesting (RBI emphasis).
  - "Rest at the end": Debug iteratively, don't halt on unknowns—build forward.
  - AI-assisted mods: Prompt for limit futures conversion.

## Tools & Technologies
- **Platform**: **Interactive Brokers (IBKR)** API (TWS required; paper/live ports).
- **Language/Libraries**: **Python** (ibapi inferred: `EWrapper`, `EClient`, `Contract`, `Order`, `reqHistoricalData`, `placeOrder`).
  - **Pandas**: DataFrame conversion, `pd.to_datetime()`, `sort_values()`, CSV export (`df.to_csv()`).
- **Development Environment**: Jupyter/IPython (code shown in cells); Git repo teased ("nice funks": `cancel_all_orders()`, `get_bid_ask()`, `get_ohlcv()`).
- **Data Sources**: IBKR historical bars (free, deep history: 30Y+ intraday).
- **No external frameworks** (e.g., no backtrader/Zipline mentioned).

## Actionable Insights
1. **Setup**:
   - Sign up IBKR brokerage (paper OK, no funds needed).
   - Download/install **TWS**, enable API (Global Configuration → API → Settings).
2. **Market Order (Stocks)**:
   ```python
   contract = Stock('SNAP', 'SMART', 'USD')
   order = MarketOrder('BUY', 10)
   app.placeOrder(app.nextValidId(), contract, order)
   ```
3. **Limit/Bracket (Stocks)**: Set `order.lmtPrice`, create SL (`STOP`, `auxPrice=sl_price`), TP (`LMT`, `lmtPrice=tp_price`); link via `parentId`.
4. **Futures Market**:
   - Define `Future('ES', '202412', 'GLOBEX')`; fetch active via details/current date.
5. **OHLCV Fetch & Save**:
   ```python
   bars = app.reqHistoricalData(contract, endDateTime='', durationStr='30 Y', barSizeSetting='15 mins', whatToShow='TRADES', useRTH=1)
   df = util.df(bars)  # Pandas
   df['date'] = pd.to_datetime(df['date'])
   df.sort_values('date').to_csv('AAPL_15m.csv')
   ```
6. **Run**: `app.connect(...)`; `threading.Thread(target=app.run).start()`.
7. **Validate**: Check TWS Activity tab; positions update live.

## Important Notes & Warnings
- **Requirements**: Brokerage account mandatory; TWS **always running** during trading (resource-heavy; lighter Gateway teased).
- **Risks**: Paper trading recommended first—live flips `paper_port=False`. Futures highly liquid but expiry rolls critical (obscure contracts may need tweaks).
- **Limitations**: No crypto (stocks/futures focus); video cuts off more code (e.g., bid/ask, cancels). Historical data free but API rate limits apply (unmentioned).
- **Edge Cases**: Invalid futures expiry → failed contracts (play with `get_active_futures_contracts()`). Bracket fills: Entry must trigger children.
- **Philosophy**: Prove via backtest (30Y data goldmine) before live bots. "Time limited—don't waste." Much code/time compressed into <15min video.