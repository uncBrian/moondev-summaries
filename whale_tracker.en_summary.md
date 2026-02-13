# whale tracker.en

*Summary generated from transcript*

---

# Whale Tracker.en - Comprehensive Summary

## Overview
This educational video from an algorithmic trading bootcamp demonstrates building two real-time **whale tracking apps** using Python and Binance WebSocket streams. The apps monitor large trades (>$15K) on high-volume symbols like BTCUSDT, ETHUSDT, BNBUSDT, SOLUSDT, DOGEUSDT to spot "big players" (whales). 

- **App 1: `recent_trades.py`** - Streams **all individual trades >$15K** with colors (green=buy, red=sell), stars for size tiers, and CSV logging. Displays price, qty, USD size, time.
- **App 2: `huge_trades.py` (aka `trade_big_tape.py`)** - **Aggregates trades per symbol/second/side**, highlights **clusters/singles >$500K** (e.g., $5M sells). Uses a class to bucket and periodically check/print huge volumes.

**Core Philosophy**: Ditch charts; track unique data like whale orders for edge. Instructor shares tools used daily (took 3+ years to discover). No specific strategies—viewers build their own bots/algos from this free data. Next videos: free liquidation/funding trackers (saves ~$300-400/mo vs. Coinglass API).

## Key Concepts & Technical Details
- **Data Source**: Binance public **aggregate trade WebSocket** (`wss://stream.binance.com:9443/ws/<symbol>@aggTrade`). Streams merged trades (no individual fills).
  - JSON fields:
    | Field | Type | Description |
    |-------|------|-------------|
    | `e` | str | "aggTrade" event |
    | `a` | int | Aggregate trade ID |
    | `p` | str | Price |
    | `q` | str | Quantity |
    | `T` | int | Trade time (ms UTC) |
    | `m` | bool | `true` if buyer is maker (i.e., sell) |
- **Calculations**:
  - **USD_size** = `float(data['p']) * float(data['q'])`
  - **Readable time** = `datetime.fromtimestamp(trade_time / 1000, tz='US/Eastern').strftime('%H:%M:%S')`
  - Filters:
    | Tier | USD Threshold | Visual |
    |------|---------------|--------|
    | Display/Log | >$15K (or $499?) | Print all |
    | ★ | ≥$50K | 1 star |
    | ★★ | ≥$100K | 2 stars |
    | ★★★ | ≥$500K | 3 stars, special color |
    | >$3M | Scale label | "XM" (e.g., 5.2M) |
- **Colors** (termcolor):
  - Green: Buy (<$500K)
  - Red: Sell (<$500K)
  - Blue: Huge buy (≥$500K)
  - Magenta: Huge sell (≥$500K)
- **Aggregation Logic** (App 2):
  - Bucket key: `(symbol.upper(), second_str, is_buyer_maker)` e.g., `('BTCUSDT', '09:32:15', True)`
  - `self.trade_buckets[key] += usd_size`
  - Every ~1s: Check buckets where `second < now` and `sum >= $500K` → print → delete bucket.
- **No math/stats beyond size calc/filtering**; focus on raw real-time flow for pattern spotting (e.g., $3.9M clusters).

## Development Tips & Best Practices
- **Coding**:
  - Type code manually first (even if instructor copies)—builds muscle memory.
  - VS Code: `Cmd+B` open file, `Cmd+Shift+P` > "Open New Window" for folders.
  - Use **AI prompts** for learning:  
    *"Here's my code \[paste\]. Please explain the concepts with **3 analogies** and **3 coding examples**. I'm learning Python."*
  - **Async heavy**: `async def`, `await websocket.recv()`, `asyncio.gather(*tasks)`, `asyncio.sleep(1)`.
  - **Error Handling**: `try/except: await asyncio.sleep(5)` for WS reconnects. Typos common (e.g., `maker` vs `make`, missing zeros like 100k→1M).
- **Pitfalls to Avoid**:
  - Underlines? `pip install <lib>` (Google exact name).
  - Terminal scroll: Run in dedicated shell for clean view.
  - Timezones: Default 'US/Eastern'; change via pytz/Google.
  - Overwhelm: "Level 50" code day 1—get running, learn iteratively.
- **Optimization**:
  - Multi-task: One task/WS per symbol + print task.
  - Log to CSV for backtesting.
  - Run detached terminal for 24/7.

