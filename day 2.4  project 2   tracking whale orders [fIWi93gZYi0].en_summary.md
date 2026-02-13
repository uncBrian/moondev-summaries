# day 2  project 2   tracking whale orders [fIWi93gZYi0].en

*Summary generated from transcript*

---

# Day 2 Project 2: Tracking Whale Orders [fIWi93gZYi0].en - Comprehensive Summary

## Overview
This video (Day 2, Project 2 of an algorithmic trading bootcamp) demonstrates building **two real-time Python apps** to monitor **large "whale" trades** on Binance using WebSocket streams. 
- **App 1: `recent_trades.py`** - Streams **all trades >$15k** (or customizable) across selected symbols, with color-coding, size-based stars (*), and CSV logging. Displays live feed like a terminal ticker.
- **App 2: `huge_trades.py`** - **Aggregates trades per UTC second** across symbols; alerts only on **>$500k totals** (single or batched), highlighting massive orders (e.g., $5M sells). Uses a custom class for bucketing.
- Emphasis: **Differentiate from retail traders** by tracking institutional flows instead of charts. Data took instructor 3+ years to source; now free for bootcamp. No strategies prescribed—use for pattern discovery/backtesting. Previews next: free liquidation/funding rate trackers (saves ~$400/mo vs. paid APIs like Coinglass).

**Goal**: Provide "edge" data streams instructor watches all day. Run in VS Code or terminal for split-screen monitoring.

## Key Concepts & Technical Details
- **Data Source**: Binance **aggregate trade WebSocket streams** (`wss://stream.binance.com:9443/ws/<symbol>@aggTrade`). Streams executed trades (not orders).
  - Payload keys: `e` (event_time ms), `a` (agg_trade_id), `p` (price str), `q` (qty str), `T` (trade_time ms), `m` (True if buyer is maker/sell).
- **USD Size Calc**: `usd_size = float(price) * float(quantity)`.
- **Filtering**:
  | App | Threshold | Logic | Visuals |
  |-----|-----------|-------|---------|
  | Recent Trades | >$15k (editable) | All qualifying trades | Green (buy), Red (sell), Blue (huge buy ≥$500k), Magenta (huge sell ≥$500k). Stars: 1* ($50k+), 2** ($100k+), 3*** ($500k+). |
  | Huge Trades | >$500k **per UTC second per (symbol, is_buyer_maker)** | Buckets sum USD; print if exceeded, then clear. Scales label: /1M (e.g., 10.5M → 10.5). | Bold, Blue (buy), Magenta (sell); only huge aggregates. |
- **Time Handling**:
  - `trade_time = int(data['T'])` (ms → seconds: `/1000`).
  - `datetime.fromtimestamp(trade_time / 1000).astimezone(pytz.timezone('US/Eastern')).strftime('%H:%M:%S')`.
  - Huge trades: Buckets by `second = datetime.utcnow().strftime('%H:%M:%S')`; expire if `second < now.second`.
- **CSV Logging** (both apps): `binance_trades.csv` with headers: `event_time,symbol_upper,agg_trade_id,price,quantity,trade_time,is_buyer_maker\n`. Append mode.
- **Aggregation Logic** (Huge Trades `TradeAggregator` class):
  ```python
  self.trade_buckets = {}  # {(symbol, second, is_buyer_maker): usd_size}
  def add_trade(self, symbol, second, usd_size, is_buyer_maker):
      key = (symbol, second, is_buyer_maker)
      self.trade_buckets[key] = self.trade_buckets.get(key, 0) + usd_size
  async def check_and_print_trades(self):
      now_str = datetime.utcnow().strftime('%H:%M:%S')
      deletions = []
      for key, usd_size in self.trade_buckets.items():
          symbol, second, is_buyer_maker = key
          if second < now_str and usd_size > 500000:  # Expire & alert
              # Print formatted (bold, colored, scaled USD)
              deletions.append(key)
      for key in deletions: del self.trade_buckets[key]
  ```
- **Concurrency**: `asyncio.gather()` for multiple symbol streams + periodic `print_trades` task (sleep 1s).

**No math/stats beyond USD calc; focus on real-time parsing/filtering.**

