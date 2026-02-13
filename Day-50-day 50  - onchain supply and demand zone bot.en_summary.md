# Day 50 day 50    onchain supply and demand zone bot.en

*Summary generated from transcript*

---

# Summary: "Day 50: Onchain Supply and Demand Zone Bot" (Solana Meme Coin Trading)

## 1. Overview
This video presents a **dual time frame supply and demand (S/D) zone trading bot** for Solana meme coins, designed as an **accumulator strategy** for tokens pre-selected from scanner bots (copy, trending, sniper). The creator allocates ~$1 to scanners to identify high-performers (e.g., 30x gains), cross-validates with social signals (Twitter, group chats), then deploys this bot for larger positions. 

The bot uses:
- **Higher TF (1h/2h)**: SMA-based trend filter (uptrend: partial sells; downtrend: aggressive sells).
- **Lower TF (1m/2m)**: S/D zones for precise entries/exits.
- Focus: Buy in **demand zones** (below support) during uptrends; sell in **supply zones** (above resistance).
 
Rationale: Avoids emotional/manual trading; exploits Solana's fast entries (up to 50% better with patience). Code shared on GitHub via "quantite" (full bot + `nice_funks.py` utilities). **Not backtested** due to meme coin ephemerality.

## 2. Key Concepts & Technical Details
### Trading Strategies & Algorithms
- **Supply/Demand Zones** (Core Technique):
  - **Demand Zone**: Area **below support** where institutions accumulate (buy low).
  - **Supply Zone**: Area **above resistance** where institutions distribute (sell high).
  - Calculation (from `supply_demand_zones()` in `nice_funks.py`):
    - Fetch OHLCV data.
    - Zones defined between `min(close, support_low)` and `max(close, support_high)`.
    - Exact support/resistance derivation implied via min/max of closes/lows/highs (code shows iterative min/max logic on recent candles).
  - Entry Logic (`check_zones_and_trade()`):
    - If **price in demand zone** AND **uptrend** → Market buy.
    - If **price in supply zone** → Market sell (partial/full based on trend).
- **Dual Time Frame Trend Filter** (`check_trend()`):
  - Higher TF (e.g., 2h): Compute SMA (configurable period, e.g., default settings).
  - **Uptrend**: Current price > SMA → Sell only **50%** position (accumulate).
  - **Downtrend**: Current price < SMA → Sell **95%** position (exit aggressively).
- **Position Management**:
  - Verify entry/exit post-trade (`verify_position_entry()`, `verify_exit()`).
  - **Triple Sell** for full close: Rapid sequential sells (`execute_triple_sell()`).
  - Prevent over-buying/selling via position checks.
- **Accumulator Bias**: Bot favors holding in uptrends; designed for biased tokens (e.g., scanner winners).

### Mathematical/Statistical Concepts
- **SMA (Simple Moving Average)**: `ta.sma(close, length)` via pandas_ta for trend (price > SMA = up).
- **Zone Ranges**: `demand_zone = (min(close, support_low), max(close, support_high))`; similar for supply.
- No advanced stats (e.g., RSI pre-computed but unused here); focus on price action zones.
- Lookback: **0.1 days** (~2.4h on 1m TF) for zones; adjustable (e.g., 0.5 days = 12h).

### Code Approaches
- Main bot file: Constants → `check_trend()` → `check_zones()` → `market_buy/sell()` → Verifications → Main loop (`run_bot()` with prints).
- Modular: Relies on `nice_funks.py` for utilities (e.g., `get_data()`, `get_token_price()`).

## 3. Development Tips & Best Practices
- **Coding Tips**:
  - Use **1 order per open/sale** now (less competitive); spam **multiple orders** (e.g., 3) during congestion (May/Oct peaks).
  - **Modular Functions**: Build reusable `nice_funks.py` (e.g., buy/sell, data fetch) for Lego-like algo assembly.
  - **Verification Loops**: Always confirm position changes post-trade to avoid ghosts.
  - **Printing/Debugging**: Heavy prints for zones, trends, positions (easy monitoring).
