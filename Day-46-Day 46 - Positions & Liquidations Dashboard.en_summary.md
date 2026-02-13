# Day 46 Day 46   Positions & Liquidations Dashboard.en

*Summary generated from transcript*

---

# Positions & Liquidations Dashboard Summary (Day 46 Video)

## 1. Overview
This video demonstrates a real-time **dashboard for monitoring open positions on Hyperliquid** (a crypto perpetuals exchange), focusing on those **closest to liquidation**. It visualizes **long/short liquidation imbalances** within price move thresholds (e.g., 0-0.25%, 0-0.5%, up to 3% from current price), top whale positions, funding rates (Binance & Hyperliquid), and closest-to-liq positions. The dashboard helps identify potential market maker incentives to push price toward liquidation clusters. Code is provided for data collection (parallel wallet scraping) and dashboard rendering. Emphasis on using this for strategy ideation (e.g., trade toward imbalances), backtesting potential, and edge from non-chart data. Supports multiple symbols (BTC, ETH, XRP, SOL) but recommends BTC focus due to market leadership.

## 2. Key Concepts & Technical Details
- **Trading Strategies & Insights**:
  - **Liquidation Imbalance**: Calculate **imbalance %** as `(short_liq_value - long_liq_value) / (short_liq_value + long_liq_value) * 100`. Positive = more shorts at risk (bullish bias); negative = more longs (bearish). Example: $517k shorts vs. $176k longs at 1% move → -49% imbalance (long bias).
  - Market makers may "hunt" liquidations; price often moves toward clusters (theory, not guaranteed).
  - **Closest Positions**: Sort by **distance to liq** = `abs((liq_price - current_price) / current_price) * 100%`. Display top 30 longs/shorts.
  - **Aggregated Buckets**: Group liq values by thresholds (0-0.25%, 0-0.5%, 0-1%, etc.). Sum USDC exposure per bucket.
  - **Whale Focus**: Top 30 positions by size; highlight >$2M (yellow). Top 2 per side for "market-moving" impact.
  - **USDC Spot Balance Filter**: Positions with large spot USDC (e.g., $800k) are less "at risk" than those with zero—indicates ability to add margin.
  - **Funding Rates**: Display Binance & Hyperliquid rates for selected symbols (e.g., BTC).
  - **Recommendations**: Generated text (e.g., "Long bias due to short imbalance")—**not financial advice**, could be opposite.

- **Technical Implementations**:
  - **Position Data Fetch**: Hyperliquid API endpoint for trader positions (by wallet address). Fields: entry_price, unrealized_pnl, liq_price, szi (size), is_long.
  - **Distance Calc**: Filter/sort positions where distance <3% (configurable).
  - **Aggregation**: Pandas DataFrame grouping by threshold buckets. Add current_price column for % calcs.
  - **Invalid Liq Handling**: Filter negatives/inconsistencies (e.g., cross vs. isolated margin; liq_price > entry for shorts).
  - **USD Conversion**: `position_value_usd = abs(szi) * current_price`.
  - **Price Levels**: For analysis, compute hypothetical prices at ±0.25/0.5/1% moves.
  - **P&L**: Unrealized P&L from API; display in USD.

- **Mathematical/Quantitative Methods**:
  - **Imbalance Formula**: As above; direction based on sign (positive → long rec; negative → short).
  - **Distance to Liq**: `distance_pct = abs((liq_price - current_price) / current_price * 100)`.
  - **Totals**: Sum USDC exposure per side/bucket: `long_total = sum(position_value_usd for long positions in bucket)`.
  - No advanced stats (e.g., no VaR), but setup for backtesting via CSV exports.

## 3. Development Tips & Best Practices
- **Coding Tips**:
  - **Parallel Processing**: Use `concurrent.futures.ThreadPoolExecutor(max_workers=50)` for fetching 100-5000 wallets—**10x faster** (2 mins for 5k wallets vs. sequential).
  - **Data Pipeline**: Collector script → CSV → Dashboard script. Avoid live API in dashboard; load CSV for speed.
  - **Configurability**: Hardcode/vars for `min_position_usd=5000`, `top_n=30`, `highlight_threshold=2e6`, `symbols=['BTC']`, `thresholds=[0.25,0.5,1,1.5,2,2.5,3]`.
  - **Error Handling**: Ensure data dir (`os.makedirs`), filter invalid liq_prices (e.g., <0 or >entry for longs).
  - **Display Enhancements**: Color-code (yellow >$2M), tables like orderbook (longs vs. shorts), AI-generated quotes/banners for fun.
  - **CSV Exports**: Save `liquidation_risk.csv`, `risky_longs_shorts.csv`, `top_whales.csv`, `aggregated_positions.csv`—timestamped for history.

