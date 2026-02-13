# Day 51 day 51   quick buy and sell with less fees.en

*Summary generated from transcript*

---

# Quick Buy/Sell Bot on Solana - Video Summary (Day 51)

## Overview
This video demonstrates a **simple, single-file Python bot** for **quick market buys and sells** of Solana tokens, designed for sniping new launches (e.g., Trumpcoin) with **minimal fees** compared to tools like axiom.trade (which charges ~1% entry + additional fees). The bot monitors a `token_addresses.txt` file: paste a token address and save to **buy immediately** at a predefined dollar size; add **"X" or "C"** (space-separated) after the address to **sell the position**. It's positioned as a "tool in the shed" for edge cases, not a primary strategy—emphasizes **RBI system** (research, backtesting, historical patterns) over frequent sniping, which borders on gambling. Full code is on GitHub (Quant Elite members); video scrolls through it for replication. Built for speed, not optimization, on competitive Solana days.

## Key Concepts & Technical Details
- **Core Strategy**: **Manual-trigger market sniping** via file monitoring—no auto-detection. Swaps **USDC/SOL ↔ token** using market orders. Ensures ~**90% position fill** for buys before confirming success.
- **Position Detection**:
  - `fetch_wallet_token_single(wallet_address, token_mint)`: Queries **Birdeye API** to fetch wallet token balance. Converts to Pandas DataFrame for parsing. Handles API errors with try/except.
  - Extracts **decimals** from token metadata for precise amount calculations.
- **Trading Execution**:
  - `market_buy(token_mint, amount_usd)`: Executes swap via Solana RPC. Supports **buys_per_batch** (e.g., 1-3 parallel buys) to spam transactions in high-competition scenarios.
  - `market_sell(token_mint)`: Similar, with **sells_per_batch** for full position liquidation (multiple sells ensure complete exit, as excess sells harmlessly fail).
  - No explicit formulas, but **slippage** and **priority_fee** (lamports) control execution:
    - Higher slippage/priority for early tokens.
    - Retries via **max_retries** and **check_delay** (polling intervals).
- **File Processing Logic**:
  - Monitors `token_addresses.txt` in same directory.
  - Line format:
    | Action | Example |
    |--------|---------|
    | Buy | `ABC123...` (token address only) |
    | Sell | `ABC123... X` or `ABC123... C` |
  - Processes newest tokens; ignores if not X/C (assumes buy).
- **No advanced math/stats**: Pure execution focus—position size as % of target (90% threshold configurable).

## Development Tips & Best Practices
- **Single-File Design**: All in one Python file for **fast startup/execution**—ideal for occasional use.
- **Spamming Technique**: 
  - **buys_per_batch >1**: Retry buys in parallel during congestion (e.g., Solana competition days).
  - **sells_per_batch >1**: Always use multiples (e.g., 5) for sells—guarantees fast full close without overcomplicating.
- **Error Handling**: Try/except everywhere (API, RPC, swaps). **Check position post-buy** (90% fill) before logging success.
- **Configurability**: Top-of-file or `.env` vars for tuning—no hardcoding.
- **Pitfalls to Avoid**:
  - Don't overuse—leads to "hand trading" habits.
  - Test in low-competition; increase params only when needed (e.g., buys=1 usually suffices).
  - Birdeye API key required; RPC failures common in high load.
- **Optimization**: "Quick enough" as-is; potential for faster RPC/Jupiter integration. **Write code by hand** to learn (fingers > copy-paste).
- **Reusable Components**: Extract `market_buy/sell`, `fetch_wallet_token_single`, `get_decimals` for other algos.

## Tools & Technologies
- **Languages/Libraries**:
  - **Python** (single file).
  - **Pandas**: "#1 algo trading library" for DataFrame parsing of Birdeye responses.
- **APIs/Data**:
  - **Birdeye API**: Wallet positions (`fetch_wallet_token_single`), decimals. Key from `.env`.
  - **Solana RPC**: **Helas** (best per speaker; alternatives: QuickNode, Ankor).
- **Swaps**: Unspecified aggregator (likely Jupiter/Solana Program Library via RPC)—market orders only.
- **Inputs**: `.env` for keys/URLs; `token_addresses.txt` for triggers.
- **No backtesting/UI**: Pure CLI bot; run via terminal.

## Actionable Insights
1. **Setup**:
   - Clone/adapt code from GitHub (Quant Elite) or recreate per video scroll.
   - Add to `.env`: `BIRDEYE_KEY`, `RPC_URL` (Helas), `WALLET_ADDRESS`, `USDC_MINT`.
   - Config vars (top of file): `DOLLAR_SIZE` (e.g., test amount), `SLIPPAGE`, `PRIORITY_FEE`, `CHECK_DELAY`, `MAX_RETRIES`, `BUYS_PER_BATCH=1`, `SELLS_PER_BATCH=5`.
2. **Run Bot**:
   - Execute Python script → monitors file continuously.
   - Edit `token_addresses.txt`: Paste address → Save → **Instant buy**.
   - For sell: `address X` → Save → **Instant full sell**.
3. **Testing**:
   - Use small `DOLLAR_SIZE`; simulate with known tokens.
   - Monitor logs for position fill (90%), retries.
   - Tune in competition: ↑ slippage/priority/buys_per_batch.
4. **Integration**: Embed functions into larger bots for hybrid (e.g., auto-snipe + quick manual).

## Important Notes & Warnings
- **Risks**:
  - **High-risk gambling**: For new/volatile tokens; no research/backtesting—prefers RBI over this.
  - **Competition**: Buys fail in congestion (e.g., video demo); Solana "pretty competitive."
  - **Fees/Slippage**: Low vs. axiom.trade, but priority fees add up; early tokens need high slippage.
  - **Execution Risk**: No position → no sell; 90% fill threshold may miss partials.
- **Limitations/Caveats**:
  - **Manual only**: No auto-launch detection; for texted tips (e.g., "Trump token launched").
  - **Not for daily use**: "Closer to hand trading"; keep "live while on computer."
  - **Edge Cases**: No position found (logs error); multiple lines (processes new); C/X interchangeable (C=close, X=easier).
  - **Dependencies**: Birdeye rate limits? RPC reliability varies (Helas best).
- **Philosophy**: Algo edge = tools for **every scenario**; others pay high fees on axiom.trade. Use sparingly; build on it (e.g., spam logic in other bots).