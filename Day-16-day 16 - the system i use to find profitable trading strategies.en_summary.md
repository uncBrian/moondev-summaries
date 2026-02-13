# Day 16 day 16   the system i use to find profitable trading strategies.en

*Summary generated from transcript*

---

# Summary: "Day 16: The System I Use to Find Profitable Trading Strategies"

## Overview
This video (Day 16 of an algo trading education series) introduces the **RBI system** (**R**esearch, **B**acktest, **I**mplement) as a disciplined process to avoid common pitfalls like rushing into untested bots and losing money. The speaker shares personal failures (e.g., building bots without testing) and emphasizes spending time in **R** and **B** phases to stack "winners" (profitable backtests) before live implementation. A live coding demo builds and runs a **Bollinger Bands + Stochastic RSI** strategy backtest on SOL/USD or ETH/USD 1H data, achieving strong results (e.g., 137% return, -21% max drawdown). Focus is on building an edge through hard research, persistent testing, and small live validation. Targets intermediate quants learning systematic strategy development.

## Key Concepts & Technical Details
- **RBI System**:
  - **R (Research Trading Strategies)**: Continuously source ideas. Avoid crowd-sourced (YouTube/Reddit); prioritize **Google Scholar** for PhD papers (wordy/math-heavy but high-quality "masterpieces"). Use ChatGPT for 10 strategy ideas (e.g., "give me 10 trading ideas: breakout, mean reversion") or simplify papers (e.g., "summarize this paper in simple terms"). Combine nuggets from multiple sources (Scholar + Discord Quant strategies + Twitter). Speaker's team digests papers into Discord "Quant Strategies" section (not plug-and-play, but idea generators).
  - **B (Backtest)**: Simulate strategy on historical data to check past profitability. Core of value creation.
  - **I (Implement)**: Only after 5-10 winning backtests; deploy bots with **small size ($10)** for 30 days to validate vs. backtest (expect close match, not perfect).
- **Demo Strategy: Bollinger Bands + Stochastic RSI (Long-Only)**:
  - **Indicators**:
    - **Bollinger Bands** (`self.bb = self.I(ta.bbands)`): Lower/mid/upper bands for volatility/mean reversion.
    - **Stochastic RSI** (`ta.stochrsi(close, k=3, d=3)`): %K and %D lines for momentum/overbought-oversold.
  - **Entry (Long)**: `close[-1] > lower[-1]` **AND** `crossover(stoch_rsi_k, stoch_rsi_d)`.
  - **Position Sizing**: `self.buy(size=0.05)` (5% of equity).
  - **Risk Management**: SL = `close[-1] * 0.85` (15% stop-loss); TP not explicitly coded but implied in backtest.
  - **Backtest Results** (ETH/USD 1H, ~10 weeks, cash=$123, commission=0.001):
    | Metric          | Value (No Comm) | Value (w/ Comm) | Notes |
    |-----------------|-----------------|-----------------|-------|
    | Total Return   | 137-159%       | ~137%          | Beats Buy & Hold. |
    | Max Drawdown   | -21%           | -21%           | Low risk. |
    | Ann. Return    | 288%           | Similar        | Strong. |
    | Sharpe Ratio   | 1.3            | Similar        | Risk-adjusted good. |
    | Sortino        | 8.5            | Similar        | Downside risk low. |
    | Profit Factor  | 7.28           | Slightly lower | Gross profit/loss ratio >1 = profitable. Formula: Total Positive P&L / Total Negative P&L. |
    | Expectancy     | 16.04% → 15.9% | 15.9%          | Avg profit per trade (% of risk). Formula: (Win% * Avg Win) - (Loss% * Avg Loss). >0 = edge. |
    | Win Rate       | 72%            | Similar        | High. |
  - **Math/Stats**:
    - **Profit Factor**: >1 indicates profitability (higher = better risk/reward).
    - **Expectancy**: Positive expected value per trade.
    - Backtesting simulates bar-by-bar: `__init__()` runs once (setup indicators); `next()` runs per bar (check conditions → trade).
    - **No overfitting warning**: Test/tweak ideas aggressively (fine line); spend 3hrs/day vs. 10min cop-out.

## Development Tips & Best Practices
- **Coding Tips**:
  - Write code manually (no Copilot autocomplete while learning) for retention.
  - Break complex `if` conditions across lines for readability (e.g., `if close[-1] > lower[-1] and crossover(k, d):`).
  - Use AI (ChatGPT) for installs (e.g., "pip install ta"), paper summaries, code explanations ("teach me this concept with 3 examples").
  - Handle warnings: `warnings.filterwarnings('ignore')`.
  - Factor prices `*1000` for precision (e.g., crypto sub-$1).
  - Debug typos/errors live: Normalize case (`df.columns = [col.upper() for col in df.columns]`).
