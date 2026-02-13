# day 2：   proj 4   liquidation data stream [ngS8TILMF7U].en

*Summary generated from transcript*

---

# Day 2: Proj 4 - Liquidation Data Stream [ngS8TILMF7U].en

## Overview
This video teaches how to build **free real-time liquidation data streams** from Binance Futures using WebSockets, avoiding paid APIs like CoinGlass ($299/month for only 6 days of data). It creates two Python scripts:
- `binance_liqs.py`: Streams **all liquidations > $3,000 USD**, color-codes and prints them in terminal, logs to `binance_liqs.csv`.
- `big_liqs.py`: Streams **big liquidations > $100,000 USD** only, formats USD in millions, logs to `binance_big_liqs.csv`.

**Core Insight**: Liquidations are **alternative data** for trading. Speaker's bias: Spot price moves between liquidation clusters; big liquidations (e.g., >$5M) often precede reversals as market makers/exchanges profit from liqs and push price. **Research required**—not a plug-and-play strategy. Encourages **RBI system**: **R**esearch (watch data + price), **B**acktest ideas, **I**mplement (small size bots). Shifts mindset from TA to unique data edges.

For intermediate quant devs: Live-streams `!forceOrder@arr` (Binance Futures order updates), filters for liquidations (status='X' implied via stream), computes USD size, handles async WS, timezones, coloring.

## Key Concepts & Technical Details
- **Trading Insight/Bias**:
  - Spot market oscillates between long/short liq clusters.
  - Example: $7M long liq → price down → rebounds 4 days (market makers liquidated longs, then reverse).
  - Big liqs (> $5M?) may signal exhaustion/reversal—**backtest this**.
  - Track alongside price/funding rates for edges.

- **Data Source**:
  - Binance Futures WS: `wss://fstream.binance.com/ws/!forceOrder@arr`
  - Streams **aggregate force orders** (liquidations): JSON with keys like `s` (symbol), `S` (side: BUY/SELL), `o` (orderType?), `f` (timeInForce), `q` (qty), `p` (price), `ap` (avgPrice), `X` (status: filled?), `l` (lastFillQty?), `z` (filledQty), `T` (timestamp ms).

- **Liquidation Parsing**:
  - **Symbol**: `order_data['s'].replace('USDT', '')` → e.g., "BTC".
  - **Side**: `order_data['S'].upper()` → 'BUY' or 'SELL'.
    - **Liq Type**: `LONG` if `side == 'SELL'` (long position liquidated via sell), `SHORT` if `side == 'BUY'`.
  - **Price**: `float(order_data['p'])` or avgPrice.
  - **Filled Qty**: `float(order_data['z'])`.
  - **USD Size**: `price * filled_qty`.
  - **Timestamp**: `order_data['T']` (ms) → `datetime.fromtimestamp(T/1000).astimezone(pytz.timezone('US/Eastern')).strftime('%H:%M:%S')` (EST, matches stock market).

- **No Formulas/Stats**: Pure data extraction/filtering. Future RBI: Correlate liq size/location with price reversals.

- **Output Format (CSV)**:
  ```
  symbol,side,avg_price,order_status,status,last_fill_qty,order_fill_accumulated_qty,order_trade_time,USD_size
  ```
  - Appends `msg_values` (str keys: S,s,O,f,q,P,ap,X,l,z,T) + `str(USD_size)` + `\n`.
  - Replaces 'USDT' with ''.

## Development Tips & Best Practices
- **Coding Style**:
  - **Async WS Loop**: `async with connect(URI) as websocket: while True: try: msg = await websocket.recv() ... except Exception as e: pass`.
  - Copy-paste code blocks; practice typing for mastery.
  - Use `f.write(comma.join([...])) + '\n'` for CSV append.
  - **Debug Live**: Print mismatches vs. CoinGlass UI; fix iteratively (e.g., missing `else`, wrong key `'Z'`→`'T'`, `msg_values` indent).
  - **Thresholds Backwards**: Check largest first (`if >250k elif >100k elif >25k`) to avoid overlap.

- **Color/Alert Tiers** (`termcolor.cprint`):
  | USD Size | Color (LONG/SELL) | Attrs | Stars | Prints |
  |----------|-------------------|-------|-------|--------|
  | >250k   | Green            | Bold, Blink | ***  | 4x    |
  | >100k   | White on Green   | Blink | *    | 2x    |
  | >25k    | White on Green   | None  | None | 1x    |
  | >3k     | Green            | Bold  | None | 1x    |
  - SHORT: Red/Magenta equivalents.
  - `attrs = ['bold', 'blink']`; `cprint(output, 'white', 'on_green', attrs=attrs)`.
  - **Pitfall**: Blink only on Mac terminal (not VSCode).

- **Optimization**:
  - Separate files for tiers (all vs. big) → less noise.
  - Big liqs: `/1e6`, `:.2f` for readability (e.g., 0.17M).
  - Run multiple terminals: One per script + price/funding.

