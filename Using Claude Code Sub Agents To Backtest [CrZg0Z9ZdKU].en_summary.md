# Using Claude Code Sub Agents To Backtest [CrZg0Z9ZdKU].en

*Summary generated from transcript*

---

# Summary: Using Claude Code Sub Agents To Backtest [CrZg0Z9ZdKU].en

## 1. Overview
This video demonstrates an automated backtesting workflow using **Claude Code sub-agents**, specifically a **"backtest orchestrator"** or **"backtest architect" sub-agent**. The agent automates building trading strategy code (e.g., Bollinger Bands, ADX, VWAP, and combinations) and tests them across **25 diverse data sources** (crypto like Solana/Ethereum/BTC, stocks like Apple/Nvidia/Tesla, futures; from providers like Coinbase, Interactive Brokers, Yahoo). 

The core innovation is speeding up backtesting from hours (manual coding) → 1 hour (AI-assisted) → minutes (parallel sub-agents). It emphasizes **multi-data testing** for confidence in strategy robustness, saving stats like Sharpe ratio, ROI, drawdowns to CSVs for review. No deep strategy math is covered—focus is on automation infrastructure.

## 2. Key Concepts & Technical Details
- **Trading Strategies Discussed**:
  - **Bollinger Bands** (referred to as "Ballinger band" or "bowlinger").
  - **ADX** (Average Directional Index).
  - **VWAP** (Volume Weighted Average Price).
  - **Combinations**: Mix of 2–3 strategies or all three; aim for **4–6 strategies per run**.
  - No formulas or parameters detailed—agent generates code based on prompts.

- **Backtesting Workflow**:
  - Sub-agent builds strategy code (e.g., entry/exit logic).
  - Runs/tests on **all 25 data sources** in parallel.
  - Extracts & summarizes **key metrics** per dataset:
    | Metric          | Description |
    |-----------------|-------------|
    | **Sharpe Ratio** | Risk-adjusted return. |
    | **Equity (Final/Peak)** | Final equity value and peak equity. |
    | **ROI** | Total return on investment. |
    | **Sortino Ratio** | Downside risk-adjusted return. |
    | **Max Drawdown** | Largest peak-to-trough decline. |
    | **Avg Drawdown** | Average drawdown. |
    | **Win Rate** | % of profitable trades. |
  - Outputs: CSVs in `/stats` folder + equity curves/visuals; aggregate summary of win rates/returns **across datasets**.

- **Multi-Data Tester Framework** (core code: `multi_data_test_copy.py` or similar):
  - **Data Loading**: `universal_data_loader` handles varied formats/headers (e.g., Coinbase vs. IB vs. Yahoo). Adjust headers manually if needed (e.g., via Cursor/Claude: "adjust these headers").
  - **Test Function**: `test_on_all_data()` loops over data paths, runs backtest, extracts stats, saves CSVs.
    - Input: List of **data directories** (e.g., 250–1000 weeks of OHLCV data).
    - Customizable: Add/remove sources (e.g., 10–50 datasets).
  - **Parallelism**: Supports multiple terminals/instances for concurrent runs.
  - Stats extraction prioritizes CSV export for post-analysis (manual review or future LLM summarization).

- **No Mathematical/Statistical Formulas**: Video focuses on implementation, not derivations (e.g., no Bollinger std dev calc or ADX smoothing).

## 3. Development Tips & Best Practices
- **Coding Tips**:
  - Prompt sub-agent with strategy names + "use multiple data sources (25)".
  - Agent auto-generates/runs code but **manually run for visuals** (equity curves in results tab).
  - Include **README** (260+ lines) in agent env for instructions on multi-data tester.
  - Use **personal-based agents** (reusable across projects vs. project-based).

- **Best Practices**:
  - **Parallel Execution**: Multiple terminals/Cursor instances—5x speed boost claimed.
  - **Research Compounding**: Log ideas/books/podcasts/YouTube to Apple Notes; feed into prompts.
  - **Robustness Check**: Prioritize strategies profitable on **multiple datasets** (e.g., crypto + stocks + futures).
  - **File Management**: Save everything to `/results` and `/stats` folders; push to GitHub.

- **Common Pitfalls**:
  - Data header mismatches across providers—fix via AI ("adjust headers").
  - Over-reliance on agent-run stats; verify manually.
  - Don't reprompt daily—sub-agents remember tasks.

- **Optimization**:
  - Scale data sources (more = better confidence).
  - Run agent in background; queue ideas.

## 4. Tools & Technologies
- **Core Framework**: **Claude Code** (sub-agents: create via "Agents" → "Create New Agent").
- **IDEs/Editors**: **Cursor** (for editing agent prompts/files).
- **Libraries/Frameworks**: Implied Python backtrader/vectorbt-style (not specified); universal loader for pandas/OHLCV.
- **Data Sources/APIs**:
  - Providers: **Coinbase**, **Interactive Brokers (IB)**, **Yahoo Finance**.
  - Assets: Solana, Ethereum, BTC, Apple (AAPL), Nvidia (NVDA), Tesla (TSLA), futures.
  - Formats: CSV directories (custom weeks: 250–1000).
- **Storage/Sharing**: **GitHub** (full repo updated; Quant Elite community access).
- **Environments**: **Apple Notes** (research dump); multiple terminals.

## 5. Actionable Insights
- **Sub-Agent Setup Steps**:
  1. In Claude Code: Agents → Create New → **Personal-based**.
  2. Prompt: "Build backtests for [strategies]. Use backtest orchestrator: generate code, test on 25 data sources via multi-data tester."
  3. Add files to agent env: `multi_data_test_copy.py` + **README** (paste instructions).
  4. Edit via "View Agent" → "Open in Editor" → ESC → Edit.
  5. Run: Prompt agent (e.g., "Try Bollinger + ADX + VWAP combos").

- **Multi-Data Tester Usage**:
  1. Define `data_sources` list: `['path/to/solana.csv', 'path/to/aapl.csv', ...]` (25 paths).
  2. Call `load_universal_data(path)` → normalize OHLCV.
  3. `test_on_all_data(strategy_func, data_sources)` → run backtest → extract stats → save CSVs.
  4. Review: `/results` for visuals; aggregate summary for cross-dataset perf.

- **Testing/Validation**:
  - Generate 4–6 strategies.
  - Manual run post-agent build.
  - Filter: High win rates/ROI on ≥ multiple datasets.

- **Configuration**: Data weeks variable; agent auto-handles combos.

## 6. Important Notes & Warnings
- **Risk Considerations**: Backtests ≠ live trading. Multi-dataset success boosts **confidence** but doesn't guarantee (overfitting risk unmentioned).
- **Limitations/Caveats**:
  - Data-specific: Customize paths/headers; not plug-and-play.
  - Agent may need prompt iteration (Claude refines its own system prompt).
  - Compute-intensive for 25+ datasets—use parallelism.
  - No slippage/commissions mentioned—add manually.
- **Edge Cases**:
  - Varying data lengths (250–1000 weeks)—loader handles.
  - Failed loads: Adjust headers.
  - Long runs: Let agent background; monitor via folders/GitHub.