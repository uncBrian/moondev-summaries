# Day 58 day 58    gap up strategy & gap tool.en

*Summary generated from transcript*

---

# Day 58: Gap Up Strategy & Gap Tool Summary

## 1. Overview
This video covers a **long-only gap up trading strategy** for crypto, adapted from stock market concepts by "gapping" continuous crypto data to simulate traditional market gaps. The strategy combines a **gap up entry at simulated market open** (9:30 AM EST) with the **Ultimate Oscillator** indicator for confirmation, plus trend strength (ADX/DI) and bullish divergence checks. It uses **1-hour gapped data** (500 weeks from Coinbase) filtered to **9:30 AM - 4:00 PM EST, Monday-Friday** for higher liquidity periods. Backtest results show exceptional performance (unoptimized: **58,000% return** vs. buy-and-hold **36,000%** over ~3,490 days), but the presenter cautions over-optimization. Full code ("gap strategy long ultimate OG") and gap tool script are on GitHub (Quantite members); gap tool creates market-hour-only CSVs from full OHLCV data. Inverse (non-gap) and short versions underperformed.

## 2. Key Concepts & Technical Details
### Trading Strategies & Techniques
- **Core Strategy**: Gap Up Long Ultimate OG (long-only).
  - **Entry**: Only on **gap up days** at **simulated market open** (first bar after 9:30 AM EST filter).
  - Primary signal: **Gap up** (daily gap calculation: compares previous close to current open).
  - Confirmations:
    - **Strong long score** from Ultimate Oscillator composite.
    - **Trend strength score** via ADX and DI+ / DI-.
    - **Bullish divergence**: Price vs. Ultimate Oscillator (lower price lows but higher Ultimate lows).
  - **Composite Scoring**: Gap signal is **primary**; weighted **Ultimate scoring** for long bias; requires threshold for entry.
- **Gap Simulation**: No natural gaps in 24/7 crypto, so filter data to stock hours → creates artificial "overnight" gaps.
- **Exit Rules**: Configurable **take-profit**, **stop-loss**, and **risk multiplier** (based on ATR for volatility-adjusted sizing).
- **Other Ideas Tested**:
  - Short versions: Underperformed.
  - Inverse (no gap filter): Worse results.
  - Potential extensions: Morning-only, afternoon-only, or custom session gaps.

### Technical Implementations & Indicators (TA-Lib)
- **Indicators Used**:
  | Indicator | Purpose | Details |
  |-----------|---------|---------|
  | **Ultimate Oscillator** | Momentum scoring (primary long score) | Multi-timeframe weighted (BP/True Range); divergence with price. |
  | **ADX** | Trend strength score | Threshold-based (e.g., >25 for strong trend). |
  | **DI+ / DI-** | Directional movement | Bullish if DI+ > DI-. |
  | **ATR** | Volatility (stop-loss, risk sizing) | Stop-loss = ATR * risk multiplier. |
  | **CCI** | Momentum | Additional filter in scoring. |
  | **Volume** | Volume analysis | Confirms signals (not quantified in transcript). |
- **Data Flow**:
  1. Load gapped 1H OHLCV CSV.
  2. `init()`: Pre-compute daily gaps, indicators (pandas/TALib arrays).
  3. `next()` (per-bar logic):
     - Check market open + gap up.
     - Compute composite scores.
     - Enter if long score strong.
     - Set SL/TP.

### Mathematical/Statistical Concepts
- **Daily Gap Calc**: `gap = current_open - prev_close` (positive for gap up).
- **Trend Strength Score**: Composite from ADX + DI comparison (exact formula not shown; qualitative "strong" threshold).
- **Bullish Divergence**: Pivot-based: Recent price low < prior low, but Ultimate low > prior low.
- **Backtest Metrics** (unoptimized, 1H 500-week gap data):
  | Metric | Value | Notes |
  |--------|-------|-------|
  | Total Return | **58,000%** | vs. Buy-Hold **36,000%**. |
  | Optimized Return | **323,000%** | 10x buy-hold; avoided in live due to curve-fitting. |
  | Sharpe | Solid (penalizes upside volatility) | Prefer **Sortino** for crypto (focuses downside). |
  | Expectancy | **0.97** | Target >0.9; improves post-optimize. |
  | Days | **3,490** | Long history; low commissions tested. |

