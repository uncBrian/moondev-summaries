# Day 52 day 52    save a bunch of money on solana api calls.en

*Summary generated from transcript*

---

# Day 52: Save a Bunch of Money on Solana API Calls

## Overview
This video (Day 52 of an algorithmic trading education series) demonstrates how to **drastically reduce Solana API costs** for trading bots by replacing expensive **Birdeye API** calls (especially for **token lists/balances** and **prices**) with **Moralis Solana API**, which offers a generous **free tier of 40,000 compute units (CUs) per day**. The creator shares real-world API usage charts showing reductions from "nuts" high costs (e.g., $100+ overage charges) to minimal usage, saving **hundreds per month**. Focus is on two drop-in Python functions for **token price** and **wallet balances** (SOL + SPL tokens with USD values), applicable to meme coin bots, copy traders, dashboards, and supply/demand zone bots. Moralis is positioned as a "smorgasbord" of free/cheap Solana data sources to build full bots without Birdeye.

## Key Concepts & Technical Details
- **Primary API Endpoints Replaced**:
  - **Token List/Balances**: Birdeye's high-volume call for wallet token holdings (e.g., meme coins). Moralis equivalent fetches SOL balance + SPL tokens (e.g., meme coins) with USD valuations.
  - **Token Price**: Birdeye's second-highest call. Moralis fetches real-time USD price for position sizing (e.g., "buy $10 worth").

- **Moralis API Features Highlighted** (beyond basics):
  - Metadata, balances, Pump.fun tokens, token holders, token swaps/pairs, liquidity, analytics, volume stats, **token prices**, **snipers** (follow profitable traders), **trending tokens**.
  - Potential for full free bots (e.g., sniper follower, trending scanner) without Birdeye.

- **No Trading Strategies/Algorithms**: Pure infrastructure optimization for bots like:
  - Copy bots, trending bots, Solana token dashboards.
  - Supply/demand zone memecoin bots (needs frequent wallet token lists for stop-loss/take-profit checks).

- **No Mathematical/Statistical Concepts**: Focus on API integration; no formulas, calculations, or quants beyond summing USD portfolio values.

- **Code Implementations** (Python; drop-in replacements for Birdeye):
  ```python
  # Imports (pip install moralis python-dotenv requests)
  from moralis import sol_api
  import os
  from dotenv import load_dotenv
  import requests

  load_dotenv()
  MORALIS_KEY = os.getenv("MORALIS_KEY")  # From Moralis dashboard
  ```

  **1. get_token_price(token_address: str) -> float**:
  ```python
  def get_token_price(token_address):
      url = f"https://solana-gateway.moralis.io/token/mainnet/{token_address}/price?include=usd"
      headers = {"X-API-Key": MORALIS_KEY}
      response = requests.get(url, headers=headers)
      if response.status_code == 200:
          data = response.json()
          return float(data.get("usdPrice", 0))
      return 0.0
  ```
  - **Exact Birdeye signature match** for easy swap.
  - Used for position sizing (e.g., calculate SOL amount for $10 buy).

  **2. fetch_wallet_balance(wallet_address: str) -> dict** (total USD value + token summaries):
  ```python
  def fetch_wallet_balance(wallet_address):
      params = sol_api.SolApi.params.GetWalletBalances(wallet_address=wallet_address)
      
      # Step 1: Get SOL balance
      result = sol_api.balances.get_wallet_balances(api_key=MORALIS_KEY, params=params)
      sol_balance = float(result[0].balance / 10**9) * get_token_price("So11111111111111111111111111111111111111112")  # Wrapped SOL
      token_summaries = [{"symbol": "SOL", "usd_value": sol_balance}]
      
      # Step 2: Get SPL tokens (meme coins), fetch prices, sum USD
      spl_tokens = result[1:]  # Assuming structure; loop through
      total_usd = sol_balance
      for token in spl_tokens:
          ui_amount = float(token.ui_amount or 0)
          if ui_amount > 0:
              price = get_token_price(token.token_address)
              usd_value = ui_amount * price
              token_summaries.append({"symbol": token.symbol, "usd_value": usd_value})
              total_usd += usd_value
      
      return {"total_usd": total_usd, "tokens": token_summaries}
  ```
  - Fetches **SOL balance** first, then **SPL tokens**.
  - Converts raw decimals to **UI amounts** (human-readable).
  - Sums **total USD portfolio value**; checks for price availability.
  - Works for **any Solana wallet** (not just own).

