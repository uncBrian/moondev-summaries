# Day 47 day 47    solana meme dashboard.en

*Summary generated from transcript*

---

# Solana Meme Dashboard (Day 47 Video Summary)

## Overview
This video introduces a **Python-based dashboard** for monitoring Solana meme coins, built as **research tooling** before developing trading bots (e.g., copy bot, sniper bot). The dashboard fetches real-time data via **Birdeye API** to display:
- Top **40 new listings** (launches in last ~20 minutes).
- Top **40 trending tokens**.
- **Possible gems**: Trending tokens under **$1M market cap** (high-upside, but 99% expected to go to zero).
- **Consistently trending tokens**: Tracks appearances on Birdeye's trending list over time (**1 point per hour**), revealing sustained momentum (run 24+ hours for signal).

Goal: Visualize data continuously to generate bot ideas (e.g., allocate position size to multi-appearance tokens). Emphasizes **data-first research** (observe → ideas → backtest → implement). Code is fully shared (post to Discord for Quant Elite members; screenshot-friendly).

## Key Concepts & Technical Details
- **Trading Strategies/Insights**:
  - **Trending under $1M MC**: Filter for exponential gain potential (small caps).
  - **Consistent trending score**: Counts hourly appearances (e.g., via Birdeye API polls). Higher scores indicate sustained hype (alpha over one-off trends).
  - Future bot thesis: Size positions proportional to consistent trend score (e.g., multi-hour appearances).
  - New listings: Monitor fresh launches for early entry (slightly larger gamble than trending).

- **API Endpoints (Birdeye)**:
  - **Trending**: `https://public-api.birdeye.so/defi/trending?chain=solana` (returns `data.token.items` list with `address`, `symbol`, `mc`, `volume`, etc.).
  - **New Listings**: `https://public-api.birdeye.so/defi/new_listing?chain=solana` (recent launches; parse `output`).

- **Data Processing**:
  - **Ignore list**: Filters established tokens (e.g., wrapped BTC, Jupiter, Bonk) to focus on "new things".
  - **Filtering**:
    - Gems: `mc < GEMS_MC_THRESHOLD` ($1M default).
    - Min volume: Configurable threshold to ignore low-activity tokens.
  - **Persistence**: Appends to `trending_history.csv` (pandas DataFrame: columns like `token_address`, `symbol`, `mc`, `appearances`, `last_seen` timestamp).
  - **Scoring Logic**:
    - Check if new hour (via Eastern timezone timestamp).
    - If token exists in CSV: Increment `appearances`.
    - If new: Add row with `appearances=1`.
  - No explicit math/formulas, but implies **position sizing ~ appearances** (e.g., allocate % of portfolio based on score).

- **Display**:
  - Pretty tables via **Rich** library (colored, formatted: rank, symbol, MC, volume, score).
  - Timestamped (Eastern/Atlantic timezone; configurable).

## Development Tips & Best Practices
- **Coding Tips**:
  - Use **Rich** for visually appealing output (e.g., `Table`, `Panel`, `Text` with colors/styles: motivates frequent checks).
  - Config vars at top: `NUM_TRENDING=40`, `NUM_NEW=40`, `GEMS_MC=1_000_000`, `MIN_VOLUME=...` (easy tweaking/backtesting).
  - Directory handling: `os.makedirs(data_dir, exist_ok=True)`.
  - Error handling: Try-catch in main loop.
  - Timezone: `pendulum` or `datetime` with `'US/Eastern'` for consistency.

- **Best Practices**:
  - **Research-first**: Run dashboard 24h–weeks for historical signal (compensates for hard Solana backtesting).
  - Customize: Adjust limits (e.g., 60/100 tokens), MC threshold ($500k–$5M), volume filter.
  - Ignore noise: Hardcode ignore list for non-meme tokens.
  - Poll frequency: ~10s intervals (but score only increments per new hour to avoid inflation).

- **Common Pitfalls**:
  - API rate limits: Birdeye key required (`env: BIRDEYE_KEY` or hardcoded; use `.env`).
  - Over-polling inflates scores: Gate increments by hour change.
  - Timezone mismatches: Use fixed zone (e.g., Eastern).
  - No backtesting: Solana data volatile; rely on live observation.

- **Optimization**:
  - Pandas for CSV ops (load → update → save).
  - Hourly scoring reduces compute.
  - Run indefinitely (`while True: ... time.sleep(10)`).

## Tools & Technologies
- **Language**: Python.
- **Libraries**:
  - `requests`: API calls (headers: `x-chain: solana`, `X-API-KEY`).
  - `pandas`: DataFrames, CSV read/write (`pd.read_csv`, `to_csv(append=True)`).
  - `rich`: Console output (`Table`, `Panel`, colors via `style="bold red"`).
  - `datetime`/`zoneinfo`: Timestamps/hour checks.
  - `os`: Directory creation.
  - Optional fun: Mundub quotes/banner (non-essential).
- **APIs/Data Sources**:
  - **Birdeye** (primary): Trending + new listings (free tier with key).
- **Environment**: Local script (`if __name__ == "__main__": bot()`); Discord for code drops.

## Actionable Insights
1. **Setup**:
   - Get Birdeye API key.
   - Define config: `ignore_list = ['So11111111111112...', ...]`, `data_dir="./data"`.
   - Create `data/trending_history.csv` if missing.

2. **Core Functions** (pseudocode):
   ```python
   def fetch_trending_tokens(chain='solana', limit=40):
       url = f"https://public-api.birdeye.so/defi/trending?chain={chain}"
       resp = requests.get(url, headers={'X-API-KEY': BIRDEYE_KEY}).json()
       return resp['data']['token']['items'][:limit]

   def update_trending_history(tokens, csv_file):
       df = pd.read_csv(csv_file) if exists else pd.DataFrame()
       now = datetime.now(ZoneInfo('US/Eastern')).replace(minute=0, second=0, microsecond=0)
       for token in tokens:
           if token['address'] in df['address'].values and df.loc[df['address']==token['address'], 'hour'].iloc[0] < now:
               df.loc[df['address']==token['address'], 'appearances'] += 1
           else:
               # Append new row
       df.to_csv(csv_file, index=False)

   def display_consistently_trending(csv_file, top=40):
       df = pd.read_csv(csv_file).sort_values('appearances', ascending=False)[:top]
       table = Table()  # Rich table with columns: Rank, Symbol, MC, Appearances, etc.
       # Print styled table
   ```

3. **Run**:
   ```
   python dashboard.py
   ```
   - Loops: Fetch → Filter → Display (trending/new/gems/consistent) → Save → Sleep 10s.

4. **Testing**:
   - Run 24h: Observe score buildup.
   - Tweak params: Test MC=500k, limit=100.
   - Validate: Cross-check Birdeye site manually.

## Important Notes & Warnings
- **Risks**: Meme coins hyper-volatile; **99% go to zero**. Not financial advice; for research only.
- **Limitations**:
  - Birdeye trending **manipulable** (bots/wash trading); consistent scoring mitigates.
  - No historical backtest (Solana data gaps); forward-test via dashboard.
  - New listings: Bigger gambles (less filtered).
- **Edge Cases**:
  - Empty API responses: Handle gracefully.
  - Duplicate tokens: Address-based dedup.
  - DST changes: Fixed timezone avoids issues.
  - High traffic: API key throttling; monitor usage.

This dashboard is a **power position** for bot dev—run it live, iterate ideas. Code is modular; extend to bots easily.