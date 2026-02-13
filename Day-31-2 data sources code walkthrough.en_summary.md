# Day 31 2 data sources code walkthrough.en

*Summary generated from transcript*

---

# Day 31: 2 Data Sources Code Walkthrough Summary

## Overview
This video provides a step-by-step code walkthrough for pulling **unlimited historical crypto OHLCV (Open, High, Low, Close, Volume) data** from two sources: **Coinbase** (longer history, requires API keys) and **Hyperliquid** (no API keys, obscure tokens, shorter ~1-2 year history). The focus is on algorithmic trading backtesting, overcoming API limits (e.g., 200 bars per call on Coinbase, 5000 on Hyperliquid) via **looping fetches**. Code is shared for minute-level (1m, 5m, 15m), hourly (1h, 6h), and daily (1d) data. Emphasizes data as critical for algo trading; includes saving to CSV for reuse.

## Key Concepts & Technical Details
- **Data Fetching Strategy**: Both scripts use a **looping mechanism** to bypass per-call limits:
  - **Coinbase**: 200 bars max per call → Loop `run_times` (calculated as `total_weeks * 52 / (timeframe_seconds * bars_per_week / 200)` or similar math).
  - **Hyperliquid**: 5000 bars max per call → Similar loop with `max_call_limit=5000`.
  - Loops append data to a Pandas DataFrame until `total_limit` (e.g., 1000 weeks) is reached.
- **Timeframe Conversion**:
  - Converts user-input timeframe (e.g., `'1m'`) to seconds: e.g., `granularity = {'1m':60, '5m':300, '15m':900, '1h':3600, '6h':21600, '1d':86400}`.
  - Calculates `run_times = math.ceil(total_weeks * 52 * 86400 / (granularity * 200))` for Coinbase (adjusted for bars).
- **Coinbase-Specific**:
  - Uses **CCXT library** with `coinbase = ccxt.coinbase({'apiKey': API_KEY, 'secret': API_SECRET})`.
  - Fetch: `coinbase.fetch_ohlcv(symbol, timeframe, since=last_timestamp, limit=200)`.
  - Output filename: `{symbol[:3]}_data_{timeframe}_{total_weeks}weeks.csv` (e.g., `BTC_data_1m_1000weeks.csv`).
- **Hyperliquid-Specific**:
  - No auth; direct URL calls: e.g., `requests.get(f"https://api.hyperliquid.xyz/info?type=candles&coin={symbol}&interval={timeframe}&startTime={start_ms}&endTime={end_ms}")`.
  - Response uses `o`/`h`/`l`/`c`/`v` → Renamed to `open`/`high`/`low`/`close`/`volume`.
  - **Bonus Columns Added**: `support` (min low over period?) and `resistance` (max high over period? – exact calc not shown, but "numbers good to have").
- **Resampling Insight**: Fetch **1m data** then resample to any timeframe (e.g., 3m, 7m, 5m) using Pandas (ask ChatGPT for `resample` examples). 1m is slowest to fetch but most flexible.
- **Symbol Validation**: Must be listed on exchange.
  - Coinbase: Check CoinGecko → Exchanges → Coinbase.
  - Hyperliquid: Browse their site for tokens (includes obscure ones like UNI, NEAR not always on Coinbase).
- **No Explicit Strategies/Math**: Pure data pipeline for backtesting; no trading algos, stats, or formulas beyond loop math and timeframe secs.

## Development Tips & Best Practices
- **API Key Handling**:
  - Coinbase: Store in `dont_share.py` (same dir as script):  
    ```
    API_KEY = 'your_coinbase_legacy_api_key'
    API_SECRET = 'your_coinbase_legacy_api_secret'
    ```
    - Use **Legacy API** (avoid Cloud API prompts).
- **Looping Hack**: "Huge breakthrough" – single calls limited; loop `fetch_ohlcv` with `since=last_timestamp` to chain 200-bar chunks indefinitely.
- **File Saving**:
  - Auto-save to CSV after loop: `df.to_csv(filename)`.
  - Check `if os.path.exists(filename):` to avoid overwrites (customizable).
