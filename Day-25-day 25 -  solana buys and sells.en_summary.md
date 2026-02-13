# Day 25 day 25    solana buys and sells.en

*Summary generated from transcript*

---

# Day 25: Solana Buys and Sells - Video Summary

## Overview
This video (Day 25 of a series) introduces **Solana-based algorithmic trading infrastructure**, focusing on **buying, selling, and monitoring positions** for high-volatility memecoins/tokens via a custom **sniper bot**. The speaker shares 2-3 months of development work, emphasizing **experimental, risky Solana trading** (e.g., tokens pumping 6,000% overnight via Dexscreener/Birdeye). No full bot tutorial—instead, core **easy.py CLI interface** and supporting functions for transitioning from manual to algo trading. Covers **chunked buys/sells** to handle Solana's unreliable txns, Jupiter swaps (0% API fees), and live P&L results (volatile: $200 → $651 peak $2k). Code shared in "Quant Elite" section; philosophy: provide building blocks for viewers to innovate algorithms.

## Key Concepts & Technical Details
- **Trading Strategies/Techniques**:
  - **Sniper Bot**: Buys promising tokens on-chain early; no specific alpha shared (speaker admits "haven't quite figured it out"), but uses elements like rapid buys on pumps.
  - **Chunked Buying**: Splits USD size (e.g., $350) into small increments (e.g., $7/order) across **multiple orders per open** (default 5) with sleeps (1-5s between) to overcome Solana txn failures.
  - **Chunked Selling (Chunk Kill)**: Sells position in pieces (e.g., 10k USD chunks) over time (configurable sleep, e.g., 5-500s) to avoid slippage/market impact.
  - **CLI Inputs** (easy.py):
    | Input | Action |
    |-------|--------|
    | 0 | Close position (chunked) |
    | 1 | Open/buy position (chunked, looped retries) |
    | 2 | ETH SMA trade (be long if price > SMA, short if <; placeholder) |
    | P&L | Monitor positions |
    | Close/Watch | Balance-based closes (lowest/highest balance targets) |
  - **Slippage Handling**: Configurable (e.g., 199 = 1.99%; 500=5%; 5000=50%) via Jupiter; **open_order_slippage** separate for initial orders.
  - **Position Monitoring**: `get_position()` fetches token balance from wallet holdings.

- **Technical Implementations & Code Approaches**:
  - **Main File**: `easy.py` – Simple loop: `while buy_input == X: execute_action()`.
  - **Utils File**: `nice_funks.py` (modular functions called via `n.get_position()`, etc.):
    | Function | Description | Key Logic |
    |----------|-------------|-----------|
    | `get_position(symbol)` | Fetches token balance. Calls `fetch_token_single()` → `fetch_wallet_holdings_single(wallet)`. | Filters holdings by token mint; returns float amount. |
    | `chunk_kill(symbol)` | Sells full position in chunks. | Loops while position > 0: calc chunk size → `market_sell()` x3 per chunk (oversell-safe). Sleep configurable. |
    | `market_sell(token_amount, slippage)` | Jupiter API swap (token → SOL). No Birdeye needed. | POST to Jupiter quote/swap; retries on fail. Uses HTTP client (free RPC). |
    | `market_buy(usd_size, slippage, orders_per_open)` | Loops `orders_per_open` buys + retries (e.g., 5x loop, sleep 30s, repeat). | Calc `inputMint=SOL`, `outputMint=token`; POST Jupiter; chunks via small USD/order. |
    | `token_price(mint)` | Fetches price via Birdeye. | Simple GET. |
    | `round_down(amount, decimals)` | Truncates to token decimals. | `amount // 10**-decimals`. |
    | `get_decimals(mint)` | Fetches token decimals. | Birdeye RPC. |
    | `fetch_wallet_holdings_single(wallet)` | All wallet tokens/balances. | Birdeye API (requires key). |
  - **Jupiter Integration**: Direct API calls for 0% fees (vs. 0.1% UI). Quote → Swap endpoints; handles slippage in params.
  - **Txn Failure Handling**: Spam orders (e.g., 5x per open) + full retries; Solana ≠ CEX/PerpDEX (most orders fail).
  - **No Formulas/Math**: Pure execution; mentions SMA for ETH placeholder (price > SMA → long).

