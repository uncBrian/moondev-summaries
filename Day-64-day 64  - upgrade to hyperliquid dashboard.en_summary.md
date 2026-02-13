# Day 64 day 64    upgrade to hyperliquid dashboard.en

*Summary generated from transcript*

---

# Hyperliquid Liquidation Dashboard Upgrade (Day 64)

## Overview
This video demonstrates major updates to a **Hyperliquid liquidation dashboard**, focusing on monitoring whale positions (e.g., $60-80M shorts), their liquidation points, and a **new key feature: open orders**. The dashboard reveals how whales preemptively close positions (e.g., massive buys to cover shorts), triggering cascades that liquidate smaller traders ahead of them. It treats liquidations as a "magnet" signal for price movement, driven by exchange incentives (fees from liqs). Backtests on liq data perform well visually/statistically, but real-world use requires caution. The speaker walks through live examples, revelations from watching whales, and the full Python code for replication. Designed for real-time monitoring of top depositors on Hyperliquid perp markets.

## Key Concepts & Technical Details
- **Trading Strategies & Insights**:
  - **Liquidation Magnets**: Large positions (>5M, mega >50M USD) act as price targets; exchanges/market makers push toward them for fees. Shorts get liq'd on upside moves, longs on downside.
  - **Whale Behavior**: Whales (10-20x larger than typical) close shorts before liq (e.g., $80M short at ~89k, open buy order at 88,725 for 200 BTC), causing 10-20M buy walls → price spikes → smaller liqs cascade.
  - **Open Orders Impact**: Distinguishes "trade-to-liq" whales (no orders) from "defensive" ones (buy/sell orders 2%+ before liq). E.g., short close → massive buy bar (visible in hourly candles).
  - **Position Confidence**: Liq price = point of **absolute certainty** trader won't hit; trade against it.
  - **Spot Balance Context**: Low USDC = higher liq risk (no margin buffer).

- **Technical Implementations & Calculations**:
  - **Distance to Liquidation**: `(liq_price - current_price) / current_price` (or abs for ranking/sorting). Ranks positions by closeness.
  - **Position Sizing**: USD value from API; highlights >50k (yellow/semi-big), >mega_threshold (red).
  - **Open Orders**: Fetch via `/info` endpoint; filter/sort by **distance to liq** (show top 3 closest); format as `B/S` + compact price (e.g., "B 88725").
  - **Data Flow**:
    1. Load 5k top depositor addresses.
    2. Chunk/parallel scan for positions + current prices per symbol.
    3. Calc liq distance; prioritize near-liq for frequent updates.
    4. Display shorts/longs separately; append open orders + USDC.
  - **No Formulas Shared**: Relies on Hyperliquid API responses (e.g., `position: {szi: size, entryPx: entry, liqPx: liq_price}`).

- **Mathematical/Statistical Concepts**:
  - Backtests: Strong on liq levels (visual/hourly bars correlate with whale closes), but flawed—**exact liq price inaccessible** (exchange-only).
  - Rate Limiting: IP-based; visible in dashboard (e.g., during high-freq scans).

## Development Tips & Best Practices
- **Coding Tips**:
  - **Parallelism**: ThreadPoolExecutor for chunked address scans (adjust `num_threads`); combine results post-scan.
  - **Priority Updates**: Track "hot" addresses (< liq threshold); separate background worker updates them faster than full 5k scan.
  - **Error Handling**: Retry API calls on exception; petition failed requests.
  - **Display**: `os.system('clear')` + formatted tables; color-code with ANSI (toggleable).
  - **Data Persistence**: Always save to CSV (`liquidations.csv`); enables bots/agents/backends.
  - **Rate Limit Mitigation**: Chunk scans (e.g., 500 addr/chunk); monitor logs.

- **Best Practices**:
  - Config vars at top: `MIN_LIQ_SIZE`, `MEGA_THRESHOLD=50000000`, `HIGHLIGHT_THRESHOLD=50000`, `top_n_levels=10`, `scan_interval=60s`.
  - Filter orders: Sort by liq distance; show only 3 closest/relevant.
  - Separate spot/perp: Fetch USDC balance for risk context (top 2 to save calls).

- **Common Pitfalls**:
  - Ignoring open orders → misread magnets (e.g., assume liq pull, but close order reverses).
  - Full 5k scans slow → use priority + chunking.
  - No current price → can't rank distances.

- **Optimization**:
  - Threads for speed; sleep between full scans.
  - Get prices once per cycle (multi-symbol).
  - Ignore/experiment with HL's 6 liq strategies (future work).

## Tools & Technologies
- **Platform**: **Hyperliquid** (perp DEX; open APIs: `/info` for positions/orders/prices).
- **Language/Libraries**: Python; `requests` (implied for API), `concurrent.futures.ThreadPoolExecutor` (parallel), `csv` (save), `os/sys` (clear/display).
- **Data Sources**:
  - Addresses: Hyperliquid explorer → top depositors (txt file, ~5k).
  - APIs: `get_user_open_orders(user)`, `userState` (positions), `spotPosition` (USDC), `ticker` (prices).
- **Dev Environment**: Terminal dashboard (live refresh); Discord for code drops (Quantite group).
- **Other**: Hourly bars for validation; rate limit logging.

## Actionable Insights
1. **Setup Addresses**: Scrape top 5k from Hyperliquid explorer (deposits section) → `addresses.txt`.
2. **Run Dashboard**:
   ```
   python dashboard.py  # Loads configs, scans every 60s
   ```
3. **Key Functions to Implement**:
   - `get_user_open_orders(user)` → `/exchange/open_orders?user=user`.
   - `format_orders_compactly(orders, liq_price, side)`: Sort by |price - liq_price|, top 3, `B/S price`.
   - `display_liquidation_risk(positions, prices)`: Calc distances, sort, highlight >thresholds.
   - Workers: `full_worker_scan()` (chunk 5k), `priority_update_worker()` (hot list).
4. **Configs**:
   | Param | Default | Purpose |
   |-------|---------|---------|
   | `MIN_LIQ_SIZE` | Varies | Filter small liqs |
   | `MEGA_THRESHOLD` | 50M | Red highlight |
   | `scan_interval` | 60s | Refresh |
   | `top_n_levels` | 10 | Display limit |
5. **Testing**:
   - Monitor live whales (e.g., $79M short).
   - Validate vs. hourly bars (whale closes = big candles).
   - CSV for backtests/agents.
6. **Extend**: Add HL liq engine monitoring; bot on open orders.

## Important Notes & Warnings
- **Risks**: High leverage → inevitable liq; whales dominate (10-20x size).
- **Limitations**:
  - **No Exact Liq Price**: Exchange executes; backtests over-optimistic.
  - Short-term patterns (e.g., 3-day whale closes) ≠ forever rules.
  - Rate limits (IP-based) during bursts; low-liq markets amplify order impact.
- **Caveats**: Thesis (liqs as magnets) is **idea only**—test rigorously. Dashboard for monitoring, not plug-and-play signals.
- **Edge Cases**:
  - Empty orders → true magnet.
  - Multi-accounts (whales split).
  - Spot USDC=0 → pure liq risk.
  - Closed positions vanish from view.