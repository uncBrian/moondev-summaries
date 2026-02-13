# Day 63 day 63  2 liquidation strategies.en

*Summary generated from transcript*

---

# Day 63: 2 Liquidation Strategies Summary

## Overview
This video presents **two backtested liquidation-based trading strategies** for crypto (likely BTC/ETH perpetuals on Hyperliquid), using **1.5 years of high-value 5-minute liquidation data** (pre-processed OHLCV with liquidation columns; ~$10k value on CoinGlass, which limits to 12 days). Strategies exploit liquidations without assuming perfect fills at liquidation prices (a common backtest pitfall). 

- **Strategy 1: Revisit Lick** – Waits for price to revisit below a big long liquidation low (192% return).
- **Strategy 2: Inverse Liquidation Spread** – Contrarian reversal after liqs with a spread delay (43,000%+ unoptimized return; highly suspicious).

Code available in GitHub repo: `Mundev trading bots / back test / liquidations` (`revisit_lick.py` and `inverse_liquidation_spread.py`). Backtests use realistic double commissions for slippage. Presenter shares skepticism on over-optimized results and emphasizes baseline testing.

## Key Concepts & Technical Details
### Common Setup
- **Data**: 5min timeframe (better than 1min per tests). Columns mapped: `long_liqs`, `short_liqs`, `net_liqs`, `total_liqs`, `long_lick_count`, `short_lick_count`.
- **Backtesting Framework**: `backtesting.py` with `Backtest` class.
  - Position size: **95%** of equity (avoids 100% math issues in backtrader).
  - Commissions: **0.0045 × 2 = 0.009** (Hyperliquid taker fee; doubled for slippage realism).
- **Key Metrics Emphasized**:
  | Metric          | Target/Interpretation                  | Strategy 1 (Revisit Lick) | Strategy 2 (Inverse Spread) |
  |-----------------|----------------------------------------|---------------------------|-----------------------------|
  | **Return**     | >2× max drawdown                      | 192% (vs 33% B&H)        | 43,000% unopt → 142,000% opt |
  | **Sharpe**     | Higher better (but prefers Sortino)   | 1.43                     | Much higher                |
  | **Sortino**    | Prefers over Sharpe (downside focus)  | 6.4                      | Much higher                |
  | **Expectancy** | >2.0 (profit per trade)               | 2.579                    | 23 (questionable)          |
  | **Max DD**     | Return >2× \|DD\|                     | -36%                     | Low (not specified)        |
  | **Trades**     | Few = illiquid/risky; many = overfit? | Few (~iffy)              | 2,793 (suspicious)         |

### Strategy 1: Revisit Lick (Long-Only, Revisit Low After Big Long Liq)
- **Logic**:
  1. Detect **long liq volume > threshold** (e.g., initial 5M; optimized higher/lower).
  2. Record **low price of that bar** (thesis: overconfident position liquidated at unexpected low → better entry to "take over" position).
  3. Place **limit buy X% below low** (expects revisit; solves imperfect fill issue).
  4. On fill: Apply **TP/SL**.
  5. Reset on entry/expiry.
- **Code Structure** (`revisit_lick.py`):
  ```python
  # Imports: backtesting, pandas, datetime
  data = pd.read_csv(...)  # Load 5min data, map liq cols
  class RevisitLick(Strategy):
      liq_threshold = 5e6  # Opt: [1e6, 20e6]
      entry_pct = 0.5      # Opt: % below low
      tp_pct = 2.0         # Opt
      sl_pct = 1.0         # Opt
      size_pct = 0.95

      def init(self):
          self.rolling_long_liqs = self.I(lambda: pd.Series(0).rolling(1), plot=False)  # Track liqs

      def next(self):
          if self.position:  # Manage existing
              self.position.close() if TP/SL hit
          else:  # New signal
              curr_liqs = self.data.long_liqs[-1]
              if curr_liqs > self.liq_threshold:
                  liq_low = self.data.Low[-1]
                  self.target_entry = liq_low * (1 - self.entry_pct/100)
                  # Place limit order at target_entry
          # Handle pending/expired orders
  bt = Backtest(data, RevisitLick, cash=10_000, commission=0.009)
  stats = bt.run()  # Baseline
  opt_stats = bt.optimize(liq_threshold=range(...), maximize='Expectancy')  # Example ranges shown
  bt.plot()
  ```
- **Thesis**: Exchanges get perfect fills; retail waits for revisit → higher expectancy.

### Strategy 2: Inverse Liquidation Spread (Contrarian Reversal, Long/Short)
- **Logic** (Fades liqs post-cascade/squeeze):
  1. **Long liq > threshold** → Buy **spread% below liq price** (catch bounce).
     - E.g., 100k long liq at 100 → buy at 99.5 (0.5% spread).
  2. **Short liq > threshold** → Sell **spread% above liq price** (catch reversal).
  3. Exits: **TP/SL** or **max_hold_hours** (e.g., 2h; avoids overholding post-bounce).