- **No backtesting** emphasized (Solana data limitations).

## Development Tips & Best Practices
- **Start Simple**: Build `easy.py` first (buy/sell/monitor) as bot foundation; transition manual → algo seamlessly.
- **Modularize**: Separate utils (`nice_funks.py`) for reuse across bots.
- **Chunk Everything**: Avoid max buys/sells; use increments + sleeps for low impact.
- **Retry Loops**: `for i in range(orders_per_open): market_buy(); sleep(1)` + outer retry loop (30s sleep).
- **Config-Driven**: YAML/JSON config for symbols, contract addresses, USD_size, max_order_size, sleeps, slippage, orders_per_open.
  - Example: Mark active symbols; paste mint → symbol.
- **Free-First**: Use public RPC (`https://api.mainnet-beta.solana.com`) initially; no RPC needed for Jupiter buys/sells.
- **Oversell-Safe**: Market_sell allows slight oversell (fails harmlessly).
- **Pitfalls Avoided**:
  - Don't max buy/sell (slippage/volatility).
  - Handle Solana unreliability (no CEX guarantees).
  - Test chunks on small sizes.
- **Optimization**: Upgrade RPC for high volume (looping txns error less).

## Tools & Technologies
- **Languages/Frameworks**: Python (CLI scripts).
- **APIs/Data Sources**:
  | Tool | Purpose | Cost/Notes |
  |------|---------|------------|
  | **Jupiter API** | Swaps (buy/sell). | Free (0% fees via API). |
  | **Birdeye API** | Wallet holdings, prices, decimals. | ~$200/mo (speaker dislikes; working on QuickNode alt). |
  | **Dexscreener** | Token discovery (mentioned). | Free. |
- **RPC Providers**:
  | Provider | Cost | Notes |
  |---------|------|-------|
  | `https://api.mainnet-beta.solana.com` | Free | Start here; used 6mo for sniper. |
  | **QuickNode** | $10/mo | Preferred; more txns; simple signup. (Anchor alternative: expensive). |
- **Dev Env**: VSCode implied (screen shares); no specific libs named (std HTTP/JSON assumed; solana-py? inferred).
- **Wallet**: Solana wallet (private key in config?).

## Actionable Insights
1. **Setup**:
   - Create `config.yaml`: Add `symbol: AS`, `contract_address: <mint>`, `usd_size: 350`, `max_order_size: 7`, `sleep_between_orders: 1`, `slippage: 199`, `orders_per_open: 5`, `transaction_sleep: 1`.
   - RPC: `rpc_url = "https://api.mainnet-beta.solana.com"` (or QuickNode).
   - Birdeye: Optional key for positions/prices.

2. **Implement Buy (Input 1)**:
   ```
   while buy == 1:
       for _ in range(orders_per_open):
           market_buy(usd_size / increments, slippage)
           sleep(sleep_between_orders)
       sleep(30)  # Retry loop
   ```

3. **Implement Close (Input 0)**:
   ```
   while buy == 0 and position > 0:
       chunk_size = min(max_order_size, position_value)
       market_sell(chunk_size, slippage)  # x3 attempts
       sleep(config_sleep)
   ```

4. **Test**: Run `python easy.py`, input 0/1 on testnet/small sizes; monitor P&L.
5. **Scale**: Add QuickNode RPC; loop for aggression.
6. **Customize**: Batch tokens (future); ETH SMA via external data.

## Important Notes & Warnings
- **High Risk**: Solana experimental/volatile (P&L: $200→$651, peaked $2k, dipped $150); "very dangerous," not like robust perpDEX (e.g., dYdX/Hyperliquid).
- **No Backtesting**: Can't historical-test; live-only.
- **Costs**: Birdeye $200/mo (share keys?); QuickNode $10/mo scales better.
- **Edge Cases**:
  - Txn fails common (80%+); rely on multi-order spam.
  - Oversell harmless; undersell → retry.
  - Mainnet only (`api.mainnet-beta.solana.com`).
  - Wallet holdings slow/expensive without alt.
- **Caveats**: Speaker's 4th year quant dev ("not perfect"); code for education—**test thoroughly**. No criminal/illegal token advice. Future videos: P&L close, watch, token batch (5-9 inputs). Code in Quant Elite (screenshot if needed).