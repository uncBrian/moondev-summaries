# Day 59 Day 59   Aster vs Hyperliquid Dashboard.en

*Summary generated from transcript*

---

# Aster vs Hyperliquid Dashboard Summary

## Overview
This video (Day 59) introduces a custom Python dashboard comparing **Aster** (Binance's new decentralized perpetuals DEX, led by CZ's competitive vision) and **Hyperliquid** (established perp DEX with prior airdrop success). The goal is data-driven evaluation of Aster's potential to capture market share from Hyperliquid, informing decisions on bot development, airdrop farming, or token appreciation. 

Key metrics tracked: **Total Open Interest (OI)** (sum of all open positions in USD) and **24-hour volume** across all symbols. Dashboard runs **every 4 hours**, persists data in CSV for historical analysis, shows % growth/decline, market share, and visualizations. Early data (first ~24 hours post-launch): Aster OI at $267M (up 6.4%), volume $1.1B (up 14%); Hyperliquid OI $15B (down 8%), volume $14B (down 30%). Aster valued at ~$4B (hype-driven); Hyperliquid 3-5x higher. Speaker neutral: "Let data decide" vs hype debates.

No live trading bots shown (teased for future), but dashboard aids allocation (e.g., port bots to Aster if growth sustains).

## Key Concepts & Technical Details
- **Core Metrics**:
  - **Open Interest (OI)**: Total value of all open positions across symbols, converted to USD using current mark price from ticker.
    - Calculation: For each symbol, fetch OI (raw) × price → sum across all symbols.
  - **24h Volume**: Sum of 24-hour trading volume across symbols (in USD via price).
  - **% Change**: `(current - previous) / previous × 100`, compared every 4 hours.
  - **Market Share**: Aster metrics / (Aster + Hyperliquid) × 100 (e.g., 1.9% OI share; speaker notes potential inaccuracy).
  - **Growth Tracking**: Baseline from first run; shows daily/periodic trends (e.g., Aster +6.4% OI vs Hyperliquid -8%).

- **No Trading Strategies**: Pure monitoring tool. Insights for **perp DEX bot allocation** (e.g., if Aster volume > Hyperliquid decline, prioritize Aster for airdrop eligibility).
- **API Differences**:
  | Exchange   | API Fetch Method                  | Symbols | Speed                  |
  |------------|-----------------------------------|---------|------------------------|
  | **Aster** | Per-symbol loop (94 symbols); `/openInterest/{symbol}`, `/ticker/{symbol}` | ~94    | Slower (~1-2 min; 1s rate limit) |
  | **Hyperliquid** | Bulk fetch all OI/volume at once | Many   | Very fast (~seconds)  |

- **Data Flow**:
  1. Fetch all symbols.
  2. Loop symbols → OI + 24h ticker (price/volume) → USD totals.
  3. Append to CSV history.
  4. Compute % changes, ratios (e.g., volume/OI).

- **Quantitative Methods**:
  - Aggregation: `total_oi += float(oi) * price; total_volume += float(volume)`.
  - Top-10 tables: Sort DataFrame by OI/volume descending.
  - Visuals: Line plots (OI/volume over time), % change from baseline, market share pie/bar.

## Development Tips & Best Practices
- **Coding Tips**:
  - Use **classes** for collectors (e.g., `AsterOpenInterest`, `HyperliquidOpenInterest`) with methods: `get_all_symbols()`, `collect_all_data()`, `display_summary()`.
  - **Persistent Storage**: Load/save Pandas DataFrame to CSV for history (e.g., `df.to_csv('data/oi_history.csv', index=False)`).
  - **Error Handling**: Try/except on API calls; skip invalid symbols.
  - **Rate Limiting**: `time.sleep(1)` between Aster calls to avoid bans.
  - **Colorful Output**: `colorama` for console tables (green/red for +/− %).
  - **Tabulation**: `tabulate` for aligned tables (e.g., `tablefmt="grid"`).
  - **Scheduling**: `while True: collect(); time.sleep(4*3600)` for 4h intervals (configurable).

