# Day 9    Coding VWMA indicator [02 T5JWgWQY].en

*Summary generated from transcript*

---

# Day 9: Coding VWMA Indicator Summary

## Overview
This video (part of an algorithmic trading education series) focuses on coding the **Volume Weighted Moving Average (VWMA)** indicator in Python, presented as one of the "industry's best kept secrets" and potentially superior to VWAP for trading strategies. The speaker claims it took them a long time (hundreds of hours) to develop, and shares the code to save viewers time. It builds on prior videos (e.g., VWAP), demonstrates implementation on a pandas DataFrame, includes multiple SMAs and VWMAs, example signals, and emphasizes using these as **building blocks for custom strategies**. Upcoming videos cover trading bots using these indicators. The TA library is highlighted for additional indicators.

## Key Concepts & Technical Details
- **Core Indicator: Volume Weighted Moving Average (VWMA)**:
  - VWMA weights prices by volume, giving more importance to high-volume periods.
  - **Formula** for a given period `p`:
    ```
    VWMA_p = sum(volume * close over last p periods) / sum(volume over last p periods)
    ```
  - Implemented via pandas `.rolling(p).sum()` for efficiency.
  - Computes multiple VWMAs: **20, 41, and 75 periods** using a loop over a list of periods.
  - Speaker prefers VWMA over VWAP and uses it more frequently; "big boys" (institutional traders) reportedly favor VWAP.

- **Supporting Indicators**:
  - **Simple Moving Averages (SMAs)**: Pre-computed for periods **4, 12, 20, 25** using `df['close'].rolling(period).mean()`.
  - SMAs are "pretty easy to make" and serve as baselines for VWMA comparisons.

- **Trading Signals (Examples, Marked Out in Code)**:
  - Basic logic (not for blind use):
    - **Buy** if `VWMA_p > SMA_41` (for relevant `p`).
    - **Buy** if `VWMA_p > SMA_20`.
  - Signals generated via comparisons (e.g., `np.where(VWMA > SMA, 'buy', ...)`), but speaker comments them out to encourage customization.
  - Emphasizes: Take signals "with a grain of salt"; use as starting point.

- **Mathematical/Statistical Concepts**:
  - Rolling window sums for volume (`vol_sum`) and volume*close (`vc_sum`).
  - No advanced stats; pure technical indicator calculation.
  - Compares favorably to SMA (unweighted) by incorporating volume.

- **Code Structure** (Pandas DataFrame Workflow):
  1. Load/pull DataFrame (`df`) with columns: `open`, `high`, `low`, `close`, `volume` (similar to prior VWAP video).
  2. Compute SMAs.
  3. Loop for VWMAs:
     ```python
     periods = [20, 41, 75]  # Example list
     for p in periods:
         vol_sum = df['volume'].rolling(p).sum()
         vc_sum = (df['volume'] * df['close']).rolling(p).sum()
         df[f'vwma_{p}'] = vc_sum / vol_sum  # Core VWMA line
     ```
  4. Optional signals (commented out).
  - Uses **f-strings** (f-literals) for dynamic column names (e.g., `f'vwma_{p}'`), making it "look more complex" but scalable.
  - Full code provided below video for experimentation.

## Development Tips & Best Practices
- **Coding Tricks**:
  - Use a **loop + list** for multiple periods (scalable; change `periods` list instead of hardcoding).
  - F-strings for column names: Efficient for dynamic labeling (e.g., `vwma_20`, `vwma_41`).
  - **Mark out code blocks**: Use editor shortcuts (e.g., select lines with Shift, then `Command + [` / `]` to indent/unindent or comment).
  - Paste multiple lines: Hold Shift while selecting/pasting for block operations.
  - "Backwards bracket button" (`[` or `{`) + Command for quick formatting/indentation.

- **Best Practices**:
  - Build on existing DataFrames (reuse from VWAP/SMA videos).
  - **Learn indicators deeply** before live use (research VWMA behavior/nuances).
  - Treat code as **building blocks**: Customize signals/strategies; don't copy blindly.
  - Combine with other favorites: SMA, RSI, VWAP, plus TA library's "unlimited" indicators.
  - Avoid overcomplicating: Core VWMA is simple (`vc_sum / vol_sum`); loop adds flexibility.

- **Common Pitfalls to Avoid**:
  - Forgetting prerequisite sums (vol_sum and vc_sum must precede division).
  - NaN handling: Rolling sums produce NaNs in early periods (implicit in pandas).
  - Over-reliance on provided signals: "Your brain tells you to use it differently" – innovate to avoid crowded strategies.

- **Optimization Techniques**:
  - Pandas vectorized `.rolling().sum()` is efficient for large DataFrames.
  - Single loop computes all VWMAs without repetition.

## Tools & Technologies
- **Libraries**:
  - **Pandas**: Core for DataFrames, rolling operations (e.g., `df['close'].rolling(p).mean()`).
  - **TA Library** (technical analysis lib, e.g., `ta-lib` or `pandas-ta`): Has "unlimited indicators" beyond custom ones; speaker covered earlier.
  - Implied: NumPy (`np.where` for signals).

- **Development Environment**:
  - Code editor (likely **VS Code**): Shortcuts like Shift-select, Command + bracket for indent/comment.
  - Jupyter/IPython notebook style (pasting code blocks).

- **Data Sources**:
  - OHLCV DataFrame (no specific API mentioned; assume from prior videos, e.g., yfinance or exchange API).

## Actionable Insights
- **Step-by-Step Implementation**:
  1. Load `df` with `close` and `volume`.
  2. Add SMAs: `df['sma_4'] = df['close'].rolling(4).mean()` (repeat for 12,20,25).
  3. Define `periods = [20, 41, 75]`.
  4. Loop to compute VWMAs (as above).
  5. Test signals: e.g., `df['signal'] = np.where(df['vwma_20'] > df['sma_20'], 1, 0)`.
  6. Plot/analyze: Integrate with prior indicators (RSI, VWAP).

- **Configuration Details**:
  - Periods: 20/41/75 for VWMA; 4/12/20/25 for SMA (customizable).
  - No specific params like min_periods; defaults to pandas behavior.

- **Testing/Validation**:
  - Backtest with custom bots (next video).
  - Visualize (implied: plot VWMAs vs. SMAs).
  - Experiment with TA lib alternatives for built-in VWMA.

## Important Notes & Warnings
- **Risk Considerations**: Trading indicators like VWMA don't guarantee profits; "if we all run the same strategy, it's not going to work." Customize to differentiate.
- **Limitations/Caveats**:
  - VWMA lags like any moving average; volume spikes can distort.
  - Early data: NaNs in first `p-1` rows.
  - Speaker uses RSI least; focus on SMA/VWMA/VWAP.
- **Edge Cases**:
  - Zero/near-zero volume: Division by zero risk (handle with `fillna` or filters).
  - Short histories: Insufficient data for long periods (e.g., 75).
- **General Advice**: "Learn more about them before you use them." Code is free to tweak; next video shows bot integration.