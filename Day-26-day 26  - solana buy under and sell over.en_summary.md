# Day 26 day 26    solana buy under and sell over.en

*Summary generated from transcript*

---

# Summary: "Day 26: Solana Buy Under and Sell Over" – easy.py Trading Script

## Overview
This video (Day 26 of a series) demos **`easy.py`**, an interactive Python script for **on-chain Solana trading** focused on meme coins. Users input numbers (e.g., `0` to close, `1` to buy, `2` for ETH signal trade, `5` for market maker) to execute strategies. Core theme: **simple building blocks** (close, buy, ETH signals, P&L monitor, pseudo-market maker) for custom algos. Emphasizes **chunked entries/exits** to avoid slippage on illiquid tokens. Builds on prior videos (e.g., zero/one functions). All on Solana via Jupiter swaps; ETH as market barometer.

## Key Concepts & Technical Details
### Trading Strategies & Algorithms
- **Option 0: Close Positions** (`close_all()`): Fetches wallet holdings, closes all non-SOL/USDC positions via `chunk_kill()`.
- **Option 1: Open Position** (`buy()`): Market buy on config token (e.g., meme like "shark") using `elegant_entry()`.
- **Option 2: ETH Trade** (ETH as proxy for meme coin signals):
  - Fetch ETH OHLCV candles (e.g., via Hyperliquid).
  - Compute **SMAs** (e.g., 20-period and 40-period on close prices; note: minor mismatch mentioned, use 41 for 40 SMA).
  - **Logic**:
    ```
    if current_ETH_price > last_SMA_row:
        elegant_entry(token)  # Enter meme coin long
    else:
        close_all_positions()  # Chunk kill holdings (skip SOL/USDC)
    ```
  - Loops until fully entered; ETH barometer assumption (bullish > SMA, bearish < SMA).
- **P&L Close** (`pnl_close()`): Monitors **total wallet USD value** (sum of holdings > $2 USD).
  - WIP kill switch: Close if below `lowest_balance` or above `target_balance`.
  - Differs from Hyperliquid P&L (wallet-total vs. per-position).
- **Pseudo-Market Maker (Buy Under / Sell Over)** (main focus; input `5`):
  - Config params: `market_maker_buy_under` (e.g., 0.004), `market_maker_sell_over` (e.g., 0.01), `usd_size` (target position USD), `chunk_size` (e.g., $5k/order).
  - **Core Loop Logic**:
    ```
    pos_usd = get_position(token)['usd_value']
    token_price = get_token_price(token)

    if token_price > sell_over:
        chunk_kill(token)  # Exit fully
    elif token_price < buy_under and pos_usd < usd_size:
        elegant_entry(token, max_price=buy_under)  # Accumulate in chunks
    ```
  - **Purpose**: Accumulate large positions (e.g., $1M) without spiking price; auto-exit on targets. Not true MM (no bid/ask stacking).

### Technical Implementations & Code Approaches
- **Elegant Entry** (`elegant_entry(max_price=None)`):
  - Loops: `get_position()` → `get_token_price()` → `market_buy(chunk_size)` until target filled.
  - Caps buys under `max_price` (prevents chasing).
- **Chunking** (in `elegant_entry`, `chunk_kill`):
  - Splits large orders (e.g., $1M → $5k chunks) to minimize impact.
- **Core Functions**:
  | Function | Description |
  |----------|-------------|
  | `get_position(symbol)` | Fetches wallet holdings via `fetch_wallet_holdings()`; filters >$2 USD; returns DF with USD values. |
  | `get_token_price(symbol)` | RPC fetch current price. |
  | `market_buy(quote_amount)` | Jupiter swap (USDC → token); handles quote RPC, decimals. |
  | `market_sell(token_amount)` | Jupiter swap (token → USDC); symmetric to buy. |
  | `chunk_kill(symbol)` | Loops `get_position()` → `market_sell(rounded_amount)` until zeroed. |
  | `round_down(amount, decimals)` | Formats token amounts (e.g., for low-decimal tokens). |
  | `get_decimals(symbol)` | Infers order precision. |
- **Data Processing**:
  - ETH: `get_eth_df(sma_windows=[20, 40])` → pandas rolling SMA on close.
  - `df['sma_20'] = df['close'].rolling(20).mean()`
  - Last row: `last_sma = eth_df.iloc[-1]['sma_20']`

### Mathematical/Statistical Concepts
- **SMA**: Rolling mean on close prices; compares current price to latest SMA value.
- **Position Sizing**: `size_needed = (usd_size - pos_usd) / token_price`; chunked.
- No advanced stats; simple thresholds.

## Development Tips & Best Practices
- **Chunk Everything**: Never single large orders on memes → 100% pumps. Use `$5k` chunks.
- **Loop Slowly**: `while` in entries prevents oversizing.
- **Sell First**: Check exit conditions before buys.
- **Wallets**: Separate per-strategy (e.g., meme-only wallet).
- **Configs**: Token, RPCs, thresholds in `config.py`.
- **Pitfalls**:
  - Slippage on illiquid tokens.
  - Rate limits (switch RPCs).
  - Birdeye dependency ($200/mo; share or migrate to RPCs).
- **Optimizations**:
  - Easy RPC swaps (QuickNode → Helius).
  - Print P&L/positions for monitoring.
  - Build on primitives: Mix for custom algos.

## Tools & Technologies
- **Languages/Libs**:
  - Python (pandas for SMAs).
  - Birdeye API (prices/holdings; migrating to RPC-only).
- **Platforms/APIs**:
  - **Swaps**: Jupiter (most tokens; Radium WIP).
  - **Data**: Hyperliquid (ETH OHLCV), Coinbase alt; Discord "unlimited data folder".
  - **RPCs**: QuickNode (paid), Helius (free beta, favorite; low limits), Anchor (free).
- **Env**: `easy.py` (interactive input); VSCode-like (Ctrl+Enter runs).

## Actionable Insights
1. **Setup**: Config token (e.g., "shark"), wallet, `buy_under=0.004`, `sell_over=0.01`, `usd_size=1e6`, `chunk_size=5000`.
2. **Run ETH Trade**:
   - Input `2` → Fetches ETH → SMA check → Buy/close meme.
3. **Run Market Maker**:
   - Input `5` → Infinite loop on thresholds.
4. **Implement P&L Kill**:
   ```
   if total_usd < lowest_balance or total_usd > target_balance:
       chunk_kill_all()
   ```
5. **Test**:
   - Print statements (P&L, prices).
   - Dry-run loops.
   - Monitor wallet on Solscan/Jupiter.

## Important Notes & Warnings
- **Risks**: **High volatility** in memes; slippage on chunks still possible; ETH proxy not foolproof (customize SMAs).
- **Limitations**:
  - Jupiter ≠ Radium (WIP).
  - Wallet-total P&L (trickier per-pos).
  - Birdeye costly (RPC migration incoming).
  - Not sophisticated MM (no inventory stacking).
- **Edge Cases**:
  - Holdings <$2 ignored.
  - Rate limits → Failed orders.
  - SMA mismatch (e.g., 20/40 → use 41).
  - Low liquidity → Wait hours/days for thresholds.
- **Caveat**: Educational; **test small**. "Buy under saved me money" – but no guarantees. Use own ideas.