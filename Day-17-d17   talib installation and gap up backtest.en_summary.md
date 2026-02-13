# Day 17 d17   talib installation and gap up backtest.en

*Summary generated from transcript*

---

# Day 17: TA-Lib Installation and Gap Up Backtest Summary

## 1. Overview
This video demonstrates the **RBI procedure** (Research → Backtest → Implement winners) for algorithmic trading development, emphasizing backtesting before live bots. The focus is installing **TA-Lib** (with troubleshooting), then implementing and backtesting a **"Gap and Go" strategy** adapted from traditional stocks to 24/7 crypto markets. 

- **Strategy Origin**: Inspired by real traders scanning "gappers" daily. In stocks, gaps occur overnight (post-4 PM to pre-9:30 AM ET). For crypto, simulate by filtering data to **market hours only (9:30 AM - 4 PM ET)**, creating artificial "gaps" between "close" and next "open".
- **Goal**: Achieve **Sortino ratio ≥1** and **max drawdown <30%**. Results: Profitable without commissions (116% return, 12% DD), but unprofitable with realistic commissions (e.g., 0.1-0.2%).
- **Key Message**: Avoid rushing to bots; build a "winners pile" via 100+ backtests (expect ~5% winners). Video shows full code, errors, and live debugging for realism.

## 2. Key Concepts & Technical Details
### Trading Strategy: Gap and Go (Long/Short)
- **Gap Definition** (Stock-Like in Crypto):
  - **Gap Up**: Current bar `open` > previous bar `close[-1]`.
  - **Gap Down**: Current bar `open` < previous bar `close[-1]`.
- **Entry Conditions** (No position open):
  | Direction | Gap Condition          | Additional Filters                          | Size   | TP          | SL          |
  |-----------|------------------------|---------------------------------------------|--------|-------------|-------------|
  | **Long** | `data.Open > data.Close[-1]` | - EMA (period=?) crosses above SMA (21).<br>- StochRSI `%K` crosses above `%D` (14). | 0.15  | `price * 1.2` (20%) | `price * 0.93` (7%) |
  | **Short**| `data.Open < data.Close[-1]` | - EMA crosses above SMA (21).<br>- StochRSI `%K` crosses above `%D` (14). | 1.5   | `price * 1.09` (~9%) | `price * 1.08`? (Parsed from code; unclear, but asymmetric) |
- **Exit Conditions**:
  - Long close if `Close[0] < Close[-2]` (momentum reversal).
  - Short close if `Close[0] > Close[-2]`.
- **Indicators** (Computed in `init()` for efficiency):
  - **Bollinger Bands**: `ta.bbands(close, length=20, std=2)` → Unused in signals but plotted.
  - **StochRSI**: `ta1.stochrsi(close, length=14)` → `%K` and `%D` for crossovers.
  - **EMA**: `ta.ema(close, self.ema_period)` (period unspecified in transcript; inferred dynamic).
  - **SMA**: `ta.sma(close, length=21)`.
- **Backtest Results** (on CGAPDA.csv data, ~100 weeks):
  | Metric              | No Commission | 0.1% Commission | 0.2% Commission |
  |---------------------|---------------|-----------------|-----------------|
  | **Total Return**   | **116%**     | 16%            | -32%           |
  | **Max DD**         | **12%**      | 32%            | Higher         |
  | **Trades**         | 719          | 719            | 719            |
  | **Sortino**        | ~4           | Lower          | Negative       |
  | **Sharpe**         | ~1 (near)    | Lower          | Negative       |
  | **Profit Factor**  | 1.0          | <1             | <1             |
  | **Expectancy**     | 0.02         | Negative       | Negative       |
  - Beats buy-and-hold; high trade count sensitive to commissions.
- **Data Simulation for Gaps**: Filter to 9:30 AM - 4 PM ET hours only (not explicitly coded; implied via "chop off non-market hours").
- **No Mathematical Formulas**: Pure price-action + TA crossovers; no stats beyond backtest metrics (Sortino = return/volatility of negative returns).

