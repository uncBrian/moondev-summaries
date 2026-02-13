# Day 8    Coding VWAP indicator [rlnWmyBCd24].en

*Summary generated from transcript*

---

# Day 8: Coding VWAP Indicator [rlnWmyBCd24].en - Video Summary

## 1. Overview
This video provides a step-by-step guide to coding a **Volume Weighted Average Price (VWAP)** indicator in Python, presented as a "best-kept secret" used by hedge funds and banks for trading decisions. VWAP helps determine the "fair" price based on volume, generating signals like **short if price < VWAP** or **long if price > VWAP**. Tailored for crypto (using last 24 hours of data instead of daily resets for stocks), it emphasizes practical implementation after the creator's personal struggles. Code is promised in video description. Teases next video on Volume Weighted Moving Average (VWMA).

## 2. Key Concepts & Technical Details
- **VWAP Core Concept**: Measures average price weighted by volume, indicating where price "should be." Resets daily for stocks (e.g., from 9:30 AM market open); adapted here for crypto using **last 24 hours** of data.
- **Trading Strategies/Interpretation**:
  - Price above VWAP: **Long signal** (bullish).
  - Price below VWAP: **Short signal** (bearish).
  - Customizable; research further (podcasts recommended for depth).
- **Mathematical Formula**:
  ```
  Typical Price = (High + Low + Close) / 3
  Volume × Typical Price (cumulative sum) / Volume (cumulative sum)
  ```
  - Initial mention: `volume × close / sum(volume)` (simplified).
  - Refined: Uses **typical price** `(H + L + C)/3` for accuracy.
  - Cumulative sums ensure running total from session start (24h for crypto).
- **Algorithmic Implementation**:
  - Fetches OHLCV data into Pandas DataFrame.
  - Adds intermediate columns:
    - `vol_times_typical` = `volume * ((high + low + close) / 3)`
    - `cum_vol_times_typ` = `cumsum(vol_times_typical)`
    - `cum_vol` = `cumsum(volume)`
  - VWAP column: `cum_vol_times_typ / cum_vol`.
  - Fill `NaN` values with `0`.
  - Outputs DataFrame with new columns + final **VWAP** column for plotting/signals.
- **Statistical Notes**: VWAP as volume-weighted benchmark; differs from simple moving averages by incorporating trade volume.

## 3. Development Tips & Best Practices
- **Coding Tips/Tricks**:
  - Use Pandas `cumsum()` for efficient cumulative calculations on large datasets.
  - Modularize: Create `get_vwap_df(df)` function taking pre-fetched DataFrame.
  - Inspect data with built-in functions like `high`, `low` (Pandas selectors?).
  - Delete unnecessary notes/comments for clean code.
  - Configurable params: `number of bars` (e.g., limit), `timeframe`.
- **Best Practices**:
  - Reference standard VWAP math formula for validation.
  - Print DataFrame post-computation to verify columns (e.g., zoom for full view).
  - Reuse data-fetching setup from prior videos.
- **Common Pitfalls to Avoid**:
  - Hardcoding session reset (stocks: daily; crypto: 24h)—adapt based on asset.
  - NaN handling: Explicitly `fillna(0)` to prevent propagation.
  - Over-reliance on `close` only—use typical price for robustness.
- **Optimization**: Cumulative ops are vectorized in Pandas (O(1) per row effectively); suitable for real-time updates.

## 4. Tools & Technologies
- **Languages/Libraries**:
  - **Python** with **Pandas** (DataFrames, `cumsum()`, `fillna()`).
- **Data Sources/APIs**:
  - **FX** (e.g., OANDA or forex pair; switch from Coinbase for demo).
  - Crypto-focused: Last 24h candles (OHLCV).
- **Development Environment**:
  - Jupyter notebook/script (run cells iteratively, print outputs).
  - Assumes prior setup (timestamp handling, data fetch like previous videos).
- **Platforms**:
  - TradingView implied for visualization? (not explicit).
  - Code posted in video description for copy-paste.

## 5. Actionable Insights
- **Specific Implementation Steps**:
  1. Fetch data: Set symbol (e.g., FX pair), `limit` (bars), timeframe.
  2. Create DataFrame: Extract `high`, `low`, `close`, `volume`.
  3. Define `get_vwap_df(df)`:
     ```
     df['vol_times_typical'] = df['volume'] * ((df['high'] + df['low'] + df['close']) / 3)
     df['cum_vol_times_typ'] = df['vol_times_typical'].cumsum()
     df['cum_vol'] = df['volume'].cumsum()
     df['vwap'] = df['cum_vol_times_typ'] / df['cum_vol']
     df['vwap'] = df['vwap'].fillna(0)
     ```
  4. Call function on data, print/plot `df['vwap']`.
  5. Integrate into strategies (e.g., compare `close` vs. VWAP).
- **Configuration/Parameters**:
  - `limit`: Number of bars (flexible).
  - Timeframe: Matches data fetch.
  - Session: Hardcode 24h for crypto; modify for stocks (filter by date).
- **Testing/Validation**:
  - Run and inspect printed DataFrame (verify columns, no NaNs).
  - Rerun full screen to check output.
  - Backtest signals: Long/short crossovers.
  - Compare to standard VWAP charts.

## 6. Important Notes & Warnings
- **Risk Considerations**: **Use at your own risk**—not financial advice. Creator's version worked well personally but unverified for live trading.
- **Limitations/Caveats**:
  - Crypto adaptation (24h) differs from stock daily reset—may skew in low-volume periods.
  - Not "exact" hedge fund version (theirs session-based).
  - Relies on accurate volume data; crypto exchanges vary.
- **Edge Cases**:
  - Zero/near-zero volume: Cumulative denom → issues (fillna helps but watch).
  - First bars: NaNs common (handled).
  - 24/7 markets: Define "session" explicitly.
- **General Advice**: Research deeply (Google, podcasts); people "light up" discussing it. Pair with VWMA (next video) for enhanced strategies. Creator took "years" to discover/code—accelerates viewer progress.