- **Common Pitfalls**:
  - Indent errors in `try/except`.
  - Key typos: `'T'` (timestamp), `'z'` (qty), `'p'` (price).
  - No liqs? Wait—stream quiet during low vol.
  - Time mismatch: Use ms `/1000`, EST timezone.
  - File append: `open(filename, 'a') as f`.

## Tools & Technologies
- **Languages/Libs**:
  | Lib          | Purpose                  |
  |--------------|--------------------------|
  | `websockets` | Async WS client (`connect`, `recv`) |
  | `termcolor`  | Colored terminal prints (`cprint`) |
  | `pytz`       | Timezone (`US/Eastern`) |
  | `json`       | Parse WS msgs (`json.loads(msg)`) |
  | `datetime`   | Timestamp conversion    |
  | `os.path`    | Filename handling       |

- **Data/APIs**:
  - **Primary**: Binance Futures WS (`!forceOrder@arr`—free, real-time liqs).
  - Avoid: CoinGlass API (paid, limited history).
  - Cross-check: CoinGlass UI for validation.

- **Environments**:
  - **Conda Env**: `conda activate tlow` (or your env), `python script.py`.
  - **Terminal**: Mac preferred (blink); copy path → new tab.
  - **Editor**: VSCode (but run in system terminal for effects).
  - **Other**: Discord for bootcamp/code help; AI (ChatGPT) for explanations/bugs.

## Actionable Insights
1. **Setup**:
   - Create `binance_liqs.py` (full code below summary).
   - `filename = 'binance_liqs.csv'`.
   - Run: `conda activate your_env && python binance_liqs.py`.

2. **Full Code Skeleton** (`binance_liqs.py`):
   ```python
   import pytz, json
   from websockets import connect
   from termcolor import cprint
   from datetime import datetime

   websocket_url = "wss://fstream.binance.com/ws/!forceOrder@arr"
   filename = "binance_liqs.csv"
   with open(filename, 'w') as f: f.write('symbol,side,avg_price,...USD_size\n')  # Header

   async def binance_liqs(uri, filename):
       async with connect(uri) as websocket:
           while True:
               try:
                   msg = await websocket.recv()
                   order_data = json.loads(msg)
                   symbol = order_data['s'].replace('USDT', '')
                   side = order_data['S'].upper()
                   timestamp = order_data['T']
                   price = float(order_data['p'])
                   filled_qty = float(order_data['z'])
                   usd_size = price * filled_qty
                   est = datetime.fromtimestamp(timestamp/1000, pytz.UTC).astimezone(pytz.timezone('US/Eastern')).strftime('%H:%M:%S')
                   if usd_size > 3000:
                       liq_type = 'LONG' if side == 'SELL' else 'SHORT'  # Fix: SELL=long liq
                       output = f"{liq_type} {symbol} {est} ${usd_size:,.0f}"
                       color = 'green' if side == 'SELL' else 'red'  # LONG=green?
                       attrs = ['bold'] if usd_size > 10000 else []
                       if usd_size > 250000: attrs += ['blink']; stars = '***'
                       # Prints with tiers...
                       msg_values = [str(order_data.get(k, '')) for k in 'S s O f q P ap X l z T'.split()] + [str(usd_size)]
                       trade_info = ','.join(msg_values).replace('USDT','') + '\n'
                       with open(filename, 'a') as f: f.write(trade_info)
               except Exception as e: pass

   import asyncio; asyncio.run(binance_liqs(websocket_url, filename))
   ```
   - Adapt for `big_liqs.py`: Threshold `>100000`, `usd_size /= 1e6; :.2f`, simplify prints/colors (blue/magenta), `filename='binance_big_liqs.csv'`.

3. **Testing**:
   - Run vs. CoinGlass UI—match liqs/symbols/size/time.
   - Wait for liqs (low during calm); kill/restart `Ctrl+C`.
   - Screenshot dashboard (liqs + price + funding + recent trades).

4. **Next**: Watch data → hypothesize (e.g., buy after huge long liq) → backtest.

## Important Notes & Warnings
- **Risks**: **Not a strategy**—speaker's **bias only**. Backtest rigorously (RBI). Past performance ≠ future; markets adversarial (exchanges profit from liqs).
- **Limitations**:
  - WS: Real-time only (no history—use for live/research).
  - Filters: >$3k misses tiny liqs; tune thresholds.
  - Edge Cases: No liqs (quiet market), WS disconnects (handled by `except`), non-USDT pairs (handled), timezone drifts.
  - Platform: Blink/Mac-only; VSCode terminal incompatible.
- **Bugs in Video**: Fixed live—wrong keys (`'Z'`→`'T'`), missing `else`, indent. **Always debug prints**.
- **General**: Build edge via unique data; avoid "magic bot" FOMO. Use small size post-backtest. Quant Elite/Discord for strategies/code. Overdeliver: 15+ days bootcamp.