# How to Backtest w⧸ the RBI System [MCIFOhIfzwg].en

*Summary generated from transcript*

---

# How to Backtest with the RBI System

## 1. Overview
This video provides a **step-by-step guide to automating trading in 2024 using the RBI system** (Research, Backtest, Implement). It assumes beginners but targets intermediate quants, emphasizing **backtesting as 80-90% of the effort**. The creator shares personal workflow: research strategies from academic papers/Google Scholar, rigorously backtest for profitability (better than buy-and-hold), then implement in bots with small-size paper trading (e.g., $100 for 30 days) to validate live performance matches backtest. Demonstrates 3 full backtests using `backtesting.py`, stresses repetition ("backtest daily"), AI assistance (ChatGPT/Lexie), and community sharing in Discord's Quant Code section. Goal: Build a diversified portfolio of bots across momentum, mean-reversion, stat-arb to avoid drawdowns.

**Key Theme**: Avoid emotional/gambling trading; use data-driven edge. Backtesting = "dress rehearsal" for bots (analogies: practice exams, video game replays, sports film review).

## 2. Key Concepts & Technical Details
### Trading Strategies & Techniques
- **RBI Workflow**:
  | Step | Description |
  |------|-------------|
  | **R: Research** | Ideas from Google Scholar (e.g., search "mean reversion trading strategy", "breakout trading", "pullback strategy", filter by date/PDFs), YouTube/Reddit, TradingView indicators (e.g., Schaff Trend Cycle, Parabolic SAR – copy Pine Script, convert to Python via ChatGPT). PhD theses = high-quality (6+ months research).
  | **B: Backtest** | Simulate on historical data (e.g., 15-min ETH/SOL/BTC since 2020). Majority of time here.
  | **I: Implement** | Code winning strategies (ROI/drawdown/Sharpe > buy-hold) into bots; paper trade 30 days small ($100); scale if matches backtest.

- **Example Strategies Demonstrated** (All long-only, crypto-focused, 15-min data):
  1. **Volume Spike**:
     - **Entry**: Current volume[-1] > `volume_spike_ratio` (e.g., 2.0 = 200%) × SMA(volume, 20).
     - **Exit**: Fixed TP (e.g., 4%) / SL (3%) from entry.
     - Stats (SOL 4-mo): ROI **558%** (> Buy-Hold 267%), Sharpe 0.57, **Sortino 1000+** (upside vol), Win Rate 85%, Expectancy **136%**, 170 trades, Max DD 26%, Avg DD 2.8%, Profit Factor 2.2, Worst Trade -?%.

  2. **EMA Crossover + Volume/ATR**:
     - **Init**: Compute daily returns, 20-day SMA, normalized volume, EMAs, ATR.
     - **Entry**: EMA crossovers + signals.
     - **Exit**: Indicator-based (no fixed TP/SL).
     - Stats (BTC 2020 15-min): ROI **85%** (< Buy-Hold 212%, but lower DD?), Profit Factor **4.62**, Expectancy **2.2**, Win Rate **88%**.

  3. **RSI + Multi-EMA + MACD**:
     - **Init**: TA-Lib RSI(14), EMA_short(6), EMA_mid(7), EMA_long(70).
     - **Entry**: Close crosses EMA_short/mid + RSI/MACD conditions.
     - **Exit**: Reversal signals (no TP/SL in buy).
     - Stats (unspecified): ROI **108%** (< Buy-Hold 151%), DD 77%, 100% Win Rate in some runs, Worst Trade -4.9%.

- **Mathematical/Statistical Concepts**:
  - **ROI**: Total return % > Buy-Hold benchmark.
  - **Drawdown (DD)**: Max peak-to-trough loss (e.g., 10% DD = $1M → $900K); compare Avg/Max to Buy-Hold.
  - **Sharpe Ratio**: `(Return - Risk-Free Rate) / Std Dev (total vol)`. >1 good; penalizes **upside + downside vol**. Formula: `(Rp - Rf) / σp`.
  - **Sortino Ratio**: Sharpe variant; `(Return - Rf) / Downside Deviation` (only downside vol). Prefers **upside vol** (crypto-friendly).
  - **Expectancy**: `(Win% × Avg Win) - (Loss% × Avg Loss)` per trade (as % of risk). >0 profitable; 136% = exceptional (avg +136% risked amount/trade).
  - **Profit Factor**: Gross Profit / Gross Loss (>1.5-2 good).
  - **Win Rate**, # Trades (high volume good for stats validity), Calmar Ratio (Return / Max DD).
  - **Slippage**: Expected vs. executed price diff (e.g., market order $100 → $101 fill); use 0.2% commission to proxy.

