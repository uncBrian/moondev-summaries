# Day 20 day 20   mean reversion backtest and bot.en

*Summary generated from transcript*

---

# Day 20: Mean Reversion Backtest and Bot Summary

## 1. Overview
This video (Day 20 of a series) details the discovery and implementation of a **simple mean reversion strategy** using a Simple Moving Average (SMA). The creator followed their **RBI process** (Research via papers/Google Scholar, Backtest, Implement/Bot) while experimenting with SMA on crypto tokens like "skure," "whiff," and "popcat." Despite starting as a trend idea, it evolved into mean reversion by trading **away from the SMA** (buy low deviation below, sell high deviation above). Covers full backtest code using `backtesting.py`, optimization via heatmap, and live bot implementation. Tested on limited data (e.g., 44-1722 days), showing strong but non-statistically significant results. Emphasizes sharing "golden nuggets" from daily research without promising profits.

## 2. Key Concepts & Technical Details
### Trading Strategy: SMA Mean Reversion
- **Core Logic**: Price deviates from SMA → bet on reversion.
  - **Buy Signal**: Price ≤ **buy_threshold** % below SMA (e.g., 14-15%).
  - **Sell Signal**: Price ≥ **sell_threshold** % above SMA (e.g., 14-22%).
- **Opposite of Trend/Momentum**: Normally SMA for crossovers (trend), here used for **extreme deviations** to capture reversion.
- **Parameters** (defaults/optimized via heatmap):
  | Parameter     | Description                  | Example Optimized Values |
  |---------------|------------------------------|--------------------------|
  | `sma_period` | SMA window (e.g., default varies per token) | Token-specific |
  | `buy_pct`    | % below SMA to buy          | 14-15%                  |
  | `sell_pct`   | % above SMA to sell         | 14-22%                  |
- **Entry/Exit**:
  - Enter long on buy signal (if not positioned).
  - Uses **take profit (TP)** and **stop loss (SL)** set at entry (via `order_deluxe`).
  - No explicit shorting mentioned; focused on long mean reversion.
- **SMA Calculation**:
  ```python
  def sma_calc(prices, period):
      return pd.Series(prices).rolling(window=period).mean().iloc[-1]
  ```
- **Mean Reversion Check** (bot function):
  ```python
  def mean_reversion_strategy(close_prices, sma_period, buy_pct, sell_pct):
      sma = sma_calc(close_prices, sma_period)
      pct_dev = (close_prices[-1] - sma) / sma * 100
      if pct_dev <= -buy_pct:
          return "buy"
      elif pct_dev >= sell_pct:
          return "sell"
      else:
          return "hold"
  ```
- **Backtest Stats** (examples):
  | Token   | Period (days) | Buy & Hold | Strategy Return | Trades | Notes |
  |---------|---------------|------------|-----------------|--------|-------|
  | Whiff  | 44           | -28%      | +167%          | Low   | Annualized "too good to be true" |
  | Popcat | 1722         | N/A       | +5341% (per $887?) | Low (~887 trades?) | Needs more data for 40-50 trades significance |

### Mathematical/Statistical Concepts
- **Deviation %**: `(current_price - SMA) / SMA * 100`.
- **Heatmap Optimization**: Visual grid of `buy_pct` vs `sell_pct` (yellow = best returns). Avoids overfitting by picking **clusters** (e.g., 14-15% buy, 14-22% sell) not exact peaks.
- **Realism Adjustments**: 2x commission (0.2% vs typical 0.1%) to simulate **slippage** > commissions.

## 3. Development Tips & Best Practices
- **Coding Tips**:
  - Modular functions: `sma_calc`, `mean_reversion_strategy`, reusable utils in `nice_funks.py` (e.g., `adjust_leverage`, `get_position`, `order_deluxe`).
  - Data prep: Capitalize columns (`data.columns = [col.capitalize() for col in data.columns]`).
  - Bot loop: `schedule.every(1).minutes.do(main)` for 1-min checks.
  - Screenshot code during video; full code in "Quant Elite" section.
- **Backtesting**:
  - Use heatmap over raw stats to spot robust parameter regions.
  - Double commission: `Backtest(..., commission=.02)` for slippage realism.
