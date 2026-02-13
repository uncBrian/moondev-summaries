# Day 56 day 56    hibachi exchange connections.en

*Summary generated from transcript*

---

# Day 56: Hibachi Exchange Connections - Video Summary

## Overview
This video (Day 56 of an algorithmic trading series) demonstrates how to connect to the **Hibachi exchange** (a perpetuals DEX similar to Hyperliquid), set up API credentials, and implement core trading functions via Python wrappers. The goal is to enable bots for buying/selling, position management, and risk controls to farm **points for potential airdrops** (like Hyperliquid's ~6 months ago). Builds on prior videos (e.g., Extended exchange). Emphasizes porting existing bots for "extra alpha" from incentives, while warning about exchange risks. Covers ~259 lines of code across `connections.py` and `nice_funks.py` (API class wrapper). No full code dump in transcript—screenshots encouraged for Quan Elite viewers.

## Key Concepts & Technical Details
Focuses on **API wrappers for essential trading ops** rather than full strategies. Habachi uses **automatic leverage** (quirky: e.g., $100 account auto-leverages to $1,000–$1,500 at ~15x based on balance—not user-set like traditional exchanges). **No fees on limit orders** (advantage for bots).

### Core Functions (in `nice_funks.py` HabachiAPI Class)
- **Buy/Sell Limit Orders** (`buy_limit`, `sell_limit`): Place limit orders (split across code sections). Uses `client.place_limit_order()`. Key for fee avoidance.
- **Get Position** (`get_position(symbol)`): Fetches account positions, filters for specific symbol (e.g., BTC, ETH). Returns `None` if no position. Always call in bots.
- **Get Bid/Ask** (`get_bid_ask(symbol)`): Retrieves current bid/ask prices. Essential for limit pricing and size calcs.
- **Get Order Book Levels** (`get_order_book_levels(symbol)`): Full bids/asks at multiple levels. Avoid placing on exact top bid (add offset).
- **P&L Close** (`pnl_close(symbol, max_loss_pct, profit_target_pct)`): 
  - Risk-first: Always call **first in bot loops**.
  - Gets position → Calculates % PnL vs. entry.
  - Closes via **market order** (`client.place_market_order()`) if exceeds thresholds (e.g., 4% up/down). **Change to limit if preferred**.
  - Quirky Habachi PnL: Accounts for auto-leverage.
- **USD to Asset Size** (`calculate_usd_asset_size(usd_amount, symbol)`): Converts USD to asset qty using bid/ask (e.g., BTC vs. ETH sizes differ).
- **Get Market Leverage** (`get_market_leverage(symbol)`): Fetches auto-leverage for symbol.
- **Get Max Position Value** (`get_max_position_value()`): Account limits.
- **Get Account Info** (`get_account_info()`): Balance, etc.

### Additional Functions (Backup `nice_funks.py`)
- **Buy/Sell Market Orders** (`buy_market`, `sell_market`): `client.place_market_order()` opposites of limits.
- **Cancel Orders** (`cancel_order`, `cancel_all_orders`): Critical for management.
- **Reduce Only**: Mentioned but "doesn't work too well"—avoid.
- **Set Leverage**: Exists but not emphasized (auto-leverage dominates).
- **Round to Step Size** (`round_to_step_size`): Ensures valid order sizes.

No explicit **math/stats**: Implied PnL % = `(current_price - entry_price) / entry_price * position_size * leverage_factor`. Order book parsing for levels.

## Development Tips & Best Practices
- **Connections Setup** (`connections.py`):
  - `load_dotenv()` (no `.example` suffix).
  - `configure_logging()`.
  - `validate_credentials()`: Test login pre-bot.
  - `initialize_connection()`: Simple init.
- **Class Wrapper**: `HabachiAPI` encapsulates client—reusable across bots.
- **Bot Loop Pattern**:
  1. `pnl_close()` **always first** (risk mgmt #1).
  2. `get_position(symbol)`.
  3. Use bid/ask for orders/sizing.
- **Limit Orders Preferred**: Zero fees; offset from top bid/ask.
- **Porting Bots**: Adapt from Hyperliquid/Extended—test small.
- **Pitfalls**:
  - Habachi "quirky" (auto-leverage ≠ manual; test thoroughly).
  - Don't trust exchanges—**small sizes only**.
  - Screenshot code if not in Quan Elite (posted later).
- **Optimization**: Short file (~259 LOC); functions save dev time. Reuse across new exchanges.

**pip install habachi**—exchange-specific lib.

## Tools & Technologies
- **Language**: Python.
- **Libraries**:
  - `habachi` (pip install)—core API client.
  - `dotenv` (implied for `.env`).
- **Files/Structure**:
  | File | Purpose |
  |------|---------|
  | `.env` | `HABACHI_API_KEY`, `ACCOUNT_ID`, `HABACHI_PRIVATE_KEY` (from console; ignore `BUND_API_KEY`). |
  | `connections.py` | Load env, validate, init. |
  | `nice_funks.py` | `HabachiAPI` class w/ all methods. |
- **No APIs/data sources** beyond Habachi (perpetuals like BTC-PERP, ETH-PERP).
- **Environments**: Generic Python (backtesting bot mentioned running in bg).

## Actionable Insights
1. **Setup**:
   - Habachi console → API key, account ID, private key → `.env`.
   - `loadenv()` → `validate_credentials()` → `initialize_connection()`.
2. **Implement Wrapper**:
   - Class init: Pass credentials/client.
   - Test: `api = HabachiAPI(); api.get_position('BTC')`.
3. **Bot Skeleton**:
   ```python
   api = HabachiAPI()
   while True:
       api.pnl_close('BTC', max_loss_pct=0.04, profit_target_pct=0.04)  # Risk first
       pos = api.get_position('BTC')
       if not pos:  # Enter logic
           bid_ask = api.get_bid_ask('BTC')
           size = api.calculate_usd_asset_size(100, 'BTC')  # e.g., $100
           api.buy_limit('BTC', price=bid_ask['bid'] * 0.999, size=size)
   ```
4. **Params**:
   - Thresholds: e.g., 4% loss/profit.
   - Leverage: Auto—query via `get_market_leverage()`.
5. **Testing**:
   - Validate creds → Small paper/live trades.
   - Check positions/PnL every loop.
   - Monitor points earned.

## Important Notes & Warnings
- **Risks**: **Post-FTX skepticism**—**small sizes only**; don't overexpose. Auto-leverage amplifies losses.
- **Limitations/Caveats**:
  - Habachi **quirky**: Non-standard leverage/PnL; test != Binance/etc.
  - Reduce-only unreliable.
  - Points/airdrop hypothesis—not guaranteed.
- **Edge Cases**:
  - No position → `None`.
  - Order book thin → Offset bids.
  - New exchanges incoming (e.g., Trump's team)—adapt fast for alpha.
- **General**: Trade for incentives + PnL. Risk mgmt > all. Code for multiple DEXs = extra alpha vs. CEX like Binance.