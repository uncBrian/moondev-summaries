# Day 4    Coding Algo Orders [0TwTvwh791g].en

*Summary generated from transcript*

---

# Day 4: Coding Algo Orders [0TwTvwh791g].en - Video Summary

## Overview
This video (Day 4 of an algo trading bootcamp) provides foundational Python code for connecting to crypto exchanges, placing/canceling orders, and structuring basic bots using **CCXT**. It focuses on **FeX/FTX** (referred to as "fix" or "fex" in transcript) but generalizes to others like Binance/Coinbase. Emphasis on secure API key handling, limit orders only, looping/scheduling for persistent bots, and building custom strategies. No advanced strategies—just core building blocks. Motivational close stresses relentless practice like training sessions.

## Key Concepts & Technical Details
- **Exchange Connection**:
  - Import `ccxt`: `import ccxt`.
  - Instantiate exchange: `fex = ccxt.ftx({'apiKey': api_key, 'secret': api_secret, 'enableRateLimit': True})`.
  - Verify: `balance = fex.fetch_balance(); print(balance)` → Returns dict with balances (e.g., USD, BTC).
- **Order Placement**:
  - **Limit Buy Order**: `order = fex.create_limit_buy_order('BTC/USD', size=1, price=30000, params={'timeInForce': 'PostOnly'})`.
    - `symbol`: 'BTC/USD' (check exchange/CCXT docs; varies e.g., BTCUSDT on Binance).
    - `size`: Contract quantity (e.g., 1 BTC contract; check exchange specs for value).
    - `price`: Limit price (e.g., 30000 USD).
    - **Params**: `{'timeInForce': 'PostOnly'}` → Ensures order posts to order book only (maker fee, no taker risk if crossed).
  - **Limit Sell Order**: `fex.create_limit_sell_order(symbol, size, price, params)`.
  - Print `order` → Returns dict with `id`, `status`, `filled`, etc.
  - Market orders possible (omit `price`), but **discouraged** (higher fees, slippage).
- **Order Cancellation**:
  - All open orders: `fex.cancel_all_orders('BTC/USD')`.
- **Timing & Loops**:
  - `import time; time.sleep(seconds)` (e.g., `time.sleep(10)` for 10s delay).
  - Basic loop: `go = True; while go: create_order(); time.sleep(5); cancel_all_orders('BTC/USD')`.
- **Scheduling**:
  - `import schedule`.
  - Define function: `def our_bot(): create_order(); time.sleep(5); cancel_all_orders('BTC/USD')`.
  - Schedule: `schedule.every(28).seconds.do(our_bot)`.
  - Persistent loop: 
    ```
    while True:
        try:
            schedule.run_pending()
        except:
            print("Internet problem or error")
        time.sleep(1)  # Or 30s for retries
    ```
    - Runs `our_bot` every X seconds (e.g., 2s, 28s, 900s); retries on errors (e.g., internet).

No math/stats/formulas—pure implementation. **PostOnly** prevents immediate fills as taker.

## Development Tips & Best Practices
- **Secure API Keys**:
  - Never hardcode/publicly share (full fund access risk).
  - Use separate file: `keyfile.py` → `key = 'your_api_key'; secret = 'your_secret'`.
  - Import: `import keyfile as k; api_key = k.key; api_secret = k.secret`.
  - Ensure `keyfile.py` in same folder.
- **Coding Tricks**:
  - `enableRateLimit: True` → Prevents API bans (all exchanges).
  - Always print results (e.g., `print(order)`, `print(balance)`).
  - **Limit Orders Only**: Avoid market orders (pay taker fees).
  - Wrap logic in functions (e.g., `def our_bot()`).
  - Use `try/except` in infinite loops for resilience (handles disconnects).
  - Comma imports: `import ccxt, time, schedule`.
- **Common Pitfalls**:
  - Wrong folder for keyfile → `ModuleNotFoundError`.
  - Symbol mismatches (e.g., 'BTC/USD' vs 'BTCUSDT').
  - No `print(balance)` → Silent success/failure.
  - Infinite loops without error handling → Bot dies on errors.
  - Background bots interfere (cancel them during testing).
- **Optimization**:
  - Schedule over `while True` for precise timing.
  - Sleep between actions (e.g., order → check → cancel).
  - Customize intervals (seconds/minutes) per strategy.

## Tools & Technologies
- **Libraries**:
  - **CCXT**: Unified API for 100+ exchanges (install: `pip install ccxt`).
  - **schedule**: Periodic job scheduling (`pip install schedule` implied).
  - **time**: Built-in for sleeps.
- **Platforms/Exchanges**:
  - **FeX/FTX** primary (BTC/USD perpetuals).
  - Binance, Coinbase (API sections for keys).
- **Development**:
  - Python (Jupyter/IPython notebook style).
  - Exchange dashboards for order verification.
  - No backtesting/paper trading mentioned—live only.

## Actionable Insights
1. **Setup**:
   - `pip install ccxt schedule`.
   - Generate API keys/secret on exchange (e.g., Binance API section; enable trading).
2. **Connect & Test**:
   ```
   import ccxt
   import keyfile as k
   fex = ccxt.ftx({'apiKey': k.key, 'secret': k.secret, 'enableRateLimit': True})
   print(fex.fetch_balance())
   ```
3. **Basic Order Bot**:
   ```
   def our_bot():
       order = fex.create_limit_buy_order('BTC/USD', 1, 30000, params={'timeInForce': 'PostOnly'})
       print(order)
       time.sleep(5)
       fex.cancel_all_orders('BTC/USD')

   import schedule
   schedule.every(28).seconds.do(our_bot)
   while True:
       try:
           schedule.run_pending()
       except:
           print("Error, retrying...")
       time.sleep(1)
   ```
4. **Test**: Run on small size/low price; monitor exchange UI. Adjust price dynamically (future videos).
5. **Validate**: Check order ID/status in printout; use `fetch_balance()` pre/post.

## Important Notes & Warnings
- **Risks**:
  - **API Keys = Fund Access**: Anyone with keys can withdraw/trade. Never share code with keys.
  - Live trading only—no paper mode shown. Start small (size=1 contract).
  - Bots can cancel/interfere (e.g., background algos filled orders).
  - **PostOnly**: Order rejects if it would take liquidity (good for makers).
- **Limitations/Caveats**:
  - Contract sizes/prices vary (research per exchange/symbol).
  - No leverage/margin discussed.
  - Infinite loops resilient but monitor (e.g., power/internet).
  - **Don't Copy Bots**: Unknown params (size, leverage, timing, days) → Losses. Build own.
- **Edge Cases**:
  - Internet/errors: Handled by try/except + sleep.
  - Order fills during sleep: Bot cancels remaining.
  - Rate limits: Enabled by default.
  - Exchange downtime/symbol changes: Check CCXT/exchange docs.

**Build your edge**: Use as "Lego blocks" for strategies. Practice daily (multiple "sessions" like 4-6am, 9-11am) to outpace others. Next videos build on this.