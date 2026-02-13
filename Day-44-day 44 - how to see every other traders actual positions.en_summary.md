# Day 44 day 44   how to see every other traders actual positions.en

*Summary generated from transcript*

---

# Video Summary: "Day 44 - How to See Every Other Trader's Actual Positions" (Hyperliquid Focus)

## 1. Overview
This video demonstrates building a custom Python tool to fetch, aggregate, and visualize **real-time positions** (longs/shorts) of top traders ("whales") on **Hyperliquid**, a decentralized perpetual futures DEX on Arbitrum. Unlike centralized exchanges like Binance, Hyperliquid exposes **all positions publicly on-chain** via a no-key-required API, allowing anyone to view others' positions by wallet address. The tool processes ~500 whale addresses from Dune Analytics, generates summaries (e.g., total long/short exposure in ETH/BTC), and saves data to CSVs for analysis. Emphasis is on using this for **market bias signals** (e.g., whale short dominance), but interpretation is left to the viewer—no specific trading strategies prescribed. Code is available in the "trading-bo" GitHub repo (Quant Elite members) or shown on-screen.

**Example Output**: Top longs (180M ETH, 90M BTC); top shorts (255M BTC, 236M ETH)—run periodically for updates.

## 2. Key Concepts & Technical Details
- **Hyperliquid Platform**:
  - Decentralized perpetual DEX with leverage trading.
  - **All positions viewable on-chain** by wallet address (unique feature vs. other markets).
  - Public API endpoint for positions: No authentication needed—fully transparent.

- **Core Algorithm**:
  1. Load list of wallet addresses (e.g., top 500 depositors).
  2. **Fetch positions per address**: API call retrieves all open positions (users may have 5–20+).
  3. **Process & Classify**:
     - Parse JSON response.
     - **Determine side**: Long (positive size?) vs. short (negative size?).
     - Calculate **position value** (e.g., size * price? Transcript implies sizer-based valuation).
  4. **Aggregate**:
     - Total long/short per asset (e.g., sum ETH longs, BTC shorts).
     - Average value per user.
     - Overall market summary (e.g., "255M BTC shorts").
  5. Output: Raw positions + aggregates.

- **No Formulas Shared**: Relies on API's native position data (size, side, coin). Aggregation via Pandas sum/groupby (inferred from code walk-through).

- **Data Flow**:
  ```
  whale_addresses.txt → Loop API fetches → positions.json/CSV → aggregate summary (long/short totals, avg/user)
  ```

## 3. Development Tips & Best Practices
- **Coding Tips**:
  - **One address per line** in `whale_addresses.txt`—simple TXT ingest.
  - Use **Pandas DataFrames** as "mini-database" for flexible querying/testing.
  - **Print summaries** during runs for quick validation (e.g., console output of totals).
  - Aggregate **all user positions** (handle multi-position users) before summing.

- **Best Practices**:
  - Set **configurable data directory** at script top (e.g., `./hyperliquid_data/peoples_positions/`).
  - **Save everything**:
    | File | Purpose |
    |------|---------|
    | `all_positions.csv` | Raw per-position data (user, coin, side, size, value). |
    | `aggregate_view.csv` | Summarized longs/shorts, avg value/user, totals. |
  - **Loop efficiently**: Sequential fetch for 500 addresses (slow, but simple—no parallelism shown).

- **Common Pitfalls**:
  - Long runtime for large lists (500+ addresses)—script "takes a while."
  - Raw TXT input is "ugly"—build a formatter script for cleanliness.
  - Don't assume depositor lists = all whales (see Limitations).

- **Optimization**:
  - No explicit optimizations, but Pandas excels for post-processing.
  - Re-run for fresh data (on-chain updates).

## 4. Tools & Technologies
- **Languages/Libraries**:
  - **Python** (core scripting).
  - **Pandas**: DataFrames for aggregation, CSV handling, summaries (e.g., `pd.read_csv`, groupby, means/sums).
  - Standard libs: `json`, `os` (dirs/files), `requests` (implied for API).

- **APIs/Data Sources**:
  - **Hyperliquid Public API**: `get_positions_for_address(address)`—fetches positions (endpoint not URL-specified, but code demoed).
  - **Dune Analytics** (for input data):
    | Query | Use |
    |-------|-----|
    | Hyperliquid daily USD volume by users | Top volume traders. |
    | Hyperliquid USD deposits | Whales (e.g., $500M+ depositors = influential). |
    - Export/copy addresses manually (video shows grabbing "a bunch").

- **Storage/Dev**:
  - **CSV files** as persistent store.
  - GitHub: "trading-bo" repo (Quant Elite access).
  - No IDE/backtester mentioned—script-focused.

## 5. Actionable Insights
- **Step-by-Step Implementation**:
  1. **Gather Addresses**:
     - Visit Dune: Copy top users/depositors → Paste into `whale_addresses.txt` (1/line).
  2. **Configure Script**:
     ```
     DATA_DIR = './hyperliquid_data/peoples_positions/'  # Create dir if needed
     ```
  3. **Run Main Function**:
     - `load_addresses()` → Ensure dir exists.
     - Loop: `for addr in addresses: positions += get_positions_for_address(addr)`
     - Process: Classify long/short, calc values.
     - Save CSVs + print summary.
  4. **Visualize**: Load CSVs in Pandas/Jupyter for charts (e.g., long/short bars per coin).

- **Parameters**:
  - Address list size: 500 (scalable).
  - Assets: Auto-detected (e.g., ETH, BTC focus in demo).

- **Testing/Validation**:
  - Run on subset (e.g., 10 addresses) for speed.
  - Verify totals match console print.
  - Re-run daily for bias shifts (e.g., short buildup → contrarian long?).

## 6. Important Notes & Warnings
- **Risk Considerations**:
  - **Interpretation subjective**: Video stresses "bring your own ideas"—e.g., whale shorts might signal reversal or continuation. Different quants draw opposite conclusions; both can win/lose.
  - No backtested strategies—pure data tool.

- **Limitations/Caveats**:
  - **Not exhaustive**: Only addresses you provide (e.g., Dune depositors ≠ all whales/traders).
  - Misses non-depositors; scan full Arbitrum blockchain possible but complex.
  - Multi-positions per user inflate raw lists (~1,000 positions for 500 users).
  - On-chain only—closed positions not captured.

- **Edge Cases**:
  - Empty positions (zero-size?).
  - High-leverage/small-size noise.
  - API rate limits? (Not mentioned, but loop is slow anyway).
  - Market-specific: Hyperliquid uniqueness doesn't apply to CEXs.

**Final Takeaway**: Powerful for **whale tracking/market bias**, but refine address sourcing for production. Screenshot code from video/GitHub to replicate.