- **Best Practices**:
  - Modular imports: Main dashboard imports collectors (e.g., `from collectors.aster_open_interest import AsterOpenInterest`).
  - Progress printing: `print(f"Processed {i+1}/{len(symbols)}: {symbol}")`.
  - Show last N records (e.g., 10 rows = 40h history).
  - Evolve dashboard: Add token prices (Aster/Hyperliquid) vs OI/volume correlation.

- **Common Pitfalls**:
  - Aster: Must loop symbols (no bulk endpoint yet); expect 1-2min runtime.
  - Early data noise: Single-day drops (e.g., Hyperliquid -30%) may be anomalies.
  - Over-reliance on hype: CZ competitive (killed Luda/FTX), but data > predictions.

- **Optimization**:
  - Hyperliquid: Bulk API → instant.
  - Cache symbols list.
  - Increase interval if compute-heavy (e.g., 8-12h).
  - Future: Aster bulk endpoint could speed up.

## Tools & Technologies
- **Languages/Libraries**:
  - Python (core).
  - `pandas`: DataFrames, CSV I/O, sorting/top-10.
  - `matplotlib`: Plots (OI/volume lines, % change, market share).
  - `tabulate`: Console tables.
  - `colorama`: Colored terminal output.
  - `requests`/`httpx` (implied): API calls (e.g., `requests.get(f"{ASTER_API}/openInterest/{symbol}")`).
  - `time`: Sleep/rate limiting.
- **APIs/Data Sources**:
  - **Aster API**: Base URL (not specified, but endpoints: `/openInterest/{symbol}`, `/ticker/{symbol}` for price/volume/OI).
  - **Hyperliquid API**: Bulk `/info` (all symbols OI/volume at once).
- **Environments**: Local Python script; runs in terminal (Discord code drop promised). Data saved to `./data/` folder (CSVs + PNG plots).

## Actionable Insights
1. **Setup**:
   - Create `collectors/` folder with `aster_open_interest.py`, `hyperliquid_open_interest.py`.
   - Main script: `dashboard.py` → imports collectors → `Dashboard().run_schedule(interval_hours=4)`.

2. **Run Process**:
   ```
   # Pseudo-main
   if __name__ == "__main__":
       dashboard = OIDashboard()
       dashboard.run_schedule(interval_hours=4)
   ```
   - Loads CSV → Collects Aster/Hyperliquid → % changes → Table + plots → Save CSV → Sleep.

3. **Key Functions**:
   - `collect_all_data()`: Loop symbols → sum OI/volume USD.
   - `calculate_changes()`: Load prev CSV → % delta.
   - `display_table()`: Tabulate totals, ratios, % changes, last 10 rows.
   - `create_visualizations()`: Save PNGs (OI/volume compare, market share).

4. **Configuration**:
   - `INTERVAL_HOURS = 4`.
   - Rate limit: 1s.
   - History file: `oi_history.csv` (cols: timestamp, aster_oi, aster_vol, hyper_oi, hyper_vol, etc.).

5. **Testing/Validation**:
   - Manual run: `dashboard.collect_current_data()` → verify totals match exchange dashboards.
   - Check top-10 symbols for sanity.
   - Monitor 1-2 weeks for trends (e.g., sustained Aster growth → build bots).

## Important Notes & Warnings
- **Risks**: No trading advice; pure monitoring. Hype (Aster $4B val) vs data (tiny share). CZ competitive, but unproven.
- **Limitations**:
  - Aster API immature (per-symbol only; expect improvements).
  - Short history (<48h): Stats insignificant (e.g., 6.4% vs -8% not conclusive).
  - Market share calc unverified.
  - No token price integration yet.
- **Edge Cases**:
  - API errors: Skip symbols, log exceptions.
  - Zero-volume symbols: Ignore in sums.
  - High volatility: Daily snapshots miss intra-day swings.
  - Bot Dependency: Dashboard non-real-time (4h); don't base live bots on it directly.
- **Caveats**: Speaker built early Hyperliquid bots (airdrop wins); watching for Aster airdrop. "Data > debates"; no directional bets. Code ~410 lines; screenshots/Discord for full. Aster bots feasible (Claude-assisted, robust API). 

*Run dashboard 1-2 weeks to assess bot porting (e.g., if Aster >10% growth).*