- **Code Structure** (`inverse_liquidation_spread.py`):
  ```python
  class InverseLiqSpread(Strategy):
      liq_threshold = 1e6   # Opt for long/short
      spread_pct = 0.5      # % from liq price
      tp_pct, sl_pct = 2.0, 1.0
      max_hold_hours = 2    # Time-based exit
      size_pct = 0.95
      long_pending, short_pending = None, None

      def init(self):
          self.long_liq_vol = self.I(lambda: self.data.long_liqs.rolling(1).mean(), name='Long Liq')
          self.short_liq_vol = self.I(lambda: self.data.short_liqs.rolling(1).mean(), name='Short Liq')

      def next(self):
          if self.position:
              # Time-based exit
              if (datetime.now() - entry_time) > timedelta(hours=self.max_hold_hours):
                  self.position.close()
              # Or TP/SL
          else:
              # Check long liq signal
              if self.long_liq_vol[-1] > self.liq_threshold:
                  liq_price = self.data.Close[-1]  # Or Low?
                  self.long_pending = liq_price * (1 - self.spread_pct/100)
                  # Place limit buy
              # Symmetric for short liq → limit sell above
          # Execute pending if price hits
  # Similar bt.run() + optimize() as above
  ```
- **Enhancement Idea**: Exit longs on short liqs (instead of fixed TP/SL).

## Development Tips & Best Practices
- **Coding**:
  - Always **check `if self.position` before new entries** (avoids double-entry bugs).
  - Track **pending orders** explicitly (reset on fill/expiry).
  - Use **rolling liq volumes** for signals (e.g., `rolling(1).mean()` or custom).
  - Print **baseline stats** pre-optimization: `bt.run()` first, then `bt.optimize()`.
- **Optimization**:
  - Avoid over-optimization: "Searching for something good" → test unoptimized first.
  - Ranges: Thresholds `[1e6-20e6]`, percents `[0.1-2.0]`, etc.
  - Maximize **Expectancy** or **Sortino**.
- **Realism**:
  - **95% position size** (backtesting.py edge cases at 100%).
  - **Double commissions** for slippage (don't overhype backtests).
  - **Few trades OK if expectancy high**; many trades → overfit risk.
- **Pitfalls**:
  - Don't assume perfect liq fills (exchanges only).
  - Time-based exits prevent overholding bounces that revisit liqs.
  - Baseline > optimized? → Overfit.

## Tools & Technologies
- **Libraries**: `backtesting.py` (core), `pandas` (data), `datetime`/`timedelta` (time exits).
- **Platforms/Exchanges**: Hyperliquid (min position $10; commissions ~0.0045, lower for limits/high volume).
- **Data Sources**: Custom 18-month liq data (long/short volumes/counts; shared in chat). CoinGlass alternative (expensive/limited).
- **Dev Environment**: Python; GitHub repo for full code/plots.
- **Optimization**: `bt.optimize(param=range(...), maximize='Sortino')`.

## Actionable Insights
1. **Download Data**: Use provided 5min CSV (OHLCV + liq cols).
2. **Run Baseline**:
   ```python
   stats = bt.run()
   print(stats)  # Check Return/DD/Expectancy >2
   bt.plot()
   ```
3. **Optimize**:
   - Revisit: `liq_threshold=Int(1e6,20e6), entry_pct=Tick([0.1,0.5,1.0]), tp_pct=Real(0.5,5,0.1)`
   - Inverse: Add `spread_pct`, `max_hold_hours=Int(1,4)`
4. **Live Deploy**:
   - Start **$10 min on Hyperliquid**.
   - Match/beat backtest (not much better → faulty backtest).
5. **Extend**:
   - Exit on opposite liq (long pos → short liq signal).
   - Test 1min vs 5min (5min superior).
6. **Validate**: Expectancy >2, Return >2×|DD|, baseline solid pre-opt.

## Important Notes & Warnings
- **Risks**:
  - **Overfitting**: Strategy 2's 43k-142k% + 2.7k trades screams suspicion ("too good to be true").
  - Crypto volatility: Even 192% has -36% DD.
  - **Few trades** (Strat 1): Illiquidity risk.
- **Limitations/Caveats**:
  - Backtests assume historical liqs predict future (not guaranteed).
  - No slippage beyond double commish; live fills worse.
  - Data cost/availability: Rare; relies on presenter's collection.
  - **Revisit common**: Post-liq bounces often dip back to liq level (hence spread/time exits).
- **Edge Cases**:
  - **Insufficient data**: Check `if len(data) < min_bars`.
  - Cascades/squeezes without revisit → SL hit.
  - Overholding: Fixed by max_hold_hours.
- **General**: "Backtests > live" common; go live small. Presenter shares "everything I find" for education.