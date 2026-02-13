# Day 13   Backtesting & Sharpe [eq34Pj83dkw].en

*Summary generated from transcript*

---

# Day 13: Backtesting & Sharpe [eq34Pj83dkw].en - Video Summary

## 1. Overview
This video (Day 13 of an algorithmic trading bootcamp) focuses on **backtesting as the most critical step** in strategy development. It explains why backtesting historical data (e.g., past 5 years) increases confidence in future performance, demonstrates a **simple SMA crossover strategy** using **Backtrader** (a Python backtesting library), and showcases results like turning $1M into $38.9M over ~5 years on BTCUSD data. Emphasis is on **Sharpe ratio** for risk-adjusted evaluation, with practical setup, code walkthrough, and motivation to spend **most development time backtesting** rather than just building strategies. The instructor shares personal learnings (saving viewers ~200+ hours) and encourages deep dives into Backtrader docs for custom strategies.

## 2. Key Concepts & Technical Details
- **Backtesting Fundamentals**:
  - Test strategies on **past 5 years of data** (e.g., 2017-01-16 to 2022-04-04 for BTCUSD) to validate performance before live trading.
  - No backtest = **gambling**; high-performing backtests (e.g., 38x return) indicate potential edge, but **not guaranteed future success**.

- **Example Strategy: SMA Crossover**:
  - **Simple Moving Average (SMA)** crossover on BTCUSD daily data.
  - Implementation: Two SMAs (short and long periods, e.g., **period=20** or **30**).
    - Buy signal: **Short SMA crosses above long SMA** (`bt.indicators.CrossOver(sma_short, sma_long)`).
    - Sell signal: **Short SMA crosses below long SMA**.
  - Backtest results (1M starting capital, ~95% position sizing):
    | Config | Final Value | Trades | Sharpe Ratio | Notes |
    |--------|-------------|--------|--------------|-------|
    | SMA=30 | $38.9M → $35M (slight data update) | 111 | **0.929 → 0.9** | 38x return, green/red chart markers for buys/sells. |
    | SMA=20 | $22M | 182 | **0.81** | More trades, denser chart activity. |
    | No commission | +$6M uplift | Varies | Improves | Highlights fee impact. |
  - **Custom Indicators**: Backtrader supports built-ins (SMA) and customs (e.g., VWAP, volume-weighted MA).

- **Sharpe Ratio**:
  - **Risk-adjusted return metric**: `(Portfolio Return - Risk-Free Rate) / Portfolio Std Dev`.
  - Measures deviation from mean (volatility/drawdowns); penalizes downside/upside volatility.
  - Benchmarks:
    | Sharpe | Interpretation |
    |--------|----------------|
    | ~1.0  | **Good** (combine multiple for 1.5-2.0). |
    | 2-3   | **Very high/ambitious** (enables high leverage). |
    | 0.5   | Poor for leverage (e.g., 5x liq risk on 20% move). |
    | >5    | Handles **any leverage**. |
  - Crypto context: BTC HODL Sharpe <0.81; strategies aim higher.
  - **Sortino Ratio** (mentioned alternative): Similar but ignores upside volatility.

- **Other Metrics**:
  - Total trades/transactions (e.g., 111-182).
  - Final portfolio value, drawdowns, ROI positivity for forward testing.

## 3. Development Tips & Best Practices
- **Coding Tips**:
  - Rewrite prior bot strategies as **Backtrader Strategy class** (inherits `bt.Strategy`); can't directly plug in old code.
    - `__init__`: Define indicators (e.g., `self.sma = bt.indicators.SMA(self.data.close, period=20)`).
    - `next()`: Check crossovers (`if crossover: self.buy()` / `self.sell()`).
  - Use **95-97% position sizing** (avoids 100% edge cases like insufficient cash).
  - **Consistent sizing**: Always test with same initial capital (e.g., $1M for fun/visualization).
  - Read **instructor's code notes** for tweaks (provided in folder).

- **Best Practices**:
  - **Parameter sensitivity**: Rerun with changes (e.g., SMA period, commissions) to detect **overfitting**.
  - **Iterate ideas**: Piece together indicators (from prior videos); backtest daily.
  - **Combine strategies**: Sharpe 1.0 strategies → combined 1.5-2.0.
  - **High-frequency preference**: 10k small trades ($1 profit each) > 1 large trade ($10k); **reduces risk**.
  - Avoid content-focused builds; **backtest before any live money**.

