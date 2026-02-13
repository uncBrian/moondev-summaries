# Day 57 Day 57   Tick Data.en

*Summary generated from transcript*

---

# Day 57: Tick Data - Comprehensive Summary

## Overview
This video demonstrates how to collect and process **tick-level data** from Binance using ultra-fast WebSocket streams. Tick data captures **every single order** submitted or executed on the exchange (trades and order book updates), enabling high-fidelity backtesting and resampling to any timeframe (e.g., 10s, 1m, 30s, 1h). The speaker shares two Python scripts: 
- **Ultra Fast Collector** (~400 lines): Streams and saves raw data as JSON.gz files.
- **Process Latest Ultra Fast Data**: Converts raw files to processed CSVs with Pandas for analysis.
The focus is on setup for real-time collection, memory-efficient storage, and processing into usable formats. Collected data shown: ~7 days total, with 113 hours processed into sub-second timestamps (e.g., 183253, 183254). Emphasizes tick data as a "new angle" for backtesting edges, though not "all the alpha."

## Key Concepts & Technical Details
- **Tick Data Definition**: Granular exchange data including:
  - **Trades**: Every executed trade (price, quantity, timestamp).
  - **Order Book (Depth)**: Real-time bids (buy orders) and asks (sell orders) updates.
- **No Specific Trading Strategies**: Video is purely infrastructural. Tick data enables building "new types of edge" via:
  - Order book imbalance, micro-price movements, liquidity analysis.
  - Resampling raw ticks to OHLCV or custom bars (e.g., from ticks → 10s → 1m → 1h).
- **WebSocket Streams** (Binance public endpoints, **no API keys required**):
  - **Depth Stream**: `wss://stream.binance.com:9443/ws/<symbol>@depth` (order book snapshots/updates).
  - **Trade Stream**: `wss://stream.binance.com:9443/ws/<symbol>@trade` (individual trades).
- **Data Processing**:
  - **Order Book Handling**:
    - Process bids: Sort **highest price first** (descending).
    - Process asks: Sort **lowest price first** (ascending).
    - Compute **mid price**: `(best_bid + best_ask) / 2`.
    - Compute **spread**: `best_ask - best_bid`.
  - **Trade Handling**: Log trade price, quantity, timestamp; process real-time updates.
  - **Timestamps**: Sub-second resolution (e.g., 1832.53 → 18:32:53).
- **No Formulas Shared**: Implicit calculations only (mid/spread). Stats include collection duration, messages processed, file sizes.
- **File Structure**:
  - Raw: Folder of timestamped `JSON.gz` files (compressed for efficiency).
  - Processed: Single CSV with columns for trades/depth (price, qty, bid/ask levels, mid, spread, timestamps).

## Development Tips & Best Practices
- **Memory Management**:
  - Periodically **clear old data** after saving to JSON.gz to free RAM.
  - Use **threads**: Separate collector, monitor, and save threads.
- **Logging & Monitoring**:
  - Basic logging setup for progress (e.g., messages/sec, stats every interval).
  - **Periodic stats**: Track current time, total trades/depth updates, uptime.
  - **Graceful Shutdown**: Signal handler (e.g., SIGINT) to save final data.
- **Error Handling**:
  - Exception handlers in message processors.
  - WebSocket close/open handlers (e.g., `on_depth_open`, `on_trade_close`).
- **Collection Loop**:
  - **Save Interval**: ~3 minutes (configurable).
  - Re-save/resume without data loss.
- **Processing Efficiency**:
  - Loop through all JSON.gz files in folder(s).
  - Convert lists/dicts to **Pandas DataFrames** for familiarity.
  - Avoid full loads: Process folder-by-folder.
- **Pitfalls to Avoid**:
  - Don't run without VPN/VPS if in US (Binance restrictions).
  - High volume: Test on low-symbol first; scales to multiple symbols via multi-WebSocket.
  - No Polars/MODIN mentioned, but speaker notes Pandas alternatives (e.g., Polars?) for speed.

## Tools & Technologies
- **Language**: Python.
- **Libraries**:
  - `websocket-client` (for Binance WebSockets).
  - `pandas` (core for DataFrame conversion/processing/export to CSV).
  - `json`, `gzip` (for raw storage).
  - `logging`, `threading`, `signal` (built-ins for robustness).
- **Data Source**: **Binance Public WebSockets**:
  - Depth: Order book.
  - Trades: Aggregated trades.
  - No auth needed; US access via **VPN or VPS**.
- **Storage**:
  - Raw: `JSON.gz` (compressed, appendable).
  - Processed: CSV (via Pandas `to_csv()`).
- **Environment**: Local machine or server; speaker runs locally, suggests server for 24/7.
- **No Backtesting Framework**: Raw data for custom use (e.g., integrate with Backtrader/Zipline).

## Actionable Insights
1. **Setup Collector** (`ultra_fast_collector.py`):
   - Import: `websocket`, `logging`, `threading`, etc.
   - Define class `UltraFastRealTimeBinanceDataCollector`.
   - Key Methods:
     | Method | Purpose |
     |--------|---------|
     | `on_depth_message` | Handle order book updates; calc intervals. |
     | `on_trade_message` | Process trade data (price/qty). |
     | `process_realtime_order_book_updates` | Sort bids/asks, update book. |
     | `save_collected_data` | Dump to JSON.gz; clear memory. |
     | `start_collection` | Launch threads (monitor/save); save every **3min**. |
     | `stop_collection` | Graceful final save. |
   - Run: `if __name__ == "__main__": collector = ...; collector.start_collection()`.
2. **Process Data** (`process_latest_ultra_fast_data.py`):
   - Load: Glob JSON.gz files → `pd.read_json(orient='records')`.
   - Process: `process_binance_order_book` (bids/asks → DataFrame + mid/spread).
   - Save: `df.to_csv('processed_ticks.csv')`; log basic stats.
3. **Run Sequence**:
   - Start collector → Let run (days/weeks).
   - Run processor periodically (handles incremental folders).
4. **Test**:
   - Single symbol (e.g., BTCUSDT).
   - Validate: Check sub-second timestamps, mid/spread accuracy.
   - Resample: Use Pandas `resample()` on processed CSV.
5. **Scale**: Add multi-symbol (multiple WebSockets); configurable save_interval.

## Important Notes & Warnings
- **Access Issues**: **US users need VPN/VPS** for Binance WebSockets (geo-blocked).
- **Data Volume**: Massive (e.g., 113 hours → process time "few days" initially); use compression.
- **Not "All Alpha"**: Speaker debunks hype—tick data is powerful but biased claim; plenty of edge in coarser data.
- **Limitations**:
  - Public streams only (no private orders/user data).
  - No historical tick data; **real-time forward only** (build your own archive).
  - Binance-specific; adapt endpoints for other exchanges.
- **Risks**:
  - **No Trading Risks Discussed**: Pure data collection; backtest carefully (slippage, latency in live).
  - High-frequency: Requires low-latency setup (VPS near exchange).
  - **Edge Cases**: WebSocket reconnects, data gaps (handle in close/open callbacks); sub-second precision may vary.
- **Community**: Code/data shared in "Quant Elite" Discord (quant code section). Screenshots encouraged for non-members.