## Development Tips & Best Practices
- **Folder Setup**: `~/Desktop/Dev/data_streams/` (from prior video). New files: `recent_trades.py`, `huge_trades.py`. Create empty `binance_trades.csv`.
- **Imports** (both):
  ```python
  import aiohttp
  import json, os
  from datetime import datetime
  import pytz
  import websockets
  from termcolor import colored
  ```
  - Install: `pip install aiohttp pytz termcolor websockets` (Google exact if underlined).
- **Code Structure** (Recent):
  - If CSV missing: Write headers.
  - `async def trade_stream(uri, symbol, filename):` → `async with websockets.connect(uri) as ws: while True: msg = await ws.recv() → parse → if usd>15k: print_colored() + csv_write()`.
  - `async def main(): tasks = [trade_stream(...) for symbol in symbols]; await asyncio.gather(*tasks)`.
- **Code Structure** (Huge): Reuse recent + `TradeAggregator` class + concurrent `print_task`.
- **Printing**:
  ```python
  stars = ' ' + '*' * count  # Dynamic stars
  output = f"{stars} {trade_type} {display_symbol} {readable_time} ${usd_size:,.0f}"
  print(colored(output, color, attrs=['bold']))
  ```
- **Customization**: Edit `symbols = ['btcusdt', 'ethusdt', 'bnbusdt', 'solusdt', 'dogeusdt']` (volume-based). Thresholds/symbols/timezone.
- **Pitfalls/Avoid**:
  - Typos: `maker` not `make`; `is_buyer_maker`; zeros in 500000/1000000.
  - Async indentation/blocks.
  - Conda not activated → import errors.
  - WebSocket reconnect: `except: await aiohttp.sleep(5)`.
- **Optimization**: Terminal run (cleaner, no VS Code overhead). `Ctrl+C` stop; `↑` rerun.
- **Learning**: Type code manually. Use AI prompt: *"Explain concepts in this code with 3 analogies, 3 coding examples. I'm learning Python."*

## Tools & Technologies
- **IDE**: VS Code (Cmd+B sidebar, copy full path, new terminal).
- **Runtime**: Python 3 + **Conda env** (`conda activate tlow` or your env).
- **Libs**:
  | Lib | Purpose |
  |-----|---------|
  | `aiohttp`, `websockets` | Async WebSocket client.
  | `pytz` | Timezones (e.g., `'US/Eastern'`).
  | `termcolor` | Colored/bold terminal output.
  | `json`, `os`, `datetime` | Stdlib parsing/file/time.
- **Data**: Binance public WS (free, no API key). CSV for backtesting.
- **Run Terminal**: `conda activate <env>; python /full/path/to/file.py`.

## Actionable Insights
1. **Setup**:
   - `mkdir ~/Desktop/Dev/data_streams; cd there`.
   - Copy code below (or type from video).
   - Touch `binance_trades.csv`.
2. **recent_trades.py** (full logic as described; ~100 LOC).
3. **huge_trades.py** (imports recent funcs + class; run `asyncio.run(main())`).
4. **Test/Validate**:
   - VS Code: Run (F5 or `python file.py`).
   - Terminal: Copy full path → new shell → `conda activate <env>` → `python <full_path>`.
   - Verify: Live trades stream; colors/stars; CSV appends; aggregates sum correctly (e.g., $3.92M BTC).
   - Edge: Resize terminal; change threshold=49999; add symbols.
5. **Params**:
   - Thresholds: `15000`, `50000`/ `100000`/ `500000` (stars), `500000` (huge).
   - Display: `symbol.upper().replace('USDT', '')`.
   - Scale: `usd_size / 1_000_000 if >3e6 else /1e6` + 'M'.

## Important Notes & Warnings
- **Risks**: **No trading advice**—data for ideas only (e.g., whale patterns). Backtest before live. Binance dominant but not all volume.
- **Limitations**: 
  - UTC seconds for bucketing (no sub-second). No historical data (live only).
  - High volume: Fast scroll; use huge app for focus.
  - Errors common (typos/debug); post code to "code help section".
- **Edge Cases**:
  - No trades: Empty stream.
  - WS disconnect: Auto-retry (sleep 5s).
  - Timezone mismatch: Customize `pytz.timezone('YOUR_ZONE')`.
  - Huge batches: Sums multiple small trades in 1s → alert.
- **Beginner-Friendly**: "Level 50" async/class code; copy-run first, learn via AI. Commit 100 days for mastery. Next: Free liquidations (market moves on perps/spot).