- **Common Pitfalls**:
  - Overfitting (e.g., SMA=30 perfect historically but fails forward).
  - Ignoring commissions/fees (6M impact).
  - 100% sizing → errors.
  - Volatile markets (crypto) inflate raw returns but tank Sharpe.

- **Optimization**:
  - Use Backtrader's **built-in functions** (crossover, analyzers) to minimize custom code.
  - Test on updated data (results drift: 38M → 35M).

## 4. Tools & Technologies
- **Core Library**: **Backtrader** (Python backtesting framework).
  - Easiest/most feature-rich; supports indicators (SMA, crossover, VWAP), analyzers (SharpeRatio, TradeAnalyzer), plotting.
  - Alternatives mentioned: Zipline (not recommended; Backtrader easiest).
- **Data Sources**:
  - **Yahoo Finance**: Download CSV (historical data, last 5 years, e.g., BTCUSD).
    - Steps: Historical Data → Apply (5y) → Download → Copy path to code.
  - Local CSV files (preferred over direct API pulls).
- **Development Environment**:
  - Python scripts with **Cerebro engine** (`cerebro = bt.Cerebro()`).
  - Jupyter/IPython for quick runs/plots.
  - YouTube tutorials + official Backtrader docs (read extensively).
- **No Other Libs**: Pure Backtrader; code folder provided with bootcamp examples.

## 5. Actionable Insights
- **Step-by-Step Backtest Setup**:
  1. **Get Data**: Yahoo Finance → Download 5y CSV (e.g., `BTCUSD.csv`) → Place in project folder.
  2. **Define Strategy** (new file, e.g., `SMAStrategy.py`):
     ```python
     import backtrader as bt
     class SMAStrategy(bt.Strategy):
         params = (('pfast', 20), ('pslow', 30))  # Adjustable periods
         def __init__(self):
             self.sma_fast = bt.indicators.SMA(self.data.close, period=self.params.pfast)
             self.sma_slow = bt.indicators.SMA(self.data.close, period=self.params.pslow)
             self.crossover = bt.indicators.CrossOver(self.sma_fast, self.sma_slow)
         def next(self):
             if self.crossover > 0: self.buy()
             elif self.crossover < 0: self.sell()
     ```
  3. **Run Cerebro** (main script):
     ```python
     cerebro = bt.Cerebro()
     data = bt.feeds.YahooFinanceCSVData(dataname='/path/to/BTCUSD.csv', fromdate=..., todate=...)
     cerebro.adddata(data)
     cerebro.addstrategy(SMAStrategy)
     cerebro.broker.setcash(1000000)  # $1M
     cerebro.broker.setcommission(0.001)  # e.g., 0.1%
     cerebro.addsizer(bt.sizers.PercentSizer, percents=95)  # 95%
     cerebro.addanalyzer(bt.analyzers.SharpeRatio, _name='sharpe')
     cerebro.addanalyzer(bt.analyzers.TradeAnalyzer, _name='trades')
     results = cerebro.run()
     strat = results[0]
     print('Sharpe:', strat.analyzers.sharpe.get_analysis())
     print('Trades:', len(strat.analyzers.trades.get_analysis()['total']['total']))
     cerebro.plot()  # Visual buy/sell chart
     ```
  4. **Validate**: Check portfolio value, trades, Sharpe; tweak params/commissions.

- **Workflow**:
  - Build idea → Backtest → Forward test tiny amounts (1-2 months, positive ROI) → Scale gradually.
  - Daily habit: Backtest new ideas (addicted-level efficiency).

## 6. Important Notes & Warnings
- **Risk Considerations**:
  - **Past ≠ Future**: Even 38x backtests can fail (overfit SMA, market regime shifts).
  - **Volatility/Leverage**: Low Sharpe limits leverage (e.g., 5x → 20% liq threshold); high drawdowns kill accounts.
  - **Fees/Size**: Commissions drastically impact (6M loss); large sizes unrealistic without fees.
  - **Crypto Volatility**: Strategies beat BTC HODL but still risky.

- **Limitations/Caveats**:
  - Backtrader **confusing initially** (200+ hours to master); no full tutorial here—use docs/YouTube.
  - Results date-sensitive (reruns vary slightly).
  - Small samples (111 trades) → need more for robustness.

- **Edge Cases**:
  - 100% sizing fails.
  - No data validation (ensure CSV format: OHLCV).
  - Over-optimization: Test param ranges, out-of-sample data.
  - **Always backtest before live/paper/forward testing**; start tiny, prefer micro-trades.