- **Best Practices**:
  - Stack 10+ winners before bots (assume 1/10-1/20 backtests win; persistence beats 95% failure rate).
  - **Always include commissions** (0.001-0.1%; wrecks naive strategies).
  - Tweak/test hypotheses (write thesis per strategy); evolve unique edge by combining sources.
  - Multiple data fetches (Coinbase/Discord CSVs, CCXT APIs) for obscure tokens/exchanges.
  - Validate live: Small size → 30 days → scale if ~matches backtest.
- **Pitfalls to Avoid**:
  - Rushing to bots (speaker lost thousands).
  - Overfitting excuse → laziness (test extensively).
  - No commissions in backtests.
  - Single-line ugly code while learning.
  - Quitting after 2-5 losers (competition does this).
- **Optimization**:
  - Use Discord #quant-code for shared backtests/ideas.
  - Assume worst-case (e.g., need 20 tests for 1 winner).

## Tools & Technologies
- **Libraries**:
  - `pandas as pd`, `backtesting as bt` (core backtester), `ta` or `pandas_ta as ta` (indicators: `ta.bbands`, `ta.stochrsi`).
  - `backtesting.lib.crossover`.
  - `ccxt` (exchange data fetch).
  - `warnings`, `numpy`.
- **Installs**: `pip install ta` (or `pandas_ta`); ChatGPT for exact command.
- **Data Sources**:
  - Discord "crypto data unlimited" (Coinbase OHLCV CSVs: 1D/6H/1H/15m).
  - CCXT API: `exchange.fetch_ohlcv(symbol, timeframe, since, limit)` (e.g., MEXC).
  - Prep: `pd.to_datetime(df['timestamp'], unit='ms')`, `df.set_index('timestamp')`, uppercase columns.
- **Environments**: Jupyter/VS Code (GitHub Copilot optional post-learning); API keys in `dont_share.py` (e.g., `mexc_key = 'yourkey'`).
- **Communities**: Discord (#quant-code, #code-help, Quant Strategies); Twitter/Reddit for ideas.

## Actionable Insights
1. **Research**: Query Google Scholar/ChatGPT → Note 10+ ideas/theses.
2. **Backtest Setup**:
   ```
   import pandas as pd
   import backtesting as bt
   from backtesting.lib import crossover
   import pandas_ta as ta
   from ta.momentum import stochrsi  # Or ta.stochrsi
   warnings.filterwarnings('ignore')

   factor = 1000
   class Strat(bt.Strategy):
       def init(self):
           self.stoch_rsi_k = self.I(stoch_rsi_k, self.data)  # Custom func
           self.stoch_rsi_d = self.I(stoch_rsi_d, self.data)
           self.bb = self.I(ta.bbands, self.data.Close)
           self.lower = self.bb.bollinger_lband()  # Approx; use indices [0,1,2]
       def next(self):
           if (self.data.Close[-1] > self.lower[-1] and
               crossover(self.stoch_rsi_k, self.stoch_rsi_d)):
               self.buy(size=0.05, sl=self.data.Close[-1]*0.85)

   # Data fetch example (CCXT):
   def fetch_data(symbol, timeframe='1h'):
       exchange = ccxt.mexc({'apiKey': mexc_key, 'enableRateLimit': True})
       ohlcv = exchange.fetch_ohlcv(symbol, timeframe, limit=1000)
       df = pd.DataFrame(ohlcv, columns=['timestamp','Open','High','Low','Close','Volume'])
       df['timestamp'] = pd.to_datetime(df['timestamp'], unit='ms')
       df.set_index('timestamp', inplace=True)
       df.columns = [col.upper() for col in df.columns]
       return df * factor

   df = fetch_data('ETH/USDT', '1h')
   bt = bt.Backtest(df, Strat, cash=123, commission=0.001)
   stats = bt.run()
   bt.plot()
   ```
3. **Validate**: 5-10 winners → Small bot → 30 days → Scale.
4. **Params**: Timeframes 1H+; 10+ weeks data; commission realistic.

## Important Notes & Warnings
- **Risks**: Past performance ≠ future (even winners fail live). Start small ($10) to derisk slippage/latency. Trading loses money without edge.
- **Limitations**: Backtests assume perfect fills; live differs (e.g., commissions, liquidity). No free lunch—strategies need morphing. 95% fail; requires 100s of tests.
- **Caveats**: PhD papers intimidating—use AI. Avoid over-reliance on shared strategies (build unique edge). Persistence key; quitters lose to competition.
- **Edge Cases**: Obscure tokens (use CCXT); long data pulls (use `since`); API rate limits. Test across assets/timeframes. Speaker not financial advisor.