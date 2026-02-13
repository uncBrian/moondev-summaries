# Day 21 day 21     liquidation trading backtest.en

*Summary generated from transcript*

---

# Day 21: Liquidation Trading Backtest Summary

## Overview
This video (Day 21 of a bootcamp series) presents backtesting results for **liquidation-based trading strategies** in crypto perpetual futures. The speaker shares a thesis: **large liquidations** (e.g., $900k+, $5M–$20M) from manual "hand traders" (gamblers using high leverage) cause **temporary price mispricings**, as exchanges force-close positions, creating brief inefficiencies exploitable for mean-reversion or momentum trades. 

They demonstrate **multiple backtests** (3 weeks to 21 days of data) on BTC, ETH, SOL, and others, showing code, optimizations, and results outperforming buy-and-hold (B&H). Emphasis on **research process**: thesis → data collection → exhaustive backtesting → small live testing ($10 size). No live trading yet; backtests as "indicators." Future ideas: layer TA, long/short liq filters.

## Key Concepts & Technical Details
### Core Thesis
- **Liquidation Mechanics**: Leveraged trade (e.g., $100k → $1M at 10x) liquidated on ~10% adverse move (10% × 10x = 100% loss). Exchange force-closes position.
- **Alpha Edge**: Bots avoid large liqs (huge fees); large liqs signal **hand traders**. Price "off" for seconds/minutes post-liq → trade opportunity.
- **Data**: Liquidation events (size, side, symbol, timestamp) from exchange API (tutorial in bootcamp Days 1–2).

### Strategies & Implementations
1. **Basic Liquidation Entry (Long-Only)**:
   - **Trigger**: Recent liquidations (e.g., **24-min rolling sum**) > threshold (e.g., **$900k BTC**).
   - **Entry**: Buy long if not in position.
   - **Exit**: Fixed **TP 1%**, **SL 2%**.
   - **Code Snippet** (custom backtester):
     ```
     # Hardcoded/optimized params
     liq_threshold = 900000  # USD
     time_window = '24T'     # 24 min

     # In strategy func
     recent_liqs = liquidations.rolling(time_window).sum()
     if (recent_liqs > liq_threshold) & (~in_position):
         open_long_order(stop_loss=-0.02, take_profit=0.01)
     ```
   - **BTC Results** (3 weeks): **6.98%** vs. B&H **-5.4%**, **Sharpe 5.45**, **Sortino phenomenal**, **Max DD 3.3%**, **Avg DD <3.3%**, **32 trades**, low exposure.

2. **Symbol Variations** (same code, swap data):
   | Symbol | Return | B&H | Sharpe | Trades | Exposure | Notes |
   |--------|--------|-----|--------|--------|----------|-------|
   | ETH    | **231% annualized** | **-5%** | Lower than BTC | More trades | **20.9%** (low=good) | Builds confidence |
   | SOL    | **18.5%** | **7%** | **3.3** | Few | N/A | Later: **5.8%** vs. **-16%** (21 days) |

3. **Lick-Close Strategy** (Advanced Variation):
   - **Entry**: Hit **X liqs** in window (e.g., **$200k in 6 min**).
   - **Exit**: Hit **Y liqs** (e.g., **$10k** total/opposite side? – implies reversion signal).
   - **SOL Results** (progressive data):
     | Days | Return | B&H | Trades | Win Rate | PF | Best/Worst Trade | Max DD |
     |------|--------|-----|--------|----------|----|--------------------|--------|
     | 21   | **15.3%** | **6%** | 55 | N/A | N/A | N/A | Good |
     | More | **25%** | **-6%** | 74 | **50%** | **2.22** | **2.7%** / N/A | Higher but OK |
     | Opt  | **50–59%** | **-16%** | **166** | **50%** | N/A | N/A | Improving |
   - **Code**: Same entry logic + `close_position if next_liqs > close_threshold`.
   - **ETH/WHIFF Examples**: **53%** vs. **-35%** (20 trades); validates multi-symbol.

### Quantitative Methods
- **Aggregation**: `rolling(sum)` over time windows (6–24 min) for "recent liqs."
- **Metrics**: Sharpe, Sortino, Max/Avg DD, Profit Factor (PF), Win Rate, Exposure Time, # Trades (target **40+** for confidence).
- **Commissions**: **0.2%** (double 0.1% standard) for slippage.
- **Optimization**: Grid search on threshold, window, TP/SL/close_thresh. No formulas shown; empirical.

### Data Processing
- Raw: Massive CSV (~728k lines/day) appending all liqs.
- **"Cut It Up" Script**:
  ```
  # Group by symbol, add 'lick_side' (long/short), output per-symbol CSVs
  df = pd.read_csv('all_liqs.csv')
  for symbol in symbols:
      sym_df = df[df['symbol'] == symbol].copy()
      sym_df['lick_side'] = ...  # Derive side
      sym_df.to_csv(f'{symbol}_liqs.csv')
  ```
- Prep: `rename`, `resample` to OHLCV timeframe, `ffill` missing columns, merge with price data.

## Development Tips & Best Practices
- **Process**: RBI loop (**Research** → **Backtest** → **Implement**). Test **multiple symbols/timeframes/ideas** (e.g., long-only liqs, exit on opposite liqs).
- **Confidence Building**: 40+ trades, multi-symbol (BTC/ETH/SOL not just pumps), more data over time. Low exposure preferred.
- **Coding Tricks**:
  - Hardcode params first, then optimize.
  - Simple if-conditions for entry/exit.
  - Double commissions for realism.
- **Pitfalls**: Over-reliance on short data (3 weeks not stat sig yet). Assume hand-trader liqs only (bots rare).
- **Optimizations**: Vary windows/thresholds; **add TA later** (e.g., RSI on top). Chop data for per-symbol.

## Tools & Technologies
- **Data Sources**: Exchange liquidation API (bootcamp setup); OHLCV (implied Binance/Bybit).
- **Libraries**: **Pandas** (resample, ffill, rolling), custom backtester (likely **VectorBT** – init liqs, strategy func, optimize).
- **Platforms**: Python/Jupyter (screen shares code/backtest UI).
- **Outputs**: Per-symbol liq CSVs, backtest plots (equity curve, params table).

## Actionable Insights
1. **Setup Data** (Daily):
   - Collect liqs via bootcamp script.
   - Run **cut_it_up.py** → symbol CSVs.
2. **Backtest Steps**:
   - Load price + liq data: `df = merge_ohlcv_liqs(); df.resample('1m').ffill()`.
   - Define strategy func with params.
   - Run backtest: `backtest(commish=0.002); optimize([thresholds, windows])`.
3. **Params to Test**:
   | Param | Examples |
   |-------|----------|
   | Entry Thresh | $200k–$900k |
   | Window | 6–24 min |
   | TP/SL | 1%/2% |
   | Close Thresh | $10k |
4. **Live Path**: Match backtest → **$10 size** → scale if matches. Monitor exposure.

## Important Notes & Warnings
- **Risks**: **Backtests ≠ live** (like indicators). Implementation bugs, slippage >0.2%, regime shifts. Only risk small % ("army of cash").
- **Limitations**: **Short data** (3–21 days); few trades initially. Over-optimization (e.g., 59% tuned). No short-side shown.
- **Edge Cases**: Massive liq days ($20M) strongest signals. Works in down markets (e.g., SOL -16% B&H). Bots don't liq large.
- **Philosophy**: Stay in **research/backtest** forever; live only proven/small. **No TA yet** – huge upside. Code in **Quant Elite** repo. Test yourself!