- **Code Approaches** (backtesting.py framework):
  ```python
  # Generic Structure
  from backtesting import Backtest, Strategy
  from backtesting.lib import crossover
  import pandas as pd
  import talib as ta  # or pandas_ta

  class MyStrategy(Strategy):
      volume_spike_ratio = 2.0  # Optimize: range(1, 5, 1)
      tp = 0.04
      sl = 0.03

      def init(self):
          self.avg_vol = self.I(SMA, self.data.Volume, 20)  # Run once

      def next(self):  # Runs per bar
          if self.data.Volume[-1] > self.volume_spike_ratio * self.avg_vol[-1]:
              sl_price = self.data.Close[-1] * (1 - self.sl)
              tp_price = self.data.Close[-1] * (1 + self.tp)
              self.buy(sl=sl_price, tp=tp_price)  # Or self.sell() on reversal

  data = pd.read_csv('data.csv', index_col=0, parse_dates=True)
  data.columns = ['Open', 'High', 'Low', 'Close', 'Volume']  # Uppercase
  bt = Backtest(data, MyStrategy, cash=10000, commission=0.002)
  stats = bt.run()  # Single run
  # Optimize: stats = bt.optimize(volume_spike_ratio=range(1,5,1), tp=range(300,1400,100)/10000, maximize='Equity Final [$]')
  print(stats)  # Outputs all metrics
  bt.plot()
  ```
  - `init()`: Pre-compute indicators (SMA, EMA, RSI=ta.RSI(Close,14), ATR=ta.ATR(...)).
  - `next()`: Check signals per bar (e.g., `crossover(Close, EMA)`); `self.position` for sizing.
  - Data Prep: Drop extra cols (`data.drop(columns=['Unnamed'], inplace=True)`), set datetime index.

## 3. Development Tips & Best Practices
- **Coding Tips**:
  - Use **ChatGPT/Lexie** constantly: "Explain this code like I'm 5", "Convert Pine Script to Python", "Build backtest for [strategy] using backtesting.py".
  - Type code manually (don't copy-paste) for retention.
  - Print statements in `next()` for debugging (e.g., `print(self.data.index[-1], 'Volume Spike!')`).
  - Pine Script from TradingView: Copy brackets `{}` code → ChatGPT → Python.
  - Optimize params: `bt.optimize(param=range(low,high,step), maximize='Return [%]' or 'Equity Final [$]')`; print `optimization_results`.
  - Post-optimize: Hardcode best params (e.g., `volume_spike_ratio=1.0`) for sharing (faster replication).

- **Best Practices**:
  - Test **multiple timeframes** (15-min, 1H), **periods** (1-3+ years), **markets** (bull/bear, news events).
  - High commission (0.1-0.2%) for slippage/fees.
  - Compare **ALL metrics** to Buy-Hold; ignore if Sharpe <1 but Sortino high (upside vol).
  - **Repetition**: Backtest daily; more tests = more winners.
  - Verify with **Backtrader** for cross-check.

- **Pitfalls to Avoid**:
  - Short data → overfitting (e.g., 4-mo SOL pumped).
  - No vol normalization or look-ahead bias.
  - Low #trades (<100 invalid).
  - Cash < asset price (e.g., BTC $42K needs >$42K).
  - TA-Lib install issues: Try Python 3.8-3.9 via Anaconda/ChatGPT.

- **Optimization**: Grid search params; focus Equity Final. Run non-optimized first.

## 4. Tools & Technologies
- **Libraries**: `backtesting.py` (core), `pandas`, `pandas_ta`, `ta-lib` (RSI/EMA/MACD/ATR/Bollinger).
- **Data Sources**: Luxie/Grok prompts ("ETH data since 2020 15-min timeframe"), bootcamp data file, Yahoo Finance (daily only). Save CSV same dir.
- **Dev Tools**: VS Code + GitHub repos, Anaconda (Python envs), Terminal (`pip install backtesting.py pandas_ta ta-lib`).
- **Research**: Google Scholar (PDFs, date filter), TradingView (indicators/Pine), YouTube/Reddit.
- **AI**: ChatGPT/Lexie (explanations, analogies, code gen/conversion).
- **Community**: Discord (Code Help for installs/questions; Quant Code/Elite for sharing: screenshot stats + code + data).

## 5. Actionable Insights
1. **Research**: Google Scholar "high ROI trading strategies" → Read PDFs → Note ideas.
2. **Get Data**: Luxie: "Send [symbol] data since [year] in [timeframe]"; save CSV.
3. **Backtest**:
   - Load/clean data (uppercase cols, datetime index).
   - Define Strategy class (params in class vars).
   - `bt.run()` → Review stats.
   - Optimize → Hardcode winners.
4. **Validate**: >Buy-Hold ROI/DD; test 1-3yr data; paper trade 30d matching backtest.
5. **Share**: Discord post: **Screenshot stats**, description, optimized code, data CSV.
6. **Scale**: Implement in bot if live matches; diversify 10+ strategies.

**Params Examples**: Vol Spike Ratio [1-5], TP/SL [0.03-0.13], EMA periods [6,7,70].

## 6. Important Notes & Warnings
- **Risks**: **Past performance ≠ future** (likely but not guaranteed); bots can blow accounts if unbacktested. Emotional trading = gambling.
- **Limitations**: Short data unreliable; optimization overfits; crypto high vol (Sharpe low, Sortino better). No leverage promo (use worst trade for sizing).
- **Caveats/Edge Cases**: Slippage in fast markets/large orders (use limits); data quirks (extra cols, lowercase); low liquidity; news events. Always test bull/bear. Diversify strategies (momentum + reversion) as they decay. **No get-rich-quick** – lifelong skill-building.