# Day 36 day 36    sniping from twitter posts.en

*Summary generated from transcript*

---

# Day 36: Sniping from Twitter Posts - Algorithmic Trading Video Summary

## 1. Overview
This video demonstrates a **Twitter sniper bot** for Solana tokens, building on a prior "Twitter kit" tutorial. The bot monitors tweets from specified influencers (by Twitter ID), detects Solana contract addresses (CAs) in new posts, and executes immediate market buys on **Jupiter** (Solana DEX aggregator). Designed for "degen" sniping undervalued launches announced via Twitter, it's event-driven and faster than manual trading. The code is shared in **Quant Elite** community; demo shows real-time detection and buying. No sell logic included—focus is purely on entry. Useful for recurring influencer launches; extensible to multiple targets or sentiment analysis.

## 2. Key Concepts & Technical Details
- **Core Strategy**: **Event-based sniping**
  - Poll target Twitter accounts every **4 seconds** (configurable `POLLING_INTERVAL`).
  - Scan new tweets for **contract addresses**: Simple heuristic—any word/token > **32 characters** long (common Solana CA length).
  - On detection: Trigger **market buy** on Jupiter with multiple parallel orders to overcome Solana congestion.
  - Multiple orders (`ORDERS_PER_OPEN`): Solana RPC/execution delays mean single orders often fail; spam  multiple to ensure fills.
- **Trading Execution**:
  - **Market Buy**: From `nice_funks.py` module—uses **Helius RPC** (Anchor key mentioned), high **priority fee** (hardcoded ~**3.5 cents** or `PRIORITY_FEE` from config) for frontrunning in competitive drops.
  - Buy size: `USD_SIZE` from config (e.g., fixed USD amount in USDC).
  - No slippage/take-profit/stop-loss in this bot; pure aggressive entry.
- **Twitter Monitoring**:
  - Loads Twitter client with **cookies** (pre-generated via `client.save_cookies()` in prior Twitter kit).
  - Checks "new tweets" vs. prior state; logs to **CSV** (`CSV_FILE_NAME`) to dedupe and avoid rebuying same CA.
  - Handles rate limits: Sleeps/delays on "too many requests."
- **No Mathematical/Statistical Concepts**: Pure rule-based detection (string length heuristic). No formulas, ML, or quant models—focus on speed/low-latency execution.
- **Extensibility**:
  - Multi-target: Array of `TARGET_ACCOUNTS` (Twitter usernames/IDs).
  - Future ideas: Sentiment bot, follow all influencers (caution: rate limits).

## 3. Development Tips & Best Practices
- **Coding Tips**:
  - Use **burner Twitter account** (separate email/password)—avoid main account bans.
  - Get **Twitter IDs** (not usernames) for targets—essential for API queries.
  - **Cookie Generation**: Run `client.login()` → `client.save_cookies()` once; reload via `client.load_cookies()`.
  - **Heuristic Detection**: `if len(word) > 32` for CAs—quick/dirty; refine with regex (e.g., base58 Solana pattern: `[1-9A-HJ-NP-Za-km-z]{32,44}`) for production.
  - Log everything: Tweets, CAs, buys to CSV for auditing/replay.
- **Best Practices**:
  - Config-driven: Copy from existing bots (e.g., copybot); only need `USD_SIZE`, `ORDERS_PER_OPEN`, `PRIORITY_FEE`.
  - Polling: Start at 4s; increase to **5-7s** for rate limits.
  - Parallel Orders: Essential for Solana—hits RPC multiple times for reliability.
  - **Initial Run**: Bot skips buys on startup tweets to avoid false positives.
- **Common Pitfalls**:
  - Rate limits: Too aggressive polling → "too many requests" → sleeps/delays.
  - CA False Positives: Long words ≠ CA; test thoroughly.
  - Solana Congestion: Single order fails → use multiples + high priority fees.
  - No Sell: Bot buys and holds; add P&L close manually.
- **Optimization**:
  - High priority fees for drops (3.5¢ noted as overpay for speed).
  - Minimal deps—fly through code fast for production.

## 4. Tools & Technologies
- **Twitter**:
  - **Twekit** (or similar; "tweit" in transcript): Cookie-based client for auth/browsing (avoids full API keys).
- **Solana Trading**:
  - **Jupiter**: DEX aggregator for swaps (market buys).
  - **nice_funks.py**: Custom module for `market_buy(contract_address)`—handles Helius RPC, priority fees, keypair.
  - **Helius**: RPC provider (Anchor key setup).
- **Languages/Libs**:
  - **Python**: Core scripting.
  - Basic imports (not specified: likely `time`, `json`, `pandas` for CSV, Solana libs like `solders`/`solana-py` in nice_funks).
- **Data Sources**:
  - Twitter posts (live polling).
  - Birdeye.so: Demo CA grab (manual testing).
- **Environments**:
  - Local dev; code in **Quant Elite** (Discord/community repo).
  - Config file (YAML/JSON?) for constants like `USD_SIZE`.

## 5. Actionable Insights
- **Setup Steps**:
  1. Create burner Twitter → Generate cookies (ref: prior Twitter kit video/docs).
  2. Get target Twitter **ID** (e.g., via API or tools).
  3. Config: Set `TARGET_ACCOUNTS=[id1, id2]`, `POLLING_INTERVAL=4`, `USD_SIZE=xxx`, `ORDERS_PER_OPEN=yy`, `PRIORITY_FEE=0.035`.
  4. Import `nice_funks` → Call `market_buy(ca)`.
  5. Run bot: Polls → Detects → Logs CSV → Buys multiples.
- **Testing**:
  - Demo: Tweet CA (e.g., from Birdeye) → Instant buy (seconds).
  - Initial run logs "new tweet initial run complete" (safe).
  - Verify: Check logs/CSV for deduped CAs.
- **Implementation Process**:
  ```
  while True:
      client.load_cookies()
      new_tweets = check_new_tweets(targets)
      if new_tweets:
          ca = extract_ca(new_tweets)  # len(word) > 32
          if ca not in csv_log:
              for _ in range(ORDERS_PER_OPEN):
                  market_buy(ca, usd_size=USD_SIZE)
              log_to_csv(ca)
      sleep(POLLING_INTERVAL)
  ```
- **Extensions**: Add P&L close (from prior videos); multi-chain; Hyperliquid sniper variant mentioned.

## 6. Important Notes & Warnings
- **Risks**:
  - **Degenerate/High-Risk**: Sniping launches = rugs/scams/volatility; "just a trade" but undervaluation not guaranteed.
  - Solana Fees: High priority (3.5¢/tx) adds cost in competition.
  - Capital Loss: No stops—manual monitoring needed post-buy.
- **Limitations/Caveats**:
  - Solana-specific (CA detection assumes ~44-char base58).
  - Rate Limits: Twitter API throttling; non-ETH chains untested.
  - No Sell: Pure long-only; add trailing stops/P&L for safety.
  - Single Event Focus: Built for one influencer drop; scale carefully.
- **Edge Cases**:
  - False CA: Long URLs/words trigger buys—refine detection.
  - No Tweets: Idles safely.
  - Congestion: Orders fail despite multiples—tune fees/orders.
  - Bans: Use burner; avoid mass-following.
- **General**: "Very degenerate"—educational only; backtest/risk-manage. Code flies fast—screenshot for Quant Elite access.