# Day 24 (day 24) liquidations + sma was a big win.en

*Summary generated from transcript*

---

# Video Summary: Day 24 - Liquidations + SMA Was a Big Win

## Overview
This video documents **Day 24** of an algorithmic trading bootcamp, focusing on enhancing a **liquidation-based trading strategy** with a **Simple Moving Average (SMA)** filter. The presenter tests the hypothesis of buying large liquidations only during **trending markets (price > SMA)**, which fails dramatically. Flipping to **price < SMA** (downtrending) yields exceptional backtest results (123-153% return over 43 days). Emphasis is on iterative testing, embracing wrong ideas, and walk-forward validation. Data is from 43 days of liquidation tracking (~30+ trades) on a small token (exaggerated returns; similar outperformance on SOL). Live testing and unoptimized results are highlighted to build confidence.

## Key Concepts & Technical Details
- **Liquidations Defined**: Forced closure of leveraged positions (e.g., $100 at 10x leverage → $1,000 exposure; liquidated on 10% adverse move). Exchanges like **Binance** execute these, creating large unwilling sells. **Thesis**: Large liquidations (> threshold) signal cheap buys, especially in downtrends (price < SMA), as price dips below SMA during cascades.
  
- **Core Strategy (Liquidation Buys)**:
  - **Entry**: Buy when `liquidations > liquidation_threshold` **AND** `close < SMA` **AND** not in position.
  - Includes stops and take-profits on entry.
  - Original (no SMA): **Sharpe 1.1**, **37% return**, **Max DD 34%**, **6% exposure time**, vs. **Buy & Hold -24%**.
  - Failed Variant (price > SMA): **-7% return** (logical flaw: longs liquidate below SMA).
  - Winning Variant (price < SMA): **123% return** (unoptimized, prior params), **153% optimized**, **3.5% exposure**, **Max DD improved**. Annualized ~**66,000%** (skeptical due to short data).

- **SMA Integration**:
  - Calculated on minute/5-min data (matching liquidation granularity).
  - Function to compute SMA (not run every tick for efficiency).
  - Timeframes considered: Hourly/4H/daily for trend context, but implemented on intraday data.

- **Backtesting Metrics**:
  - Exposure time: Low (3.5-6%) → Capital safe in stables most of time.
  - **Walk-Forward Style**: Use prior week's optimized thresholds on new unseen data (e.g., 123% unoptimized → more reliable than re-optimizing to 153%).
  - Commission: Doubled to **0.2%** (vs. real 0.1%) to simulate slippage/uncontrollables.

- **Data Handling**:
  - Liquidation CSV: Columns for size, forward-filled for missing data.
  - Aggregates large liquidations (e.g., $750k, $160k examples).

- **No Explicit Formulas**, but implied:
  - SMA: Standard `pd.Series.rolling(window).mean()` (window unspecified, tunable).
  - Thresholds: Optimized via backtest (e.g., liq size > X).

## Development Tips & Best Practices
- **Iterative Hypothesis Testing**: Start with a thesis (e.g., buy liquidations in uptrends), test rigorously, pivot on failure (opposite worked 4x better). **No bad ideas**—wrongs lead to rights.
- **Avoid Over-Optimization**: Prefer walk-forward (prior params on new data) over weekly re-optimization to prevent curve-fitting.
- **Pessimistic Backtesting**:
  - Double commissions (0.2%) to worst-case slippage.
  - Make results "look worse" initially → upward surprise in live.
- **Efficiency**: SMA computed selectively (not every tick); backtest runs on fixed intervals (1/5-min).
- **Capital Management**: Low exposure (3.5%) frees capital for other strategies.
- **Pitfalls Avoided**:
  - Thesis mismatch: Liquidations cluster below SMA (downtrends).
  - Short data: 43 days → Not statistically significant (>30 trades minimum).
  - Assumptions: Backtest buys at exact liq price (real: liq lasts seconds, slippage).

- **Optimization Technique**: Run initial backtest with prior params, print stats, then optimize → Compare for confidence.

## Tools & Technologies
- **Languages/Libraries**:
  - **Python** with **Pandas** (`pd.read_csv`, forward fill `ffill()`, column renames).
- **Backtesting Framework**: Custom class-based (e.g., `LiquidationStrategy` init with params; likely **Backtrader** or similar—runs every data interval, checks conditions, applies stops/TP).
- **Data Sources/APIs**:
  - **Binance** liquidation feeds (track all-day via websocket/earlier bootcamp scripts).
  - CSV storage: `liq_size.csv` (aggregated sizes).
- **Data Processing Script**: `cut_it_up.py` (filters raw Binance liq data):
  - Symbol whitelist (e.g., add Pepe with adjustments).
  - Handles all tokens/sizes → Filters to desired (e.g., ETH, small tokens, SOL).
- **Environments**: Bootcamp context (Discord for Q&A); assumes prior days' liq collection code.

## Actionable Insights
1. **Implement SMA Filter**:
   - In strategy class: Init SMA params, compute via rolling function.
   - Entry: `if liq > threshold and close < sma_value and not self.position: self.buy() + stops/TP`.

2. **Backtest Workflow**:
   - Load/process CSV: `df = pd.read_csv('liq_size.csv'); df.ffill()`.
   - Run initial: Use prior thresholds, print stats (Sharpe, return, DD, exposure).
   - Optimize: Tune liq_threshold, SMA window → Re-run.
   - Double commission: `commission=0.02`.

3. **Data Pipeline**:
   - Collect liq via Binance (Days 2-3 bootcamp).
   - Process with `cut_it_up.py`: Whitelist symbols, aggregate sizes → `liq_size.csv`.

4. **Live Testing**: Deploy unoptimized (prior params) on new data for realism.

5. **Params to Tune**:
   - Liq threshold (from prior optimizations).
   - SMA window (intraday, e.g., match 1/5-min data).

## Important Notes & Warnings
- **Risks**:
  - **High Returns Skeptical**: 123-153% in 43 days → Annualized 66k% "too good to be true." Even 1/3 is viable, but expect degradation.
  - **Slippage/Execution**: Assumes exact liq price buy; real liqs are <seconds, market impact high.
  - **Leverage Risks**: Mimics leveraged cascades—use stables for safety.
  - **Low Exposure Good**: 3.5% time in market → But idle capital opportunity cost.

- **Limitations/Caveats**:
  - **Short Dataset**: 43 days, small token (exaggerated vol); test on SOL/ETH.
  - **Statistical**: >30 trades OK, but not "super significant."
  - **Past ≠ Future**: "Just an indicator"; live test essential.
  - **Edge Cases**: Missing data (forward fill), zero-liq periods, multi-symbol filtering.

- **Philosophy**: **Be wrong often**—test everything. Progress via iteration, not ego. Zero-assumptions origin: Ignore priors, try new.