## Development Tips & Best Practices
- **Modular Design**: Write functions with identical signatures (e.g., `get_token_price(token_address)`) for seamless Birdeye → Moralis swaps across bots (copy bot, trending bot, dashboard).
- **API Key Management**: Use `.env` + `python-dotenv` for keys; sign up at Moralis dashboard for instant 40k CUs/day.
- **Cost Monitoring**: Track usage charts (like shown); prioritize high-volume calls (token list > price).
- **Optimization**:
  - Combine APIs into a "smorgasbord" (e.g., Moralis for free basics + others for extras).
  - Cache prices/balances if bots poll frequently (not shown, but implied for scaling).
  - Reduced calls: From "berserk" highs to lows, saving $200–400/month.
- **Common Pitfalls**:
  - Birdeye overages: Auto-charges $100+ on exceed; no daily limits.
  - Raw Solana decimals: Always use `ui_amount` for readability.
  - Error Handling: Check `response.status_code == 200` and `price > 0`.

## Tools & Technologies
- **APIs**:
  - **Moralis Solana API** (free 40k CUs/day; endpoints: balances, prices, snipers, trending).
  - **Birdeye API** (paid/monthly; high overages; comparison baseline).
- **Libraries**:
  - `moralis` (core; `sol_api.balances.get_wallet_balances`).
  - `requests` (for price HTTP calls).
  - `python-dotenv` (ENV keys).
  - `pygame` (optional timer/UI; irrelevant to core).
- **Environment**: Python; wallet tracker script with bottom-left timer (counts down, plays sounds, displays portfolio).
- **No Other Platforms**: Pure API; Solana mainnet focus (meme coins, Pump.fun).

## Actionable Insights
1. **Sign Up**: Go to Moralis Developers → Create API key (instant 40k CUs/day).
2. **Install**: `pip install moralis python-dotenv requests`.
3. **Configure**: Add `MORALIS_KEY=your_key` to `.env`.
4. **Implement**:
   - Copy-paste `get_token_price` and `fetch_wallet_balance`.
   - Replace Birdeye calls in bots (e.g., for stop-loss checks: `balance = fetch_wallet_balance(my_wallet)`).
5. **Test**:
   - Run on sample wallet (e.g., own or public).
   - Verify: SOL USD + SPL sums; price matches Birdeye.
   - Monitor dashboard for CU usage (hasn't exceeded 40k yet).
6. **Scale**: Explore Moralis snipers/trending for new bots; update if more optimizations found.

## Important Notes & Warnings
- **Cost Savings**: Real dollars saved (e.g., high-to-low chart drop); Jim Simons quote: "Make systems better" via infra tweaks.
- **Limitations**:
  - Free tier: **40k CUs/day** (ample for most; creator under limit).
  - Still exploring (e.g., trending switch pending).
  - No affiliation; pure user discovery.
- **Risks/Caveats**:
  - API reliability: Handle failed responses (e.g., no price → 0).
  - Scaling: High-volume bots may hit 40k; combine APIs.
  - Birdeye pitfalls: Monthly pricing + overages accumulate ($99–200 base + extras).
- **Edge Cases**:
  - Zero-price tokens: Skip/add zero USD.
  - Empty wallets: Returns SOL 0 + empty tokens.
  - Any wallet works (great for tracking others, e.g., snipers). 

This switch is **instantly more profitable** by cutting costs; full code posted in "Quantite" community.