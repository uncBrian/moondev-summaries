# day 2   project 3   funding rates [IjiysGcNEY4].en

*Summary generated from transcript*

---

# Video Summary: "Day 2 Project 3 Funding Rates [IjiysGcNEY4].en"

## Overview
This video (part of an algorithmic trading bootcamp) builds a **real-time funding rate monitor** for Binance perpetual futures contracts. It fetches live funding rates via WebSockets for selected crypto symbols (e.g., BTCUSDT, ETHUSDT, SOLUSDT, WIFUSDT). The instructor emphasizes **alternative data sources** like funding rates, order flow, and big trades as edges over traditional technical analysis (TA). Goal: Provide quick-win data dashboards for research/backtesting ideas. No strategies or backtesting implemented yet—this is pure data streaming. Video teases liquidations data next (saves $300–$400/month vs. paid APIs).

Funding rates are explained conceptually: A **perpetual futures balancing mechanism**. Exchanges pay one side (longs/shorts) to prevent overcrowding. Binance settles every **8 hours**; rates shown as **yearly annualized** (multiply 8h rate × 3) for comparability (e.g., to APRs/credit cards).

## Key Concepts & Technical Details
### Funding Rate Mechanics
- **Positive high rate** (e.g., >30% yearly, yellow highlight): Longs pay shorts heavily. Signals **overcrowded longs**—exchanges incentivize shorts (everyone longing).
- **Negative low rate** (e.g., <-10% yearly, light green): Shorts pay longs. Signals **overcrowded shorts**—exchanges beg for longs.
- **Interpretation**: Not direct trade signals (e.g., high positive ≠ short immediately). Use for sentiment (bull market: >30–50% common; bear: negative extremes). Exchanges "manipulate" balance like a casino.
- **Formula**:
  - Raw rate: `data['r']` from WebSocket (8-hour rate, e.g., 0.1038 = 10.38%).
  - **Yearly rate**: `float(data['r']) * 3` (annualizes 8h × 3 = 24h equivalent).
- **Data Source**: Binance Futures **mark price stream** (`@markPrice@1s`)—includes `r` (funding rate), `E` (event time).

### Trading Strategies/Algorithms
- **No full strategies**: Pure data feed for **research/backtest pipeline** (research → backtest → iterate).
- **Insights for Ideas**:
  - Combine with order flow/big trades/liquidations.
  - High positive rate + bull market: Potential long exhaustion.
  - Extremes signal reversals (test via backtesting).
- **Philosophy**: Market moved by **orders/funding** (per top traders). Ignore charts; focus alternative data.

### Code Structure (`funding.py`)
```python
import asyncio
import json
from datetime import datetime
from websockets import connect
from termcolor import cprint
import random  # Unused, but imported

symbols = ['BTCUSDT', 'ETHUSDT', 'SOLUSDT', 'WIFUSDT']  # Customizable
shared_counter = Counter(0)  # Thread counter (from collections? Assumed import)
print_lock = asyncio.Lock()  # Global print lock for thread-safety

async def binance_funding_stream(symbol, shared_counter, close, global_print_lock):
    websocket_url = f"wss://fstream.binance.com/ws/{symbol.lower()}@markPrice@1s"
    async with connect(websocket_url) as websocket:
        while True:
            try:
                async with print_lock:
                    message = await websocket.recv()
                    data = json.loads(message)
                    event_time = datetime.fromtimestamp(data['E'] / 1000).strftime('%H:%M:%S')
                    symbol_display = data['s'].replace('USDT', '')
                    funding_rate = data['r']  # Raw 8h rate (str)
                    yearly_funding_rate = float(data['r']) * 3  # Annualized
                    
                    # Color logic
                    text_color = 'black'
                    back_color = 'red'
                    if yearly_funding_rate > 0.30:  # >30%
                        back_color = 'yellow'
                    elif yearly_funding_rate > 0.05:  # >5%
                        back_color = 'cyan'
                    elif yearly_funding_rate < -0.10:  # <-10%
                        back_color = 'lightgreen'
                    
                    cprint(f"{event_time} | {symbol_display} | {funding_rate} | {yearly_funding_rate:.4f}", text_color, back_color)
            except:
                await asyncio.sleep(5)  # Reconnect on error

async def main():
    tasks = [binance_funding_stream(symbol, shared_counter, close, print_lock) for symbol in symbols]
    await asyncio.gather(*tasks)
```
- **WebSocket**: Streams every 1s (`@1s`). Handles JSON parse, timestamp → readable time.
- **Multi-symbol**: `asyncio.gather(*tasks)` runs concurrent streams.
- **Output**: `HH:MM:SS | SYMBOL | RAW_RATE | YEARLY_RATE` (color-coded).

## Development Tips & Best Practices
- **Coding**:
  - **Type manually** if beginner (builds muscle memory).
  - Copy-paste symbols from prior projects (e.g., big trades).
  - Use `print_lock`/`asyncio.Lock()` for **thread-safe concurrent printing**.
  - Error handling: `try/except` + `await asyncio.sleep(5)` for WebSocket reconnects.
  - **Explore termcolor**: `cprint --help` or Google "termcolor colors" (Mac-limited attrs; use `back_color`/`text_color`).
- **Debugging**:
  - Lost path? `↑` in terminal shows last `python` command.
  - VS Code: Cmd+B → copy full path → `python /full/path/to/funding.py`.
- **Learning**:
  - Paste code to **ChatGPT**: "Explain concepts with 3 analogies + 3 examples. I'm learning."
  - Don't memorize—**build first, understand later** (even instructor uses GPT).
- **Optimization**: Run during **high-volume hours** (e.g., stock market open) for real-time relevance. Replace emotional trading with coding.
- **Pitfalls**: Async syntax (`*tasks`, `await gather`) looks "crazy"—ignore for now; simplifies later.

## Tools & Technologies
- **Languages/Libraries**:
  - Python 3 + **asyncio** (concurrency).
  - `websockets` (connect to Binance WS).
  - `termcolor.cprint` (colored terminal output).
  - `json`, `datetime`.
- **Data/API**: **Binance Futures WS** (`wss://fstream.binance.com/ws/<symbol>@markPrice@1s`—free, unlimited).
- **Env**: Conda (`conda activate tflow`), VS Code (sidebar path copy).
- **No paid tools**: All free; contrasts future liquidations (paid API hack saves $300–400/mo).

## Actionable Insights
1. Create `data_streams/funding.py` (reuse prior folder).
2. Customize `symbols` list.
3. Run: `conda activate tflow` → `python /path/to/funding.py` (new terminal tab).
4. **Validate**: Expect color-coded live rates (e.g., SOL 31% → yellow).
5. **Extend**:
   - Add symbols.
   - Log to file/DB for backtesting.
   - Threshold alerts (e.g., >50% → notify).
6. **Test**: Multi-run in separate terminals; check reconnect on disconnect.

## Important Notes & Warnings
- **Risks**: High funding ≠ trade signal (e.g., bull market tolerates >30%; don't auto-short). **Backtest everything**—no live trading here.
- **Limitations**: 1s updates; no historical data (use for live monitoring). Assumes `Counter`/`close` imported (from prior code—add `from collections import Counter; close = None` if needed).
- **Edge Cases**:
  - Network errors: Auto-reconnects every 5s.
  - Bear/bull context: Thresholds relative (e.g., -10% bearish normal).
  - Mac-only colors: Test cross-platform.
- **Caveats**: Beginner-friendly but async-heavy. **No pressure**—trading is forever; code mornings for ROI (quit emotional hand-trading). Liquidations next (favorite data).