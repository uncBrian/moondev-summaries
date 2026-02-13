# d4：   perp dex buys and sell bot [GXWDUOt5Hls].en

*Summary generated from transcript*

---

# Hyperliquid Perp DEX Buy/Sell Bot Summary

## Overview
This video (part of an algo trading bootcamp) provides a **step-by-step guide** to connecting to **Hyperliquid** (a decentralized perpetuals DEX on Arbitrum L2) via MetaMask, funding an account, and building a **Python bot for limit buy/sell orders** on perps (e.g., WHIFFUSDC). Focuses on **versatility** (direct API + CCXT), **safety** (DEX over CEX post-FTX), and **RBI process** (Research → Backtest → Implement with tiny sizes). No strategies provided—use as skeleton after backtesting. Intermediate-level: assumes basic Python/MetaMask knowledge.

## Key Concepts & Technical Details
- **Hyperliquid Setup**:
  - Runs on **Arbitrum One** (add via MetaMask: search "Arbitrum One").
  - Fund with **USDC** (min ~$10 for testing) + **ETH** (~$1 for gas, ~$0.10/tx).
  - Deposit USDC via UI (sign tx), withdraw fast (~5 mins, ~$0.50-1 fee).
- **Trading Mechanics**:
  - **Perpetual futures** (e.g., `WHIFF` symbol).
  - **Limit orders only** (no market orders shown; passive style).
  - **Buy at bid** (lower price, maker rebate potential), **sell at ask** (higher).
  - **Reduce-only**: Prevents flipping positions (e.g., closes long without going short).
- **Core Functions**:
  | Function | Purpose | Key Logic |
  |----------|---------|-----------|
  | `get_sz_decimals_px_decimals(coin)` | Fetches size/price decimals from API. | POST `https://api.hyperliquid.xyz/info` with `{"type": "meta"}` → `universe` → symbol match → `szDecimals`, calc `pxDecimals` from ask string (split('.').[1] len). |
  | `get_ask_bid_l2(symbol)` | Gets L2 book (top ask/bid). | POST `{"type": "l2Book", "coin": symbol}` → `asks[0][0]` (ask), `bids[0][0]` (bid), full L2 data. |
  | `limit_order(coin, is_buy, sz, limit_px, reduce_only=False, account)` | Places limit order. | `exchange.order(coin, is_buy, sz, limit_px, {"ti": "GTC", "reduce_only": reduce_only})` → print response `['data']['statuses'][0]`. |
- **Order Flow Example**:
  ```python
  size = 10  # USDC equivalent
  sz_decimals, px_decimals = get_sz_decimals_px_decimals(coin)
  ask_bid_l2 = get_ask_bid_l2(coin)
  bid, ask = ask_bid_l2[0], ask_bid_l2[1]  # Indices 0/1
  # Buy
  limit_order(coin, True, size, bid, False, account)
  time.sleep(5)
  # Sell (reduce)
  limit_order(coin, False, size, ask, True, account)
  ```
- **Account Signing**: `from eth_account.signers.local import LocalAccount`<br>`account = LocalAccount.from_key(d.private_key)`
- **API Base**: `constants.MAINNET_API_URL` (`https://api.hyperliquid.xyz/`).
- No stats/math: Pure API plumbing for orders.

## Development Tips & Best Practices
- **Config Separation**: `dont_share_config.py` → `private_key = "0x..."` → `import dont_share_config as d` → `secret_key = d.private_key`.
- **Debugging**:
  - **Print everything** (coin, type, size, px, response).
  - Fix iteratively: Typos (e.g., f-string quotes: use `""` outer if `'` inner), missing params (e.g., `sz`), imports (`LocalAccount`).
  - VS Code squigglies highlight undefined funcs.
- **Code Hygiene**:
  - Write by hand (fingers learn before mind).
  - Reuse: Buy/sell skeleton for any perp.
  - Google pip/exact names (e.g., `pip install eth-account hyperliquid-python`).
- **Optimizations**:
  - Bid/ask for fees; reduce_only for safety.
  - Test small → scale after backtest match.
- **Pitfalls**:
  - Decimals mismatch → order reject.
  - Private key exposure (never share/video).
  - Geo-block → VPN (e.g., ExpressVPN).

## Tools & Technologies
- **Wallet/Chain**: MetaMask (Chrome), Arbitrum One.
- **Funding Sources**: CEX (Coinbase/Binance/Ftx? → Arbitrum network), Arbitrum Bridge (avoid ads/scams).
- **Python Libs**:
  - `eth-account` (signing).
  - `hyperliquid-python` (info/exchange/utils).
  - `requests`, `json`, `time`.
  - Skeleton: `ccxt`, `pandas`, `datetime`, `schedule`.
- **Dev Env**: VS Code, new folder (e.g., `hyperliquid_bots`), terminal (Python 3.11+).
- **Docs**: Hyperliquid API (`api.hyperliquid.xyz/info`), CCXT exchanges list.
- **Other**: VPN for access; Discord for code help.

## Actionable Insights
1. **Wallet Setup** (5 mins):
   - Download MetaMask (official, no ads).
   - Create wallet, strong password, **secure seed phrase** (offline).
   - Add Arbitrum One → Switch network.
2. **Fund (10 mins)**:
   - Send ETH/USDC from CEX (select Arbitrum).
   - MetaMask → app.hyperliquid.xyz → Connect → Deposit USDC (sign tx).
3. **Private Key**:
   - MetaMask → Account Details → Show Private Key (password) → Copy `0x...` to `dont_share_config.py`.
4. **Bot Skeleton** (`bot.py`):
   ```python
   import dont_share_config as d
   from eth_account.signers.local import LocalAccount
   # ... imports above
   secret_key = d.private_key
   account = LocalAccount.from_key(secret_key)
   exchange = Exchange(account, constants.MAINNET_API_URL)
   coin = "WHIFF"
   size = 10
   # Define funcs: get_sz_decimals_px_decimals, get_ask_bid_l2, limit_order
   # Run buy/sell as above
   ```
5. **Test**:
   - `python bot.py` → Check UI (open orders → fills → flat).
   - Validate: Prints show bid/ask/order status; no position after cycle.
6. **Deploy**: Loop in while/schedule after backtests.

## Important Notes & Warnings
- **Risks**: **No live trading without profitable backtests** (bots ≠ backtests: slippage/latency). Start $10-20 (relative to you). DEX safer (self-custody), but smart contract/hack risks.
- **Limitations**: Harder than CCXT (manual decimals/L2). Geo-restricted (VPN). Min sizes/fees. No strategies—**RBI only**.
- **Edge Cases**:
  - Withdrawal pending (refresh, ~5 mins).
  - Network busy/high prices (still cheap gas).
  - Negative positions from math errors → Use reduce_only.
  - Typos bugs normal (3.5yr dev still hits them).
- **Philosophy**: Versatility > loyalty (CEX risky). Research/backtest first (avoid early losses). Community/Discord for help. Code in Dropbox for reference.