No explicit formulas beyond standard TA-Lib; custom scoring is heuristic-weighted.

## 3. Development Tips & Best Practices
- **Coding Tips**:
  - **Gap Tool**: Simple script – load CSV → copy to avoid original mods → convert UTC to EST → filter 9:30-16:00 weekdays → print stats → save gapped CSV.
  - Use pandas for timezones (`tz_convert`), datetime for market filters (weekends out).
  - Pre-compute indicators in `init()` for speed; per-bar `next()` for signals.
  - Modular class: `GapUltimateStrategy` with params (e.g., `take_profit`, `risk_multiplier`).
- **Best Practices**:
  - **Differentiate Data**: Gap data → unique edge vs. standard 24/7 OHLCV.
  - **RBI Workflow**: **Research** (backtest), **Backtest** (stress test), **Implement** with **tiny size** live.
  - Experiment: Chop sessions (e.g., morning vs. full day) for liquidity/time-based edges.
  - Test multiple data granularities/sources (e.g., 1H best here).
- **Common Pitfalls**:
  - Over-optimization: Unoptimized already strong; optimized "too good to be true."
  - Assume taker fees (realistic but conservative).
  - Ignore liquidity: Gap filter exploits stock-like behavior.
- **Optimization**:
  - Hyperopt params (shown but cautioned).
  - Higher commissions in tests for robustness.

## 4. Tools & Technologies
- **Libraries/Frameworks**:
  - **TA-Lib**: All indicators (ADX, Ultimate, ATR, CCI).
  - **Pandas**: Data loading, timezone handling, filtering, CSV I/O.
- **Platforms/APIs/Data**:
  - **Coinbase API**: Fetch 500 weeks 1H data (bootcamp tutorial referenced).
  - **Hyperliquid**: Real fees (taker: basic pricing; low in this test).
  - **Custom Backtester**: `run_backtest()` with commissions, metrics (Sharpe/Sortino/Expectancy).
- **Development/Sharing**:
  - **GitHub**: Full code/backtests (Quantite access).
  - **Discord (Quan Elite/Quantite)**: Data files, updates.
  - Python scripts: Gap tool (`gap_data.py`?), strategy class.

## 5. Actionable Insights
1. **Implement Gap Tool**:
   - Input: Full UTC OHLCV CSV path.
   - Config: EST timezone, market hours (9:30-16:00), Mon-Fri filter.
   - Run: `gap_data(input_path)` → outputs gapped CSV + stats.
   - Example: `create_market_hour_filters()`, `filter_out_weekends()`, combine → save.
2. **Run Strategy**:
   - Load gapped 1H CSV (e.g., BTC/USDT).
   - Init strategy: Set `ultimate_oscillator`, `adx`, `risk_multiplier`, SL/TP.
   - Backtest: `bt = Backtest(data); bt.run()`.
3. **Get Data**: Coinbase API → 500 weeks 1H → gap it.
4. **Test/Validate**:
   - Stress: Vary sessions, commissions, data sources.
   - Metrics: Expectancy >0.9, Sortino priority.
   - Live: Tiny size post-RBI.

## 6. Important Notes & Warnings
- **Risks**: Crypto volatility → Sharpe penalizes upside; use **Sortino**. Massive returns (**58k-323k%**) "too good to be true" → **overfitting risk**, curve-fit to history.
- **Limitations/Caveats**:
  - Long-only best; shorts weaker.
  - Assumes taker fees (realistic but test maker).
  - Gap sim works for liquidity but untested live slippage.
  - Unoptimized preferred; optimized suspicious.
- **Edge Cases**:
  - No gaps mid-day (entry only at "open").
  - Weekends/holidays: Filtered out.
  - Short data history or non-1H: May degrade.
  - **Live Caution**: Backtest → tiny size only; "unlimited ideas" → iterate fast but validate.