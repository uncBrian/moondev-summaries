# Day 32 day 32    free stock, futures and forex data.en

*Summary generated from transcript*

---

# Day 32: Free Stock, Futures, and Forex Data - Video Summary

## Overview
This video (Day 32 of an algo trading camp series) introduces **free historical data sources** from Yahoo Finance for stocks (e.g., AAPL, GOOG, MSFT, AMZN), Forex (e.g., EURUSD), and some futures symbols. The focus is on Python code to download **daily** and **hourly** data, overcoming Yahoo's common limitations (e.g., ~200-bar cap per request, lack of deep history). Data is saved as concatenated CSVs in a local folder. The speaker emphasizes data's role in algorithmic trading, evolutionary algorithms, machine learning, and cross-market strategies (e.g., using AAPL/GOOG data to predict BTC, or gold/AUD for BTC). Paid alternative (DataBento) is briefly mentioned for minute-level data. Code will be shared in "Quant Elite" community. No trading strategies are detailed—purely data acquisition for backtesting/ML.

## Key Concepts & Technical Details
- **Data Looping to Bypass Limits**: Yahoo Finance (via implied `yfinance` library) restricts single downloads to ~200 bars or recent periods. Solution: **chunked downloading** in a while loop (`while start_date < end_date`):
  - **Daily**: Chunks of `chunk_size=365` days (1 year).
  - **Hourly**: Similar logic, but shorter history (e.g., ~2017/2018 onward; stocks/Forex supported, **futures lack hourly data**).
  - Downloads from `start='2000-01-01'` to `end='yesterday'` (daily) or max available (hourly).
- **Data Processing**:
  - Checks existing files: If `start_date > end_date` (file up-to-date), skips download.
  - **Concatenation (Stage 3)**: Loads all chunk CSVs per symbol, concatenates into single full-history CSV (e.g., 2000–2024 for daily).
  - Handles errors with `max_attempts` (robustness after repeated failures assumes completion).
- **Rate Limiting**: `time.sleep(1)` between requests to avoid bans.
- **Cross-Market Use**: Data enables strategies like grammatical evolution (e.g., AAPL/GOOG → BTC trades; gold/AUD → BTC).
- **No Formulas/Math**: Pure data plumbing; no stats, indicators, or algos shown (focus: "data everything starts with data").
- **File Structure**: One folder per symbol (e.g., `data/AAPL/`), chunk CSVs (e.g., `AAPL_2000-01-01_to_2001-01-01.csv`), final concatenated CSV.

**Code Length**: Daily ~200–300 lines; Hourly shorter (~100–150 lines). Divided into parts (imports → loop → concat).

## Development Tips & Best Practices
- **Robustness**:
  - `max_attempts` for retries (e.g., network failures).
  - Path validation: Errors if save dir missing.
  - Incremental runs: Re-run script grabs only new data (avoids full re-downloads).
- **Chunking Strategy**: Use `period='max'` or date ranges per chunk; avoids limits while minimizing API calls.
- **Directory Management**: Auto-create `data/test_data/` (or custom path via `copy path`); symbol-specific subfolders.
- **Symbols List**: Hardcoded array (e.g., `['AAPL', 'GOOG', 'MSFT', 'AMZN', 'EURUSD=X']`); extensible to any Yahoo symbol.
- **Printing/Logging**: Verbose prints (e.g., "Downloading AAPL on 2024-09-26", chunk progress).
- **Pitfalls Avoided**:
  - Don't download full history in one go (hits limits).
  - Futures hourly: Filter symbols upfront (only stocks/Forex).
  - Concat before analysis (raw chunks unusable).
- **Optimization**: Sleep=1s balances speed/reliability; chunk=365 days efficient for daily (hourly smaller implicit chunks).

## Tools & Technologies
- **Libraries** (implied from code description):
  - `yfinance` (core for Yahoo downloads).
  - `pandas` (DataFrames, concat, CSV I/O).
  - `os`, `datetime`, `time` (paths, dates, sleeps).
  - No other ML/evo libs mentioned here.
- **Data Sources**:
  - **Yahoo Finance**: Free, no API key; daily (2000+), hourly (2017/2018+).
  - **DataBento** (paid alt): Minute data (~$4–5 for small sets, $13+ for ES futures, $100s for broad Futures/Forex). Quirky; needs custom split tools. Podcast with founder (no affiliation/kickbacks).
- **Environments**: Python (Jupyter/IPython implied); code pasted to "Quant Elite" (community/Discord). Local folders for persistence.
- **No Platforms**: Pure script; backtest-ready CSVs.

## Actionable Insights
1. **Setup**:
   - Create `save_dir = 'data/test_data/'` (paste full path).
   - Define `symbols = ['AAPL', 'GOOG', 'MSFT', 'AMZN', 'EURUSD=X', ...]` (add futures like ES? with caution).
2. **Daily Download**:
   ```
   download_and_save_data(symbols, start='2000-01-01', end='2024-09-26', interval='1d', chunk_size=365)
   ```
   - Runs loop: Download chunk → Save CSV → Update `start_date` → Sleep 1s → Repeat.
   - Final: Concat all chunks to `symbol_full.csv`.
3. **Hourly Download** (similar, shorter code):
   ```
   download_and_save_data(symbols_hourly, interval='1h')  # Filter non-hourly symbols
   ```
   - Stocks/Forex only; max history auto-pulled.
4. **Re-Run**: Script detects/updates to yesterday.
5. **Testing**:
   - Run on single symbol first (e.g., AAPL).
   - Verify: Check folder for chunks + final CSV (plot with pandas).
   - AI-Enhance: Feed code to LLM for tweaks (e.g., custom intervals).
6. **Minute Data**: Explore DataBento; build splitters for CSVs.

## Important Notes & Warnings
- **Risks**: Data for **backtesting only**—past performance ≠ future (e.g., "if it makes sense in the past, it might in future").
- **Limitations**:
  - Yahoo: No unlimited/minute data free; futures hourly unavailable; history varies.
  - Chunking slow for 20+ years (day-by-day progress shown).
  - DataBento: Expensive for Futures/ES ($100s); quirky parsing.
- **Edge Cases**:
  - Invalid paths/symbols → Errors (handle gracefully).
  - Rate limits/bans → Increase sleep or max_attempts.
  - Short histories (hourly <2000) → Auto-handled but note in logs.
  - No affiliation with DataBento; speaker shares discoveries openly for community innovation.
- **General**: Markets are "markets"—apply crypto skills to stocks/Forex/Futures. Data acquisition enables evo/ML experiments.