- **Avoid Pitfalls**:
  - **Overfitting**: Heatmap helps; don't cherry-pick exact optima.
  - Short data/low trades: Wait for 40-50 trades/stat significance.
  - No zero-commission backtests: "Infinitely more" slippage in reality.
- **Optimization**:
  - `Backtest.optimize(sma_period=range(5,50), buy_pct=range(1,30), sell_pct=range(1,30), maximize='Return [%]')`.
  - Run on multiple tokens/data sources.

## 4. Tools & Technologies
- **Libraries**:
  | Library          | Purpose |
  |------------------|---------|
  | `numpy` (np)    | Arrays, % calcs |
  | `backtesting.py`| Backtesting framework |
  | `pandas` (implied as "caborn" → typo for pandas?) | Data handling |
  | `matplotlib`    | Heatmaps/plots |
  | `schedule`      | Bot timing |
- **Exchange/API**:
  - Custom wrappers in `nice_funks.py` (e.g., `n_do` for functions like `get_ohlcv`, `process_data_to_df`).
  - Futures trading: Leverage adjustment, positions (long/short), TP/SL.
  - Likely Bybit/KuCoin (crypto perps, tokens like whiff/popcat).
- **Data Sources**:
  - OHLCV pulls: `get_ohlcv(symbol)` → `process_data_to_df`.
  - Limited historical data (e.g., 44 days for whiff).
- **Environment**: Jupyter/IPython; live testing with small cash.

## 5. Actionable Insights
### Backtest Implementation Steps
1. Imports: `numpy, backtesting, pandas, matplotlib.pyplot`.
2. Strategy Class:
   ```python
   class MeanReversion(Strategy):
       sma_period = 20  # Default
       buy_pct = 15
       sell_pct = 20
       def init(self):
           self.sma = self.I(SMA, self.data.Close, self.sma_period)
       def next(self):
           buy_thresh = self.sma * (1 - self.buy_pct / 100)
           sell_thresh = self.sma * (1 + self.sell_pct / 100)
           if self.data.Close < buy_thresh:
               self.buy()
           elif self.data.Close > sell_thresh:
               self.sell()
   ```
3. Run: `bt = Backtest(data, MeanReversion, cash=10000, commission=.02); stats = bt.optimize(...); bt.plot(); heatmap = bt._heatmap.plot()`.
4. Data: Load CSV/OHLCV, capitalize columns.

### Bot Implementation Steps
1. Config: Token-specific dict (e.g., `{'whiff': {'sma_period': 20, 'buy_pct': 15, 'sell_pct': 20}}`).
2. Main Loop:
   - Fetch OHLCV → Compute SMA → `action = mean_reversion_strategy(...)`.
   - If "buy" & no position: `adjust_leverage(symbol, lev=10)` → `order_deluxe(symbol, side='buy', tp_pct=..., sl_pct=...)`.
   - If "sell": Log (TP/SL handles exit).
3. Utils (from `nice_funks`):
   | Function          | Key Actions |
   |-------------------|-------------|
   | `get_position(symbol)` | Returns dict: size, entry_price, pnl_pct, side (long/short), etc. |
   | `order_deluxe(...)` | Limit order + simultaneous TP/SL. |
   | `get_size(symbol, usd_amount)` | Position size calc. |
   | `cancel_orders(symbol)` | Clears open orders. |
4. Run: `while True: schedule.run_pending(); time.sleep(1)`.

## 6. Important Notes & Warnings
- **Risks**: **Not statistically significant** (low trades: <50 needed). Short data periods. Backtest ≠ future performance. Test live with **"very small cash you can lose"**.
- **Limitations/Caveats**:
  - Crypto-specific (volatile tokens like whiff/popcat).
  - Assumes perp futures (leverage, slippage heavy).
  - Heatmap for intuition, not proof.
  - Creator's process: Research → Backtest confidence → **Paper/live test small** → Scale if evolves.
- **Edge Cases**:
  - Insufficient data: Update model over time.
  - Overfit params: Use heatmap clusters.
  - Slippage/commissions: Always simulate high (2%).
- **Liability Disclaimer**: "I don't expect this alone to print money... just a nugget for your systems." Friday streams for Q&A/Inner Circle code drops.