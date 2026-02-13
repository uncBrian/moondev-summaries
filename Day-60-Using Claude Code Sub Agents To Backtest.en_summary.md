# Day 60 Using Claude Code Sub Agents To Backtest.en

*Summary generated from transcript*

---

# Day 60: Using Claude Code Sub Agents To Backtest

## Overview
This video (Day 60 of a series) demonstrates the use of **Claude Code sub agents** to automate and accelerate algorithmic backtesting for trading strategies. The creator introduces a custom **"Back Test Architect" (or Orchestrator) sub agent**, which acts like a "virtual employee" that builds complete backtest code for specified strategies (e.g., Bollinger Bands, ADX, VWAP, and combinations) and tests them **across 25 diverse data sources** in parallel. This evolves backtesting from manual coding (2-4 hours per test) → AI-assisted (1 hour) → agent-driven (parallel, compounding speed gains). The agent handles code generation, stats extraction, and multi-data validation, enabling rapid idea testing. Emphasis on building confidence in strategies that perform across **multiple markets/assets** (crypto, stocks, futures).

## Key Concepts & Technical Details
- **Trading Strategies Discussed**:
  - **Bollinger Bands** (mispronounced as "Ballinger/Bowlinger"): Mean-reversion/momentum strategy using bands.
  - **ADX (Average Directional Index)**: Trend strength indicator.
  - **VWAP (Volume Weighted Average Price)**: Intraday mean-reversion around volume-weighted price.
  - **Combinations**: 4-6 hybrid strategies mixing the above (e.g., Bollinger + ADX + VWAP filters).

- **Backtesting Framework**:
  - **Multi-Data Tester**: Core script (`multi_data_test.py` or similar) runs a single strategy across **25+ data sources** (e.g., Solana, Ethereum, BTC, Apple, Nvidia, Tesla, futures; sources: Coinbase, Interactive Brokers (IB), Yahoo Finance).
  - **Data Loading**: `universal_data_loader` function handles **varying formats/headers** (e.g., different columns across platforms). Customizable paths to directories with CSV data (e.g., 250-1000 weeks of OHLCV data).
  - **Backtest Execution** (`test_on_all_data` function):
    1. Load data for each source.
    2. Run strategy logic.
    3. Extract **key performance metrics**:
       | Metric          | Description |
       |-----------------|-------------|
       | **Sharpe Ratio** | Risk-adjusted return. |
       | **Sortino Ratio** | Downside risk-adjusted return. |
       | **ROI** | Total return. |
       | **Final Peak Equity** | Peak portfolio value. |
       | **Max Drawdown** | Largest peak-to-trough decline. |
       | **Avg Drawdown** | Average drawdown. |
       | **Win Rate** | % profitable trades. |
       | **Equity Curve** | Cumulative PnL plot. |
    4. Save per-dataset CSVs in `/stats` folder + aggregated summary (win rates, returns across all sources).

- **Agent Workflow**:
  - Input: Strategy names (e.g., "Try Bollinger Band, ADX, VWAP strategies and combinations").
  - Output: Generates full backtest scripts → Optionally runs them → Multi-data tests → Stats summary.
  - **Parallelism**: Agent builds/tests multiple strategies concurrently.

- **Quantitative Insights**:
  - **Cross-Market Validation**: Strategies profitable on **multiple datasets** (e.g., crypto + stocks) are prioritized for higher confidence (avoids overfitting to one asset).
  - No explicit formulas shown, but implies standard backtest calcs (e.g., Sharpe = (mean return - risk-free)/std dev).

## Development Tips & Best Practices
- **Agent Prompting**:
  - Initial prompt: "Build backtests for [strategies] using multiple data sources (25 datasets). Reference multi-data tester."
  - Claude auto-refines the prompt for better performance.
  - Include **README.md** (260+ lines) in agent environment for instructions.

- **Coding Tips**:
  - Use **personal-based agents** (reusable across projects) vs. project-based.
  - Add key files (README, multi_data_test.py) to agent's file context via editor (ESC → Edit → Paste).
  - **Parallel Execution**: Run multiple agent terminals/Cursor instances simultaneously for 5x+ speed (e.g., one agent builds while another tests).
  - Save **all outputs** to `/results` and `/stats` folders for review/GitHub push.
  - Adjust headers easily: Prompt Claude/Cursor: "Fix headers for [platform] data."

- **Pitfalls to Avoid**:
  - Reprompting daily without agents (wasteful).
  - Single-dataset testing (low confidence).
  - Overlooking data format diffs (Coinbase/IB/Yahoo vary).

- **Optimization**:
  - Scale datasets (10-50+).
  - Let agents run asynchronously while researching (books/podcasts → Apple Notes for compounding ideas).
  - Future: LLMs for auto-review of stats folders.

## Tools & Technologies
- **Core Tool**: **Claude Code** (Claude.ai agents feature; create via "Agents" → "Create New Agent").
- **Development Environment**: **Cursor** (AI code editor; integrated terminals for parallel runs).
- **Data Sources/APIs**:
  - Coinbase, Interactive Brokers (IB), Yahoo Finance.
  - Custom CSVs (OHLCV: Open, High, Low, Close, Volume).
- **Storage/Sharing**: GitHub (updated repo with stats/results), `/backtest` folder explosion from rapid testing.
- **Communities**: Quant Elite (access to full GitHub/code).
- **Other**: Apple Notes (idea compounding), multiple terminals.

## Actionable Insights
1. **Set Up Back Test Architect Agent**:
   - Claude Code → Agents → Create New → **Personal** base.
   - Prompt: "You are the back test orchestrator. Build/test strategies on 25 data sources using multi_data_test.py. Reference README."
   - Add files: Paste README + multi_data_test.py into agent editor.

2. **Run Multi-Data Test**:
   ```
   # Example usage (from README)
   data_paths = ['/path/to/solana.csv', '/path/to/eth.csv', ..., '/path/to/tesla.csv']  # 25 paths
   strategy_script = 'bollinger_backtest.py'  # Agent-generated
   test_on_all_data(strategy_script, data_paths)
   ```
   - Outputs: Per-dataset CSVs + summary table.

3. **Test Strategies**:
   - Prompt agent: "Build 4-6 backtests: Bollinger Bands, ADX, VWAP, combos. Test on all 25 sources."
   - Run generated code manually for visuals (equity curves).

4. **Validation**:
   - Review `/stats` summaries: Prioritize strategies with consistent **win rates/ROI** across 70%+ datasets.
   - Parallel: Open 2-4 terminals, assign different strategy batches.

## Important Notes & Warnings
- **Risk Considerations**: Backtests ≠ live trading. Cross-dataset success boosts confidence but doesn't guarantee (e.g., slippage, fees, regime shifts ignored).
- **Limitations/Caveats**:
  - Data must be pre-downloaded/custom paths (no live API pulls shown).
  - Headers vary by source—manual tweaks needed initially.
  - Agent may run code itself (less control); prefer manual runs for plots.
  - Compute-intensive for 25+ datasets (use parallelism).
- **Edge Cases**:
  - Short datasets (e.g., 250 weeks) may skew stats.
  - Illiquid assets (e.g., futures) could amplify drawdowns.
  - Over-reliance on agents: Still review code/stats manually.
- **Future Potential**: Scale to 20-30 agents ("team"); AI auto-reviews results. 5x speed gain enables backlog clearing.