### Code Structure (backtesting.py Strategy Class)
```python
# Core Imports
import backtesting
import pandas as pd
from backtesting.lib import crossover
import pandas_ta as ta1  # Alias for pandas-ta
import talib as ta       # TA-Lib

FACTOR = 1000  # Scale prices down for small sizes (e.g., 0.1 BTC)

class GapAndGo(backtesting.Strategy):
    # Parameters (inferred)
    bb_length = 20
    bb_std = 2
    stochrsi_length = 14
    ema_period = ?  # Unspecified
    sma_period = 21

    def init(self):
        # Precompute indicators (runs once)
        self.bb = ta1.bbands(self.data.Close, length=self.bb_length, std=self.bb_std)
        self.stochrsi = ta1.stochrsi(self.data.Close, length=self.stochrsi_length)
        self.ema = ta.ema(self.data.Close, self.ema_period)
        self.sma = ta.sma(self.data.Close, self.sma_period)

    def next(self):
        price = self.data.Close[-1]
        if self.position.is_long and price < self.data.Close[-2]:
            self.position.close()
        elif self.position.is_short and price > self.data.Close[-2]:
            self.position.close()
        elif not self.position:
            # Long entry
            if (self.data.Open[-1] > self.data.Close[-1] and
                crossover(self.ema, self.sma) and
                crossover(self.stochrsi.K, self.stochrsi.D)):
                self.buy(size=0.15, tp=price*1.2, sl=price*0.93)
            # Short entry
            elif (self.data.Open[-1] < self.data.Close[-1] and
                  crossover(self.ema, self.sma) and
                  crossover(self.stochrsi.K, self.stochrsi.D)):
                self.sell(size=1.5, tp=price*1.09, sl=price*1.08?)  # TP/SL parsed
```
- **Data Prep**:
  ```python
  data = pd.read_csv('cgapda.csv')
  data.Open /= FACTOR; data.High /= FACTOR; ...  # Scale prices
  data.Volume *= FACTOR  # Inverse scale volume
  data.columns = ['DateTime', 'Open', 'High', 'Low', 'Close', 'Volume']
  data['DateTime'] = pd.to_datetime(data['DateTime'])
  data = data.set_index('DateTime')
  bt = backtesting.Backtest(data, GapAndGo, commission=0.001, exclusive_orders=True)
  stats = bt.run()
  ```

## 3. Development Tips & Best Practices
- **Installation Troubleshooting**:
  - `pip install TA-Lib` fails → Use `conda install -c conda-forge ta-lib`.
  - Check StackOverflow/code help (e.g., Discord) for wheels/TOML errors.
- **Coding Tricks**:
  - Use `init()` for heavy TA calcs (runs once, not per-bar).
  - Scale data with **FACTOR=1000** to test small sizes (e.g., 0.15 BTC) without backtesting.py size errors.
  - AI for debugging: "Break down backtesting.py strategy with 3 analogies/examples."
  - Positive mindset reframing: Flip "I'm not good at coding" → "I'm getting better daily."
- **Optimization**:
  - Test with/without commissions (0.1-0.2%; crypto spreads high).
  - High trade count → Commission-sensitive; filter more.
  - Modular: Mix pieces (e.g., StochRSI crossover) into other strategies.
- **Pitfalls**:
  - Forgetting commissions flips profitable → unprofitable.
  - No position checks prevent over-trading.
  - Run on multiple datasets/symbols.

## 4. Tools & Technologies
- **Libraries**:
  - **backtesting.py**: Core backtester.
  - **pandas_ta (ta1)**: Easy TA (bbands, stochrsi).
  - **TA-Lib (ta)**: EMA/SMA.
  - **pandas (pd)**: Data handling.
- **Data Sources**:
  - Discord "crypto data unlimited" channel (free CSV downloads, e.g., 100 weeks).
  - Any OHLCV CSV (e.g., CGAPDA.csv).
- **Environments**: Jupyter/IPython; new computer resets packages (demo'd).
- **Research**: Google Scholar, YouTube, Twitter/Reddit, AI (ChatGPT/Luxy) for paper breakdowns/strategy ideas.

## 5. Actionable Insights
1. **Install TA-Lib**: `conda install -c conda-forge ta-lib` → `pip install pandas_ta`.
2. **Prep Data**: Scale prices `/=1000`, volume `*=1000`; set datetime index.
3. **Code & Run**: Copy strategy; `bt.run(commission=0.001)`; screenshot stats.
4. **Validate**: Compare to buy-hold; test 100 strategies → Select top 5% (Sortino≥1, DD<30%).
5. **Iterate**: Tweak entries (e.g., add BB); retest on new data/symbols.
6. **Process**: Research (Scholar/AI/YouTube) → Backtest → Winners pile → Small live sizes.

## 6. Important Notes & Warnings
- **Risks**: Backtests not future-proof (95% fail live); high trades amplify commissions/slippages.
- **Limitations**: Strategy unprofitable with commissions (719 trades hurt); crypto 24/7 needs hour-filtering (not coded). Assumes US stock hours—adapt for exchanges.
- **Caveats**: Don't deploy without winners pile; "earn the right" via backtests. Edge cases: Low-liquidity (wide spreads), non-gappy markets, regime changes.
- **Philosophy**: Focus RBI daily → Spot alpha (e.g., airdrops, quirks). Competition quits at 95% failures—persist for 5% winners. Money = "soldiers"; don't send untested.