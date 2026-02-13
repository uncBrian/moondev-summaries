# Day 61 day 61   aster exchange trading infastructure.en

*Summary generated from transcript*

---

# Day 61: Aster Exchange Trading Infrastructure

## Overview
This video provides foundational Python code and tools for building algorithmic trading bots on the **Aster exchange** (also referred to as "Asterex" or "Asertex"). It focuses on API integration, helper functions, and essential utilities rather than specific trading strategies. The speaker shares custom wrapper files (`aster_api.py` and `aster_funks.py`) adapted from prior "nice funks" (likely Bybit or similar exchange helpers), emphasizing ease of use due to Aster's API similarity to **Binance**. Goal: Equip viewers to research, backtest, and deploy any bot by providing "all the functions you need" (e.g., positions, orders, kills switches, indicators). Encourages self-building for edge development; no ready-to-run bots provided.

## Key Concepts & Technical Details
- **No specific trading strategies** discussed—focus is on **infrastructure for any bot** (e.g., check position, buy/sell loops).
- **API Wrapper (`aster_api.py`)**:
  - **Initialization**: `AsterAPI` class loads `ASTER_API_KEY` and `ASTER_API_SECRET` from `.env` file.
    ```
    ASTER_API_KEY=your_key
    ASTER_API_SECRET=your_secret
    ```
  - **Core Mechanics**: Generates **signatures** and **timestamps** for authenticated requests.
  - **Market Data Endpoints**:
    | Endpoint          | Purpose                          |
    |-------------------|----------------------------------|
    | `get_order_book` | Depth/order book                 |
    | `get_24hr_ticker`| 24-hour price/volume stats       |
    | `get_k_lines`    | OHLCV candlesticks (open, high, low, close, volume) |
    | `get_mark_price` | Mark price (for funding/PnL)     |
    | `get_funding_rate`| Perpetual funding rate          |
  - **Account/Position Endpoints**:
    | Endpoint       | Purpose                          |
    |----------------|----------------------------------|
    | `get_account_info` | Account overview             |
    | `get_balance`  | Wallet balances                  |
    | `get_positions`| All open positions               |
    | `get_position(symbol)` | Position details for specific symbol (essential for every bot loop) |
  - **Order Management**:
    | Method              | Details                                      |
    |---------------------|----------------------------------------------|
    | `place_order`      | Single limit/market order                    |
    | `place_batch_orders`| Up to **5 orders** in batch                  |
    | `cancel_orders`    | Cancel specific orders                       |
    | `get_open_orders`  | List open orders                             |
    | `cancel_all_orders`| Cancel **all** orders (critical pre-positioning) |
  - **Risk/Position Control**:
    | Method             | Details                                      |
    |--------------------|----------------------------------------------|
    | `change_leverage` | Set leverage level                           |
    | `change_margin_type` | Switch **isolated** or **cross** margin    |
    | `kill_switch(symbol)` | **Emergency close** all positions for symbol |
- **Helper Functions (`aster_funks.py`)**: Adapted from prior exchange utils; wraps API calls.
  - `ask_bid()` / `get_current_price()`: Fetch best ask/bid or current price.
  - `limit_order()`: Places limit orders; adjustable for symbols (defaults to "big three": likely BTC/USDT, ETH/USDT, etc.).
  - `adjust_leverage()`: Sets leverage via API.
  - `pnl_close()`: Monitors **profit/loss (P&L)**; triggers `kill_switch` if exit conditions met.
  - **Technical Indicators** (using `get_k_lines` + **pandas**):
    | Indicator          | Outputs                              | Notes |
    |--------------------|--------------------------------------|-------|
    | `get_ohlcv()`     | Pandas DataFrame (OHLCV)             | From K-lines |
    | `calculate_atr()` | **Average True Range (ATR)**         | Volatility measure |
    | `bollinger_bands()` | Middle (SMA), **upper/lower bands**, width | BB implementation |
  - **Kill Switches**:
    | Type               | Behavior                             |
    |--------------------|--------------------------------------|
    | `kill_switch`     | Standard emergency close             |
    | `market_kill_switch` | **Market order** emergency close   |
    | `close_all_positions` / `close_all_market` | Account-wide closes |
- **Similarities**: Aster API "highly built off Binance codebase"—endpoints/parameters nearly identical, easing porting.

## Development Tips & Best Practices
- **Bot Loop Essentials**: Every iteration: **cancel_all_orders()** first, then `get_position(symbol)`, place orders.
- **Modular Design**: Use provided functions as building blocks (e.g., buy/sell need ask/bid/price).
- **Adaptation Trick**: Port "nice funks" from other exchanges quickly due to API similarities.
- **Common Pitfalls**:
  - Forgetting to cancel orders before new positions → overlapping exposure.
  - Not checking positions every loop → stale state.
  - Symbol-specific tweaks in `limit_order()` (e.g., precision for "big three").
- **Optimization**: Batch orders (max 5) for efficiency; pre-build indicators like ATR/BB for speed.
- **Coding Style**: Custom wrappers over raw API (mentions using **ccxt** still, but custom here; "codeex" possibly ccxt alternative).

## Tools & Technologies
- **Language**: **Python**.
- **Libraries**:
  - **pandas**: For OHLCV DataFrames and indicators (ATR, Bollinger Bands).
  - Custom: `aster_api.py` (API client), `aster_funks.py` (helpers).
- **Environment**: `.env` for secrets (e.g., via `python-dotenv` implied).
- **APIs/Data**: **Aster exchange REST API** (keys from dashboard); K-lines for historical/real-time data.
- **Comparisons**: Built like **Binance**; speaker uses **ccxt** ("clog code") elsewhere but custom here.
- **Development**: IDE unspecified; Discord for sharing bots/results.

## Actionable Insights
1. **Setup**:
   - Dashboard → Generate API key/secret.
   - `.env`: Add `ASTER_API_KEY` / `ASTER_API_SECRET`.
   - `api = AsterAPI()` → Test connection.
2. **Core Bot Skeleton**:
   ```
   while True:
       cancel_all_orders()
       pos = get_position('BTCUSDT')
       # Logic: if condition, limit_order(side='buy', qty=..., price=ask_bid()['ask'])
       pnl_close()  # Auto-exit on P&L
       time.sleep(1)
   ```
3. **Leverage/Margin**: `adjust_leverage(symbol, leverage=20)`; `change_margin_type(symbol, 'isolated')`.
4. **Indicators**: `df = get_ohlcv(symbol, interval='1m', limit=100)` → `atr = calculate_atr(df)`.
5. **Testing**: Backtest with historical K-lines; simulate loops; validate signatures/timestamps.
6. **Emergency**: `kill_switch('BTCUSDT')` or `close_all_market()`.

## Important Notes & Warnings
- **Risks**: High-leverage perps/funding—**always implement kill switches**. No financial advice; build/test your own edge.
- **Limitations**: Custom code (not official SDK); batch max **5 orders**. Adjust for symbol precision.
- **Caveats**: API like Binance but verify docs. No live trading examples—**backtest rigorously** ("past may work in future").
- **Edge Cases**: Open orders during loops; funding/mark price drifts; isolated vs. cross mismatches.
- **Philosophy**: "Don't just run this—research/backtest/build your edge." Share results in Discord.