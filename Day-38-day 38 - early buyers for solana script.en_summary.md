# Day 38 day 38   early buyers for solana script.en

*Summary generated from transcript*

---

# Summary: "Day 38 - Early Buyers for Solana Script"

## 1. Overview
This video demonstrates a **Python script** for identifying **early buyers** (first-day purchasers) of new Solana token launches, using data from Birdeye. The core thesis: Early buyers of tokens that "moon" (e.g., massive price gains) may possess superior insights or trading skill, making them worth tracking or copying in a bot. The script fetches trades, filters for first-day activity, enriches with trader P&L data from GMG (gmgn.ai), and outputs a **CSV** for analysis. It's designed as a standalone tool or base for custom bots (e.g., integration with a "copybot"). Includes live code walkthrough (slow for screenshots), Discord bot integration for non-coders, and community Q&A on enhancements like bundle detection.

## 2. Key Concepts & Technical Details
- **Trading Strategy/Thesis**:
  - Target **new Solana tokens** (visible on Birdeye/Dexscreener) launched in 2023–2025.
  - Identify **first-day buyers** (trades on launch day) with minimum trade sizes (e.g., $3K+).
  - Manually review buyers' recent P&L (e.g., 30-day profits like 220K, 83% win rate, 2.6M volume) to select "decent traders" for copy-trading lists.
  - Extend to bots: Feed addresses into algorithms for automated copying.

- **Algorithm/Process**:
  1. Input **token contract address** (Solana mint).
  2. Fetch all trades via Birdeye API (paginated batches of 50, using **offset** for pagination).
  3. Filter trades:
     - Time: Between **start_time** (far back, e.g., 2023-01-01 for safety—no pre-2023 launches) and **end_time** (launch day +1).
     - Size: **min_trade_size** (e.g., 3000 USD, adjustable; lower if few results) to **max_trade_size** (float('inf')).
     - Sort: **Ascending** (earliest first) or descending.
  4. For each qualifying buy trade:
     - Generate **GMG link** (gmgn.ai) for trader wallet to assess P&L (best available proxy for skill).
  5. Stop on **3 consecutive errors/empty batches** (indicates end of data).
  6. Aggregate into **Pandas DataFrame**, export to **CSV** (e.g., early buyers list with addresses, amounts, times, GMG links).

- **Quantitative Methods**:
  - No explicit formulas, but implies P&L analysis (e.g., 30-day profit, win %, volume from GMG).
  - Pagination logic: `offset += 50` per batch until empty.
  - Time filtering: `if start_time <= trade_time <= end_time`.
  - Trade value filtering: USD equivalent >= min_size.

- **Code Structure** (described in sections; screenshots in chat):
  - **Imports**: Pandas, Birdeye client, datetime, os.
  - **Config**: Token address, paths (e.g., `data/raw/`), API key from `dont_share.py` (`BIRDEYE_API_KEY`), params (min/max size, sort order, dates).
  - **get_trades()**: Birdeye `public.get_trades(token, type='BUY', offset=0, limit=50)`.
  - **process_trades()**: Loop trades, filter, build DataFrame.
  - **Main loop**: While True, fetch batches, increment offset, error count; break on 3 errors.
  - Prints for progress/timing (e.g., 5–10+ min runtime based on trade volume).

## 3. Development Tips & Best Practices
- **Coding Tips**:
  - Use **external config file** (`dont_share.py`) for secrets: `key = dont_share.BIRDEYE_API_KEY`.
  - **Pandas everywhere**: Author prefers DataFrames for trading data (from data science background)—easy filtering/grouping/export.
  - **Progress prints**: Log fetches, timers, buyer counts for debugging.
  - **Pagination handling**: Always use offset; Birdeye returns 50 trades max per call.
  - **Error resilience**: Track consecutive errors/empty batches; stop at 3 to avoid infinite loops.

- **Best Practices**:
  - Create output folder (`data/raw/`) manually; update paths for your env.
  - Test min_trade_size iteratively: Start high (3K), lower if <10 buyers.
  - Go **slow on live demos** for screenshotting/rewriting (better than copy-paste for learning).
  - Modularize: Script as base for bots (e.g., feed to copybot).

- **Common Pitfalls**:
  - API rate limits/delays: Runtime varies (5–10+ min); no retries mentioned.
  - Old dates: Start far back (2023) to auto-capture launch day without prior knowledge.
  - New tokens only: Pre-2023 dates yield no data (safe default).

- **Optimization**:
  - Adjustable sort (asc/desc) for earliest vs. largest.
  - Batch processing reduces API calls.

## 4. Tools & Technologies
- **Libraries/Frameworks**:
  - **Pandas**: DataFrames for trade aggregation/export.
  - **Birdeye API**: `public.get_trades()` (paid key required; recently $99/mo—tracks Solana trades).
  - **Datetime**: Parse/convert timestamps to strings/objects.
  - **Requests/HTTP** (implied for API).

- **APIs/Data Sources**:
  - **Birdeye**: Primary—trades by token, time, type='BUY'.
  - **GMG (gmgn.ai)**: Trader wallet P&L links (e.g., https://gmgn.ai/sol/wallet/{address}).

- **Development Tools/Environments**:
  - Python IDE (e.g., VS Code implied).
  - Discord bot for no-code use (members area: "/sol-early-buyers {token}").
  - Output: CSV in `data/raw/`; manual review or bot integration.
  - Birdeye/Dexscreener for token discovery.

## 5. Actionable Insights
- **Implementation Steps**:
  1. Get **Birdeye API key** ($99).
  2. Create `dont_share.py`: `BIRDEYE_API_KEY = 'your_key'`.
  3. Make `data/raw/` folder.
  4. Set vars: `token_address`, `min_trade_size=3000`, `max_trade_size=float('inf')`, `start_date='2023-01-01'`, `end_date='launch+1'`, `sort_asc=True`.
  5. Run script: Fetches → filters → enriches → CSV.
  6. Review CSV: Sort by P&L (manual via GMG), add promising wallets to copy list/bot.

- **Configuration Details**:
  | Param | Default/Example | Notes |
  |-------|-----------------|-------|
  | min_trade_size | 3000 USD | Lower if few buyers |
  | max_trade_size | inf | No upper limit |
  | start_date | 2023-01-01 | Catches all launches |
  | sort | ascending | Change to 'descending' |
  | batch_size | 50 | Birdeye limit |

- **Testing/Validation**:
  - Run on known mooners (e.g., recent Birdeye pumps).
  - Verify: Buyer P&L (e.g., 220K profit), trade counts.
  - Discord test: "/sol-early-buyers {address}" for quick checks.

## 6. Important Notes & Warnings
- **Risk Considerations**:
  - **Thesis unproven**: Early buyers *might* know something—**test rigorously**; many fail.
  - High-risk memecoins: Pump/dumps common; copy at own peril.
  - No guarantees on P&L data (GMG is "best available," not perfect).

- **Limitations/Caveats**:
  - **Runtime**: 5–10+ min/token; scales with trades.
  - No built-in bundle/sniping detection (future idea).
  - Birdeye-only: Misses off-chain/private trades.

- **Edge Cases**:
  - **Few buyers**: Lower min_size.
  - **Bundles/Fakes**: Check top buyers for new wallets (# trades pre-launch), reused Twitter, copycat tokens—manual or extend script (e.g., analyze top 100 holders' history).
  - **No pre-2023 data**: Safe for new launches.
  - **Scams**: Lazy devs reuse accounts/wallets; organic if wallets have history/activity.

*Video context: Part of Quant Elite/Bootcamp (code in Quant Elite section; replays for members). Encourages customization for safer bots.*