## Tools & Technologies
| Category | Details |
|----------|---------|
| **IDE** | Visual Studio Code (new window on `data_streams` folder) |
| **Env** | Conda (e.g., `conda activate tlow`); base → env switch every terminal |
| **Libs** | `asyncio` (as `ayio`), `websockets` (`connect`), `json`, `os`, `datetime`, `pytz`, `termcolor` (`cprint`) |
| **Data** | Binance WS (free, no API key); CSV: `binance_trades.csv` |
| **Run** | Terminal: `Ctrl+C` stop, ↑ arrow rerun; `python /full/path/to/script.py` |
| **Symbols** | `symbols = ['btcusdt', 'ethusdt', 'bnbusdt', 'solusdt', 'dogeusdt']` (volume-biased) |

## Actionable Insights
1. **Setup**:
   - Folder: `~/Desktop/Dev/data_streams/`
   - Create `binance_trades.csv` (empty or headers).
2. **`recent_trades.py`** (full async WS per symbol):
   ```python
   import asyncio as ayio  # asyncio
   import websockets  # connect
   # ... (imports)
   symbols = ['btcusdt', ...]
   websocket_url_base = 'wss://stream.binance.com:9443/ws/'
   filename = 'binance_trades.csv'
   # Create CSV if not exists: headers = 'aggregateTradeId,price,...\n'
   async def trade_stream(uri, symbol, filename):
       async with websockets.connect(uri) as ws:
           while True:
               try:
                   msg = await ws.recv()
                   data = json.loads(msg)
                   # Parse: price=float(data['P']), qty=float(data['q']), etc.
                   usd_size = price * qty
                   if usd_size > 15000:
                       # Stars, color logic, cprint(f"{stars} {trade_type} {symbol} {time} ${usd_size:,.0f}")
                       # CSV append: f"{event_time},{symbol},{price},{qty},{trade_time},{buyer_maker}\n"
               except: pass
   async def main():
       tasks = [trade_stream(f"{websocket_url_base}{s}@aggTrade", s, filename) for s in symbols]
       await ayio.gather(*tasks)
   ayio.run(main())
   ```
3. **`huge_trades.py`**:
   - **Class** `TradeAggregator`:
     ```python
     def __init__(self): self.trade_buckets = {}
     async def add_trade(self, symbol, second, usd_size, is_buyer_maker):
         key = (symbol, second, is_buyer_maker)
         self.trade_buckets.setdefault(key, 0) += usd_size
     async def check_and_print_trades(self):
         now = datetime.utcnow().strftime('%H:%M:%S')
         deletions = []
         for key, usd_size in self.trade_buckets.items():
             symbol, second, is_bm = key
             if second < now and usd_size >= 500000:
                 # Color/type logic, print f"${usd_size/1e6:.1f}M {trade_type} {symbol}"
                 deletions.append(key)
         for k in deletions: del self.trade_buckets[k]
     ```
   - Streams call `await aggregator.add_trade(...)`
   - `print_task`: `while True: await aggregator.check_and_print_trades(); await ayio.sleep(1)`
   - `main`: `aggregator = TradeAggregator(); gather(stream_tasks + [print_task])`
4. **Test/Run**:
   - VS Code: F5 or terminal.
   - Terminal: Copy full path → `conda activate <env>; python <path>`
   - Customize: Thresholds, symbols, TZ (`pytz.timezone('US/Eastern')`).
5. **Validate**: Scroll for $MM trades; cross-check Binance UI.

## Important Notes & Warnings
- **Risks**: Purely educational—no strategies guaranteed. Trading volatile; whales can manipulate. **Not financial advice**. Use paper trading first.
- **Limitations**:
  - Binance-only (spot aggTrades; biggest exchange but not all).
  - Fast scroll on high vol; aggregation helps.
  - No historical data (real-time only); CSV for short-term backtest.
  - Edge cases: Timezone drift, WS disconnects (handled by sleep), zero typos inflate sizes (e.g., 100k→1M).
- **Caveats**: Advanced async/oop—post code to "code help section" or AI. Instructor emphasizes persistence (100 days). Free alternative to paid APIs (e.g., Coinglass liqs). Build **your edge**—e.g., bots on whale clusters.