- **Best Practices**:
  - Customize constants (sell %, TF, lookback, position size) per token/bias.
  - Aggregate higher TF data manually if needed (e.g., changed 1h → 2h).
  - **Handle Decimals**: Fetch token decimals via `n.get_decimals()` for precise Solana orders.
- **Common Pitfalls**:
  - Over-spamming orders in low-congestion → wasted gas.
  - No backtesting possible (meme coins <1 week old).
  - Emotional bias in manual trading; algo enforces patience.
- **Optimization**:
  - Small position sizes initially (150 SOL? boilerplate).
  - Dual TF reduces noise: Higher for direction, lower for timing.

## 4. Tools & Technologies
- **Libraries**:
  - `pandas_ta` (or `ta-lib`): SMA, RSI (prepped but unused).
  - `pandas`: Data handling in `get_data()`.
- **APIs/Data Sources**:
  - **Birdeye API**: Core for `get_token_price()`, `get_data()` (OHLCV), `fetch_wallet_token_signal_single()` (positions).
  - Solana RPC: Implied for swaps (via `market_buy/sell()`).
- **Platforms**:
  - **Solana Onchain**: Direct token swaps (likely Jupiter DEX aggregator underhood).
  - **Development**: Python; VSCode? (shows "Go to Definition").
  - **Repo**: GitHub "quantite" (full code uploaded).
- **Environments**: Live trading; no sim/backtest mentioned.

## 5. Actionable Insights
### Implementation Steps
1. **Setup**: Clone GitHub "quantite"; import `nice_funks.py`.
2. **Configure Constants**:
   | Parameter | Default | Notes |
   |-----------|---------|-------|
   | `SELL_PERCENTAGE_TRENDING_UPWARDS` | 50% | Uptrend partial sell |
   | `TIMEFRAME` | '1m'/'2m' | Zone detection |
   | `LOOKBACK_DAYS` | 0.1 (~2.4h) | Zone history; try 0.5 (12h) |
   | `POSITION_SIZE` | 150 | SOL equiv.; scale up |
   | `ORDERS_PER_OPEN/SALE` | 1 (was 3) | Anti-congestion |
   | `SMA_LENGTH` | Configurable | Trend filter |
3. **Key Functions to Call**:
   - `get_data(symbol, timeframe, days)` → OHLCV + TA.
   - `supply_demand_zones(data)` → Returns zone ranges.
   - `check_trend(symbol, '2h')` → SMA comparison.
   - `nn.market_buy(symbol, size)` / `nn.market_sell(symbol, pct)` → Execute + verify.
4. **Run**: `run_bot(symbols_list)` → Infinite loop: trend → zones → trade → print.
5. **Testing**:
   - Dry-run prints first.
   - Monitor 1 active symbol; expand list.
   - Cross-check with scanners/social.

## 6. Important Notes & Warnings
- **Risks**:
  - **Extreme Volatility**: Solana memes can 30x or rug; size accordingly (start small).
  - **No Backtesting**: Tokens launch yesterday → Forward-test only; **life-changing wins/losses** possible with size.
  - **Execution Risk**: Congestion → Failed orders (use multi-orders).
  - **Gas/Slippage**: Onchain swaps; 50% better entries but still frontrunnable.
- **Limitations/Caveats**:
  - Birdeye-dependent (rate limits?).
  - Trend simplistic (SMA only); enhance with RSI/volume.
  - Accumulator bias: Not for shorts; uptrend-favored.
  - Manual bias required: Scanner → Social → This bot.
- **Edge Cases**:
  - New tokens (< lookback data) → No zones.
  - Flat trends (price ~ SMA) → No trades.
  - Overbought positions → Verifs prevent, but monitor wallet.
  - Downtime: API/RPC failures → Add retries.

*Implement at own risk; customize heavily. Video emphasizes ideas over plug-and-play.*