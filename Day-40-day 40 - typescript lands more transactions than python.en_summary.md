# Day 40 day 40   typescript lands more transactions than python.en

*Summary generated from transcript*

---

# Video Summary: Day 40 - TypeScript Lands More Transactions Than Python (Solana Trading Bot)

## Overview
This video documents the speaker's conversion of a Python-based Solana trading bot (`nice_funks.py`) to TypeScript (`nice_funks.ts`) within the **Eliza framework** (a TypeScript-built AI agent framework). The bot, called **easy_bot.ts**, acts as a "commander" for strategic trading actions on Solana (e.g., copy bots, snipers). Key insight: **TypeScript achieves near-100% transaction landing rate** vs. low success in Python, possibly due to speed or efficiency. The bot supports chunked buys/sells to handle low-market-cap tokens, avoiding slippage/sandwich attacks. It's useful for humans or AI agents. Full code will be posted in "Quant Elite" community; screenshots recommended for viewers.

**Core Philosophy**: AIs "know everything," including all languages—overcome biases (e.g., "Python-only") by directing AI for quick conversions/learning.

## Key Concepts & Technical Details
### Trading Strategies & Algorithms
- **Chunk Buy/Sell (marketBuyChunk, chunkKill, executeMarketSells)**: Breaks large orders into small pieces to avoid impacting low-MC Solana tokens. Loops until filled (e.g., up to 97% fill rate). Uses Jupiter for quotes/swaps.
- **Stop-Loss (Action 2)**: Monitors price continuously; if below threshold, **chunk sells** entire position on-chain.
- **Breakout (Action 3)**: Simple threshold-based entry—buys if price > X (loops until filled or stopped). Checks if position already filled before opening multiple orders.
- **Market Maker (Action 5)**: Buys if price < X, sells if price > Y. Utilizes chunk kill for exits and elegant entry for buys.
- **Elegant Entry**: Monitors for buys **only under target price** in small chunks. Opens multiple orders per time interval; checks for over-buy/position fill. Adjustable for over-buy risks.
- **Position Management**: `getPosition`, `updatePosition`—tracks holdings, batches wallet/token queries. `executeMarketSells` handles open orders per close.

### Technical Implementations
- **Main Flow (easy_bot.ts)**:
  - CLI prompt: Select **action** (0: close pos via chunk kill loop; 1: open buy pos; 2: stop-loss; 3: breakout; 5: market maker). No action 4.
  - Imports config.ts and nice_funks.ts; uses `console.log` (not `print`).
  - Loops actions until position closed/filled.
- **Data Fetching (nice_funks.ts)**:
  - `getData(address: string, daysBack: number, timeFrame: string)`: Fetches OHLCV from Bird Eye API; adds **indicators** (OHLCV + custom). CamelCase (vs. Python snake_case). Essential for all algos.
  - `tokenPrice(token: string)`: Bird Eye API for current price.
  - `fetchWalletHoldings(wallet: string)` / `fetchWalletHoldingSingle(wallet: string, tokenMint: string)`: Solana wallet balances (full or single token, e.g., WHIFF holdings).
- **Swaps & Execution**:
  - `marketBuy`: Jupiter quote → VersionedTransaction → send (high success in TS).
  - `marketSell`: Opposite of buy; more verbose in TS.
  - All async/await with try-catch error handling.
- **TypeScript Specifics**:
  - **Strict Typing**: Interfaces (e.g., `{ high: number, low: number, ma: number | null }`); built-in docs.
  - **Imports**: Precise (e.g., `import { Connection, PublicKey, VersionedTransaction } from '@solana/web3.js'`). No wildcard like Python.
  - CamelCase functions (e.g., `getData`).

### Math/Stats/Quantitative Methods
- No explicit formulas; relies on **thresholds** (e.g., price > X for breakout, < stopLossPrice).
- Indicators added to OHLCV (unspecified, e.g., MA?); position size in **USD** (e.g., `positionSizeUsd`).
- Fill targeting: **97%** min (configurable).
- Slippage: Configurable % (e.g., 2% tight, 9% loose).

## Development Tips & Best Practices
- **AI-Driven Learning**: Query AI for TS syntax (e.g., "examples of resolve/pointers", camelCase). Conversion from Python was "pretty simple" despite speaker's Python bias.
- **Chunk Everything**: Small orders on Solana to avoid MC impact/slippage.
- **Config-Driven**: Externalize params (symbol, wallet, size, slippage) in `config.ts` for flexibility.
- **Type Safety**: Define types/interfaces upfront; handles nulls (e.g., `number | null`).
- **Error Handling**: Ubiquitous try-catch; air handling in fetches/swaps.
- **Pitfalls to Avoid**:
  - Loose imports → TS errors.
  - Large orders/high slippage → **sandwich attacks** (MEV bots exploit).
  - Over-buy in multi-order entries → Add adjusters.
  - Real keys in code → Use `dontshare.ts`.
- **Optimizations**:
  - TS tx speed: Near-100% land rate (test vs. Python copy/sniper bots).
  - Batch queries (e.g., `batchWalletTokenSingle`).
  - Loop checks: Always verify position filled before new orders.

## Tools & Technologies
- **Languages/Frameworks**: **TypeScript** (primary); port from Python. **Eliza framework** (AI agents).
- **Solana Libs**: `@solana/web3.js` (Connection, PublicKey, VersionedTransaction).
- **APIs/Data**:
  - **Bird Eye**: Prices (`tokenPrice`), OHLCV (`getData`), wallet holdings.
  - **Jupiter**: Swap quotes/exec (marketBuy/sell).
  - **Helius/Anchor**: RPC/endpoints (possibly redundant).
- **Dev Env**: Node.js/TS runtime; CLI execution (`ts-node easy_bot.ts?` implied).
- **Security**: `dontshare.ts` for keys (Bird Eye API, Solana keypair)—**AI road to security warning**.

## Actionable Insights
1. **Setup**:
   - Create `dontshare.ts`: Export API keys, endpoints, Solana keypair.
   - `config.ts`: Set `symbol`, `walletAddress`, `positionSizeUsd`, `slippage` (e.g., 0.02), `stopLossPrice`, `breakoutPrice`, `high/low` thresholds, `ordersPerClose/Open`.
2. **Run Bot**:
   - `node easy_bot.ts` (or ts-node).
   - Input action: `0` (close/chunk kill), `1` (open buy), `2` (stop-loss), `3` (breakout), `5` (market maker).
3. **Customize**:
   - Adjust fill % (97%), orders per interval.
   - Add indicators to `getData`.
4. **Testing**:
   - Monitor `console.log` for positions/logs.
   - Test small sizes; watch tx landing (TS advantage).
   - Simulate: Use fake keys first.

## Important Notes & Warnings
- **Risks**: **Sandwich attacks** on large orders/high slippage (>2% risky); stay small. Solana MEV unethical/unpredictable.
- **Limitations**: TS more verbose than Python; speaker still learning (relies on AI). Tx success may be market-dependent (not purely TS).
- **Caveats**: No action 4; future params (e.g., 777s as placeholders). On-chain only—gas/speed critical.
- **Edge Cases**: Low liquidity (chunk helps); null prices (typed handling); over-buy in multi-orders.
- **Security**: **Never share real keys**; `dontshare.ts` for prod.
- **General**: Bot for strategic use (not HFT); test thoroughly—**not financial advice**.