- **Optimization**:
  - Higher timeframes (daily → 6h → 1h → 15m → 5m → 1m) for faster pulls/testing.
  - 1m/1000 weeks = **days** to download; start with 6h/daily for new strategies.
  - Run overnight; keep computer on.
- **Pitfalls Avoided**:
  - Don't share keys; use `dont_share.py`.
  - Validate symbols first (CoinGecko).
  - Handle empty responses in loops (code appends only valid data).
- **Customization**:
  - Modify `symbol`, `timeframe`, `total_weeks` at top.
  - Integrate into systems; resample post-fetch.
  - Use both sources: Coinbase for depth, Hyperliquid for breadth/obscure tokens.

## Tools & Technologies
- **Languages/Libraries**:
  - **Python**: Core.
  - **Pandas**: DataFrames, processing, CSV I/O, resampling.
  - **CCXT**: For Coinbase `fetch_ohlcv`.
  - **Requests** (implied): Hyperliquid URL fetches.
  - **Hyperliquid**: `from hyperliquid import info` or direct API (full imports shown in code).
  - Others: `datetime`, `math` (ceil), `os`.
- **Installs**: `pip install ccxt` (pandas assumed standard).
- **Data Sources/APIs**:
  - **Coinbase Legacy API**: Long history; requires account/keys.
  - **Hyperliquid API**: Public (no keys); `https://api.hyperliquid.xyz/info`.
- **Environments**: Local Python scripts; Discord for code/links (under "crypto data unlimited").
- **Validation**: CoinGecko (exchanges page).

## Actionable Insights
1. **Setup Coinbase**:
   - Create Coinbase account → Legacy API → Get key/secret.
   - Save `dont_share.py`.
   - Run script: Set `symbol='BTC-USD'`, `timeframe='1h'`, `total_weeks=100`.
   - Output: Looped DataFrame → CSV.
2. **Setup Hyperliquid**:
   - No account; pick token from their site.
   - Run script: Similar params; auto-adds support/resistance.
3. **Full Workflow**:
   - Fetch → Save CSV → Load in backtester → Resample if needed → Test strategies.
   - Example Params: `symbol='ETH-USD'`, `timeframe='1m'`, `total_weeks=52*5` (5 years).
4. **Testing**:
   - Print DataFrame shape/last rows for validation.
   - Start small (e.g., 10 weeks, 6h) → Scale up.
5. **Code Structure** (pseudocode for both):
   ```
   # Params
   symbol = 'BTC-USD'
   timeframe = '1h'
   total_weeks = 100

   # Calc granularity_secs, run_times
   df = pd.DataFrame()

   for i in range(run_times):
       data = exchange.fetch_ohlcv(symbol, timeframe, since=last_time, limit=max_per_call)
       df = pd.concat([df, pd.DataFrame(data, columns=['timestamp','open','high','low','close','volume'])])
       last_time = df['timestamp'].max()

   df.to_csv(f"{symbol[:3]}_data_{timeframe}_{total_weeks}weeks.csv")
   ```

## Important Notes & Warnings
- **Performance Risks**: 1m data (e.g., 1000 weeks) takes **multiple days**; use higher TFs first. Computer must stay on.
- **Limitations**:
  - Coinbase: Only listed symbols; older but deeper history.
  - Hyperliquid: Shorter history (~1-2 years); obscure tokens only if listed.
  - No real-time/live trading; backtesting only.
- **Edge Cases**:
  - Invalid symbols → Empty DataFrame (check CoinGecko/Hyperliquid site).
  - Rate limits → Loops may slow; no explicit handling shown (monitor manually).
  - Timezone/timestamp: Uses `datetime`; ensure UTC alignment.
- **Risks**: Data quality assumes exchange accuracy; backtest thoroughly. **No financial advice** – for education only.
- **Access**: Code in Discord ("crypto data unlimited"); screenshot if not member. Use personally; don't redistribute keys.