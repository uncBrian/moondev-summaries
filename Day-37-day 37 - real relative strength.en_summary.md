# Day 37 day 37   real relative strength.en

*Summary generated from transcript*

---

# Day 37: Real Relative Strength (RRS) - Algorithmic Trading Video Summary

## 1. Overview
This video introduces **Real Relative Strength (RRS)**, a sophisticated relative strength analysis technique reportedly used by Renaissance Technologies (Jim Simons' firm). It compares multiple assets against a **benchmark asset** (e.g., BTC, ETH, S&P, Coinbase Coin50 index, or Solana) using **log returns**, **volume**, and **volatility** for a more advanced ranking than basic relative strength. The speaker shares complete, modular Python code for two implementations:
- **Birdeye version**: For Solana ecosystem tokens (smaller, riskier assets).
- **Hyperliquid version**: For perpetual futures on Hyperliquid DEX (~30 high-volume symbols benchmarked vs. BTC).

The code fetches OHLCV data, processes metrics, calculates RRS, ranks assets by latest RRS value, and outputs CSVs/summaries across multiple timeframes (e.g., 1min vs. 4h). Emphasis on rapid research: Code built in ~1 day, demoed in ~15-20 minutes. Designed for backtesting/research on crypto assets.

## 2. Key Concepts & Technical Details
- **Core RRS Technique**:
  - Compares asset performance to a benchmark using **log returns** (for compounded growth), **volume metrics**, and **volatility**.
  - RRS = Function of these (exact formula not explicitly coded in transcript; implemented in `rs_calculator.py`).
  - Ranks assets by **latest RRS value** (most recent signal for trading decisions).
  - Benchmark examples: BTC (strongest for Hyperliquid), Solana (for Birdeye/Solana tokens). Suggestions: ETH, S&P, Coin50.
  
- **Data Pipeline**:
  1. Fetch OHLCV (Open, High, Low, Close, Volume).
  2. Compute **log returns**: `log(close / close.shift(1))`.
  3. Compute **volatility** (likely std dev of returns over lookback).
  4. Compute **volume metrics** (e.g., avg volume, relative volume).
  5. Calculate RRS per asset vs. benchmark over **lookback days**.
  6. Rank and output top RRS assets.

- **Strategies/Algorithms**:
  - **Asset Ranking**: Sort symbols by RRS descending for potential longs (strong vs. benchmark).
  - Multi-timeframe analysis: Loop over timeframes (e.g., 1m, 4h) to compare RRS behavior.
  - Outputs: CSVs per timeframe/symbol, summary prints, top-RRS sorted file.

- **Mathematical/Statistical Concepts**:
  - **Log returns**: Handles multiplicative price changes accurately.
  - **Volatility**: Incorporated to normalize strength (strong but volatile = lower RRS? Exact weighting unspecified).
  - **Volume weighting**: Boosts signals for high-activity assets.
  - Lookback period: Configurable days for historical comparison.
  - No explicit formulas shown (e.g., no RRS = α*log_ret + β*vol + γ*vol_adj_volume), but modular calc in `rs_calculator.py`.

- **Code Flow (main.py)**:
  ```python
  # Pseudocode from walkthrough
  from config import symbols, benchmark, timeframes, lookback_days, bird_eye_key
  data = fetch_data(symbols + [benchmark], timeframes, lookback_days)  # data_fetcher.py
  processed = process_data(data)  # data_processor.py: returns, vol, volume_metrics
  rrs = calculate_rrs(processed, benchmark)  # rs_calculator.py
  latest_rrs = rrs.iloc[-1]  # Latest row for ranking
  rankings = rank_symbols(latest_rrs)  # top_rs.py
  save_csvs(rankings)  # Per timeframe/symbol
  print_summary(rankings)
  ```

## 3. Development Tips & Best Practices
- **Modular Structure** (files ~60 lines each, except main):
  | File | Purpose |
  |------|---------|
  | `config.py` | Symbols list, benchmark, timeframes, lookback_days, API keys. |
  | `main.py` | Orchestrates pipeline, debug prints, CSV outputs. |
  | `data_fetcher.py` | OHLCV fetch (Birdeye or Hyperliquid-specific). |
  | `data_processor.py` | Log returns, volatility, volume metrics. |
  | `rs_calculator.py` | Core RRS computation. |
  | `top_rs.py` | Scans output folders/CSVs, sorts top RRS symbols. |

- **Coding Tips/Tricks**:
  - **Obsessive debug prints**: Print every step (e.g., data shapes, metrics) – "very helpful even after 4 years".
  - Import single functions for modularity: `from module import func` vs. `*`.
  - Loop over timeframes/lookbacks for batch analysis.
  - Save intermediates (CSVs) for inspection/top_rs.py scanning.
  - Symbol selection: Volume-biased (>~$1M for Hyperliquid) to reduce bias/noise.

- **Best Practices**:
  - Config-driven: Easy swaps (benchmark, symbols, params).
  - Dual data sources: Birdeye (fast, cheap for small tokens), Hyperliquid (perps, high-volume).
  - Remove debug prints once stable.

- **Common Pitfalls**:
  - Wrong config/data source (speaker accidentally showed Hyperliquid main with Birdeye config).
  - Contract addresses needed for Birdeye symbols.
  - Path updates in `top_rs.py` for output folders.
  - Volume bias in symbol lists.

- **Optimization**:
  - Birdeye faster/cheaper than prior.
  - Batch fetch/process multiple symbols/timeframes.

## 4. Tools & Technologies
- **Languages/Frameworks**: Python (inferred from .py files).
- **Data Sources/APIs**:
  | Source | Details |
  |--------|---------|
  | **Birdeye** | Solana tokens OHLCV. API key in config. Contract addresses for symbols. Recently cheaper. |
  | **Hyperliquid** | Perp DEX symbols (e.g., high-volume like BTC-perp). No key shown (public?). |

- **Development Environment**:
  - Folder structure: Separate for Birdeye/Hyperliquid (config, main, fetcher, etc.).
  - Outputs: CSVs, console prints, summary files.
  - No libs explicitly named (likely pandas for data, numpy for calcs, requests for APIs).

- **Other**: Quant Elite (community for notes/chat), README for file list (screenshot recommended).

## 5. Actionable Insights
- **Setup Steps**:
  1. Create folder with files: `config.py`, `main.py`, `data_fetcher.py`, `data_processor.py`, `rs_calculator.py`, `top_rs.py`.
  2. Edit `config.py`: Add API keys, symbols list (~30), benchmark (e.g., `'BTC'`, `'SOL'`), `timeframes=['1m', '4h']`, `lookback_days=30`.
  3. Run `main.py` → Generates timeframe/symbol CSVs.
  4. Run `top_rs.py` → Aggregates/sorts top RRS (update paths).
  5. Compare timeframes for insights (e.g., 1m noise vs. 4h trends).

- **Configuration Details**:
  - Symbols: Solana (Birdeye), high-volume Hyperliquid perps.
  - Params: `lookback_days` (historical window), multiple timeframes.
  - Benchmark switch: BTC (strong), Solana (ecosystem).

- **Testing/Validation**:
  - Debug prints for pipeline verification.
  - Run on multiple benchmarks/timeframes.
  - Inspect CSVs for RRS values/rankings.
  - Research top RRS assets in members chat.

## 6. Important Notes & Warnings
- **Risk Considerations**: Small Birdeye tokens "super risky". Hyperliquid perps leveraged. Always risk in trading.
- **Limitations/Caveats**:
  - New to speaker: "Research it" – backtest before live.
  - Symbol bias: Volume-selected (lookback/volume bias possible).
  - Data-specific: Birdeye (Solana-focused), Hyperliquid (perps only).
  - No live trading/backtest shown; for research.
- **Edge Cases**:
  - Low-volume assets: Noisy RRS.
  - Benchmark weakness: Use strong one like BTC.
  - API changes: Birdeye keys/contracts.
  - Multi-timeframe: Short frames volatile, long smoother.

**Overall**: Powerful for quant screening; math works on any assets. Share research in community. Built fast – adapt for your symbols!