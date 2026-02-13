# Day 55 day 55    extended exchange nice funcs.en

*Summary generated from transcript*

---

# Summary: "Day 55 - Extended Exchange Nice Funcs"

## 1. Overview
This video introduces **Extended Exchange**, a new **perp DEX** (perpetual futures decentralized exchange) similar to Hyperliquid. The speaker highlights its ease of global access (no VPN always needed), potential **hidden alpha** from new exchanges (e.g., anomalies as per Jim Simons), and shares a complete **"nice funks" Python file** with essential API wrapper functions for connecting, placing orders, managing positions, risk (P&L checks), and market data. The goal is to provide "plumbing" code to save 1-2 weeks of development time for building trading bots. No full strategies are detailed—focus is on core functions tested in live bots. Assumes Python environment; code will be dropped in Quant Elite/Goldmine communities.

## 2. Key Concepts & Technical Details
- **Exchange Traits**: Perp DEX on **Starknet** (uses **ZK Sync/Starknet signatures**—every order requires a fresh signature). Login via **MetaMask** (like Hyperliquid). New exchanges offer **anomalies/edges**; test docs for alpha.
- **Trading Primitives**:
  - **Limit Orders**: Place via SDK with `order_side` (buy/sell), rounded price, size. Calls `place_order()`.
  - **Market Orders**: Similar to limit but uses market price.
  - **Helpers**: `buy_limit()`, `sell_limit()`—pass side, price, size.
  - **Close Position**: Market-price opposite order (sell to close long; buy to close short). Always **cancel all orders first**. Calculates exact size from position info.
  - **Cancel**: Single `cancel_order()` or `cancel_all_orders()` (critical to avoid doubles).
  - **Leverage**: `set_leverage(leverage_value)`—e.g., update per symbol.
- **Position/Risk Management**:
  - **Get Positions**: Loop through all; extract entry price, P&L %, size, long/short (check `size > 0` for long).
  - **P&L Check & Close**: On every bot loop, compare unrealized P&L to **profit target** or **max loss**. If hit, trigger `close_position()`.
  - **Position Size in USD**: `position_size_usd(symbol)`—multiplies position size × current price (bid/ask).
- **Market Data**:
  - **Order Book/Ticker**: `get_order_book()`, `get_ticker()` → extract **bid/ask** (best or Nth level, e.g., 11th bid: `get_bid(level=11)`).
  - **OHLCV/Market Stats**: `get_ohlcv()`, `get_market_stats()` (open, high, low, close, volume).
  - **Markets List**: `get_markets()`—many good pairs (focus on majors).
- **Sizing/Calculations**:
  - **USD to Asset Size**: Hardcoded for **BTC, ETH, SOL** (accounts for decimals, min sizes, price). E.g., `$100 BTC` ≠ `$100 ETH`. Formula: `size = usd_amount / price` (adjust decimals).
    - Dynamic potential: Query decimals/min sizes per symbol.
  - **Percent Balance**: E.g., 95% of balance → `usd_amount = percent * balance; size = usd_to_size(usd_amount)`.
  - No explicit formulas shown; basic arithmetic (e.g., P&L % from positions, rounding prices).
- **Connection Flow**:
  1. Prefix keys: **`X10_`** (private/API key), **`XT10_`** (public key), vault ID.
  2. `create_stark_perpetual_account(keys)`.
  3. `create_trading_client()`, keep session alive (loop).
  4. Event loop + signing (`create_signature(payload)` for Starknet).

## 3. Development Tips & Best Practices
- **Coding Tricks**:
  - Prefix keys correctly (saves headaches—transcript quirk).
  - **Always cancel orders before new ones** (avoids double orders → account wipeout).
  - **Prints everywhere** for debugging (positions, P&L, sizes).
  - **Run bots in USD base**: Convert via bid/ask for consistent sizing.
  - **Nth-Level Bids/Asks**: Avoid front-running; e.g., 5th/6th/11th bid for better fill odds.
  - Hardcode majors first (BTC/ETH/SOL); extend dynamically for alts (decimals/min sizes).
  - **Loop P&L checks**: Every iteration—close if profit/loss targets hit.
- **Best Practices**:
  - Build on this "plumbing" (nice funks)—focus on strategies.
  - Test new exchanges/docs for edges.
  - Use helpers (buy_limit etc.) for readability.
  - Keep session active (loop); recreate signatures per order.
- **Pitfalls to Avoid**:
  - No key prefix → connection fails.
  - Double orders without cancels → rapid losses.
  - Ignore positions/orders before trading → extras.
  - Leverage without checks → amplified losses.
- **Optimizations**:
  - Screenshot/recopy code; AI can extend (e.g., dynamic sizing).
  - Reuse across bots (speaker's pattern).

## 4. Tools & Technologies
- **Language**: **Python**.
- **Libraries/Frameworks**:
  - **extended-sdk**: `pip install extended-sdk` (Google for exact; core for orders/client).
  - Standard imports (not listed explicitly: likely `asyncio` for event loop, `starknet` for signatures).
- **APIs/Data**:
  - Extended Exchange API (Starknet-based).
  - Keys/Vault ID from dashboard (post-MetaMask login).
- **Environments**:
  - Quant Elite/Goldmine (code drops).
  - `.env` for keys/vault (e.g., `X10_PRIVATE_KEY=...`).
  - Live testing (speaker runs bots).

## 5. Actionable Insights
- **Setup Steps**:
  1. Sign up/login Extended Exchange (MetaMask).
  2. Get keys/vault ID; prefix `X10_` (private), `XT10_` (public).
  3. `pip install extended-sdk`.
  4. Copy **ExtendedExchangeAPI class** (init with public_key, vault_id).
  5. Initialize: `account = create_stark_perpetual_account(...)`; `client = create_trading_client(...)`; event loop + session keeper.
- **Key Function Calls** (plug into bots):
  | Function | Params | Use |
  |----------|--------|-----|
  | `place_limit_order(side, price, size)` | buy/sell, float, float | Core limit. |
  | `buy_limit(price, size)` / `sell_limit(...)` | - | Helpers. |
  | `cancel_all_orders()` | None | Pre-trade safety. |
  | `get_positions()` / `get_position(symbol)` | Symbol opt. | Risk check. |
  | `pnl_close(profit_target, max_loss)` | Floats (%) | Auto-exit. |
  | `close_position(symbol)` | Symbol | Opposite market order. |
  | `get_bid(level=1)` / `get_ask(level=1)` | Int (1=best) | Pricing. |
  | `usd_to_size(usd_amount, symbol)` | USD, 'BTC'/'ETH'/'SOL' | Sizing. |
  | `set_leverage(leverage, symbol)` | Int/float, symbol | Leverage. |
- **Testing**:
  - Speaker tested live (bots running).
  - Check responses/prints; validate fills/P&L.
  - Start small (no leverage); monitor order book.

## 6. Important Notes & Warnings
- **Risks**: **High leverage** amplifies losses; **double orders** can "lose your whole account quickly." Always cancel first. New exchanges = untested (anomalies but risks).
- **Limitations/Caveats**:
  - Smaller exchange: Focus majors (BTC/ETH/SOL hardcoded); alts need decimal/min size tweaks.
  - Starknet quirks: Per-order signatures, session loops.
  - No endorsement—**DYOR**, test yourself.
  - Global access easy, but **VPN sometimes needed**.
- **Edge Cases**:
  - Unfilled orders → cancel + replace.
  - Position sizing mismatches (use bid/ask, exact calcs).
  - No position? Skip closes.
  - Price rounding mandatory for orders.