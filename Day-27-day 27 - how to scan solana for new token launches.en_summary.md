# Day 27 day 27   how to scan solana for new token launches.en

*Summary generated from transcript*

---

# Day 27: How to Scan Solana for New Token Launches

## Overview
This video provides a step-by-step tutorial on building a **real-time scanner** for new token launches on the Solana blockchain, specifically targeting **Raydium** (where most new tokens launch). The goal is to detect and log new tokens **without relying on expensive services** like Birdeye ($200/month). Instead, it uses a **free Helius RPC WebSocket** to subscribe to Raydium program logs, asynchronously parse new mints, and save them to a **CSV file**. The scanner has been tested for weeks on a server, detecting launches from platforms like Pump.fun. It's positioned as a robust, production-ready tool for snipers or analysts, saving viewers weeks of RPC trial-and-error.

## Key Concepts & Technical Details
- **Core Mechanism**: Monitors the **Raydium program ID** (`675kPX9MHTjS2zt1qfr1NYHuzeLXfQM9H24wFSUt1Mp8` implied from context) via WebSocket subscription to **program logs**. New token launches trigger specific log events/signatures that are parsed to extract the **new token mint address**.
- **Detection Logic**:
  - Subscribes to `logsSubscribe` on Raydium program for real-time updates.
  - Parses incoming WebSocket messages for new token creation signatures.
  - Extracts mint address from log data (e.g., via signature decoding).
  - Checks against existing CSV entries to avoid duplicates.
  - Appends new, unique tokens to CSV (ignores SOL tokens like native Solana).
- **Async Processing**: Uses `asyncio` for non-blocking WebSocket handling, ensuring continuous listening without missing events.
- **No Advanced Math/Stats**: Pure event-driven detection; no formulas, calculations, or quantitative models discussed. Focus is on low-latency log parsing.
- **Output**: CSV with columns including token mint, timestamp, etc. (e.g., "new_sol_tokens.csv"). Example launches detected: Pump.fun tokens and others.

**Code Structure Highlights** (pieced from walkthrough; full code promised in Discord for members):
```python
# Imports
import asyncio
from dont_share_config import HELIUS_WS_API  # WSS endpoint from Helius
from solana.rpc.websocket_api import connect  # Implied Solana WebSocket lib
import csv  # For appending to file

# Constants
RAYDIUM_PROGRAM_ID = "675kPX9MHTjS2zt1qfr1NYHuzeLXfQM9H24wFSUt1Mp8"  # Raydium launcher
CSV_PATH = "new_sol_tokens.csv"

async def run_websocket(ws_api):
    async with connect(ws_api) as websocket:  # Connect to Helius WSS
        await websocket.logs_subscribe(  # Subscribe to program logs
            {"mentions": [RAYDIUM_PROGRAM_ID]},
            commitment="processed"  # Low-latency commitment level
        )
        async for msg in websocket:
            # Parse msg for new token signature/mint
            signature = msg.result.value.signature  # Extract sig
            # Decode logs for mint (custom parsing logic here)
            new_token_mint = extract_mint_from_logs(msg)  # Pseudocode
            if is_new_token(new_token_mint, CSV_PATH) and not is_sol(new_token_mint):
                append_to_csv(new_token_mint, CSV_PATH)

# Main loop with reconnect
async def main():
    while True:
        try:
            await run_websocket(HELIUS_WS_API)
        except Exception:
            print("Reconnecting in 5s...")
            await asyncio.sleep(5)

asyncio.run(main())
```
- **Event Parsing**: Custom function (not fully detailed) checks logs for launch patterns; filters SOL (e.g., by known SOL mint).

## Development Tips & Best Practices
- **Asyncio for Reliability**: Use `asyncio` to handle WebSocket streams without blocking; wrap in `async with connect()` for auto-cleanup.
- **Reconnection Logic**: Implement infinite retry loop with 5-second sleep on disconnects—WebSockets are "finicky" and die frequently.
- **Health Checks**: Print status every **30 seconds** (e.g., "Still listening to websocket") to confirm runtime in terminal.
- **Config Isolation**: Store sensitive endpoints (e.g., `HELIUS_WS_API`) in a **non-committed file** like `dont_share_config.py` to avoid leaks.
- **Duplicate Prevention**: Always **check CSV before appending** to avoid spam.
- **Filtering**: Hardcode ignore for SOL tokens (they trigger occasionally).
- **Pitfalls to Avoid**:
  - Don't use HTTP endpoints—**WSS only** for real-time.
  - Avoid over-reliance on untested RPCs (endpoints die).
  - Test on server for 24/7 uptime; local runs fill CSV slowly.
- **Optimization**: Free Helius tier (500k tokens/month) lasts "a year" for scanning alone; upgrade only for high-volume trading.

## Tools & Technologies
- **RPC Provider**: **Helius** (best after testing QuickNode/Anchor):
  | Provider   | Pros/Cons |
  |------------|-----------|
  | **Helius** | Free 500k tokens/month; robust WSS; used 63/500k in weeks. Sign up → Endpoints → Copy WSS URL (includes API key). |
  | QuickNode  | Endpoints die frequently; needs constant refresh. |
  | Anchor     | Expensive ($250/day testing). |
- **Libraries**:
  - `asyncio` for async WebSocket.
  - Solana Python SDK (e.g., `solana.rpc.websocket_api`, `solana.rpc.api` for types).
  - `csv` module for file I/O.
- **Data Sources**: Birdeye (avoid—$200/mo); Pump.fun (some launches tagged).
- **Environments**: Run on **server** for persistence; local for testing. CSV as lightweight DB.

## Actionable Insights
1. **Helius Setup**:
   - Sign up at helius.xyz (free).
   - Go to "Endpoints" → Copy **WSS endpoint** (e.g., `wss://mainnet.helius-rpc.com/?api-key=yourkey`).
   - Add to `dont_share_config.py`: `HELIUS_WS_API = "wss://..."`
2. **File Prep**: Create empty `new_sol_tokens.csv`.
3. **Code Implementation**:
   - Copy structure above; customize `extract_mint_from_logs()` based on Raydium log format (decode base58 sig/logs).
   - Update `CSV_PATH`.
   - Run: `python scanner.py`—logs new tokens live.
4. **Integration**: Feed CSV into sniper (e.g., ignore SOL via post-filter; pull for backtesting).
5. **Testing**:
   - Run 1 hour locally: Expect 1-3 tokens/hour.
   - Monitor prints; simulate disconnects.
   - Validate: Cross-check CSV vs. Birdeye new launches.

## Important Notes & Warnings
- **Risks**: **High competition**—sniping detected tokens requires ultra-low latency (this scanner is detection-only). No trading guarantees; tokens can rug.
- **Limitations**:
  - Misses non-Raydium launches (focus on Raydium/Pump.fun).
  - SOL false positives: Manual filter post-CSV.
  - Free tier exhausts with heavy trading (scanning alone = fine).
- **Edge Cases**:
  - WebSocket dies randomly—reconnect handles it.
  - High network load: Use "processed" commitment for speed.
  - Rate limits: Helius generous, but monitor usage dashboard.
- **Caveats**: Code shown in screenshares (not verbatim); full version in Discord. Tested weeks on server—**replicate RPC choice** to avoid $250+ waste. Not financial advice; for educational use.