- **Best Practices**:
  - Run collector periodically (e.g., cron) for fresh data.
  - Modular functions: `fetch_positions(wallet)`, `process_single_position()`, `calculate_imbalance()`.
  - Test small: Start with 100 wallets; scale workers to machine limits.

- **Common Pitfalls**:
  - Hyperliquid API quirks: Mock data in docs, invalid liqs (negative %), margin mode diffs.
  - Rate limits: Parallel helps, but cap workers (e.g., 50 max).
  - Symbol scaling: 0.25% BTC ≠ 25% SOL—use BTC-only or normalize volatility.

- **Optimization**:
  - Parallelism: 50 workers on powerful PC.
  - Pandas ops: Vectorized (e.g., `df['distance'] = np.abs((df.liq_price - current)/current *100)`).
  - Local run: Swap API for `pd.read_csv('positions.csv')`.

## 4. Tools & Technologies
- **Libraries**:
  - **Pandas**: DataFrames, aggregation, CSV I/O.
  - **concurrent.futures**: Parallel wallet fetches.
  - **requests** (implied): API calls.
  - **Streamlit** (inferred): Colorful dashboard, tables, real-time refresh.
  - **numpy** (likely): % calcs.

- **APIs/Data Sources**:
  - **Hyperliquid API**: `/info` endpoints for positions (`fetchPosition(address)`), spot prices, funding.
  - **Binance API**: Funding rates.
  - **Dune Analytics**: Query "Hyperliquid USDC deposit" for top wallet list → `addresses.txt` (one per line).
  - **MoonDev API**: Personal server for aggregated data (optional; replace with CSV).

- **Environments**:
  - Local Python script (server mode optional, ~$50/mo VPS).
  - GitHub: Full code available.
  - "Quantite/Quan Elite": Paid API access (not required).

## 5. Actionable Insights
- **Setup Steps**:
  1. Get `addresses.txt`: Dune → Hyperliquid USDC deposits → top 100 wallets.
  2. Run collector: `python collector.py` → outputs `positions.csv` (parallel, configurable workers).
  3. Edit dashboard config: `symbols=['BTC']`, thresholds, min_usd=5000.
  4. Run dashboard: `python dashboard.py` → loads CSV, refreshes metrics.
  5. Customize: Change highlight=2e6, top_n=30; add symbols.

- **Configuration Parameters**:
  | Param | Default | Description |
  |-------|---------|-------------|
  | min_position_usd | 5000 | Filter small positions |
  | top_end_positions | 30 | Top N closest to liq |
  | highlight_threshold | 2e6 | Yellow highlight (USD) |
  | thresholds | [0.25,0.5,1,1.5,2,2.5,3] | % buckets |
  | max_workers | 50 | Parallel fetches |

- **Testing/Validation**:
  - Verify: Run on 100 wallets; check distances <3%, imbalances match example (-49%).
  - Backtest Prep: Append timestamps to CSVs; query historical liqs vs. price moves.
  - Multi-symbol: Toggle `symbols=['BTC','ETH','XRP']`; restart dashboard.

## 6. Important Notes & Warnings
- **Risk Considerations**: Pure theory—imbalances may not predict; market can move **opposite** (e.g., away from liqs). **Not financial advice**. High leverage on perps = liquidation risk.
- **Limitations/Caveats**:
  - No historical storage yet (todo: DB for backtests; speaker stores liq data ~1yr).
  - API inconsistencies: Invalid liqs, margin modes—filter aggressively.
  - Compute-intensive: 5k wallets → 2 mins; scale down if slow.
  - BTC bias: Altcoins need volatility normalization (e.g., 25% SOL ≠ 0.25% BTC).
- **Edge Cases**:
  - Zero USDC spot: High urgency.
  - Large spot USDC: Low urgency (can margin add).
  - Empty buckets: No liqs → 0 imbalance.
  - API downtime: Fallback to last CSV.