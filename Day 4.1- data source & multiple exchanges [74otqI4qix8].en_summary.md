# d4  data source & multiple exchanges [74otqI4qix8].en

*Summary generated from transcript*

---

# Summary: "d4 data source & multiple exchanges [74otqI4qix8].en"

## Overview
This video reinforces the **RBI process** (Research, Backtest, Implement) as the core of algorithmic trading success, emphasizing persistence in testing many ideas (aim for **5 winners out of 100 tests** since ~95% fail). It highlights free **unlimited historical crypto data** access via Discord for boot camp members, demonstrates data requests, and discusses **multiple exchanges** for flexibility. The speaker shares personal experiences (e.g., sniper bot for Solana launches), warns against rushing to bots without validation, and promotes **CCXT library** for exchange-agnostic coding. Boot camp updates include Hyperliquid integration. Focus: Prioritize R&B over implementation; exchanges are secondary but learn versatility to avoid risks like FTX collapse.

## Key Concepts & Technical Details
- **RBI Process**:
  - **Research**: Generate ideas via Google Scholar, YouTube, Twitter, Discord quants. Discover non-backtestable edges (e.g., **sniper bot** for new Solana launches—scans launches programmatically to buy before manual traders).
  - **Backtest**: Test ideas on historical data; expect only **5% success rate**. Reuse winning mechanics (e.g., **VWAP** indicator across bots). Compound knowledge: Profitable elements from losers inform future tests.
  - **Implement**: Only after 5+ winners; start **small size**, scale if live matches backtest.
- **Data Fundamentals**:
  - Data is essential for backtesting; past performance increases future likelihood.
  - **1-minute data** enables aggregation to custom timeframes (e.g., 2m, 3m, 10m, 33m) by rolling/parsing candles (use AI for implementation).
  - Standard timeframes for initial validation: **1d, 6h, 1h, 15m, 5m, 1m**.
- **Exchange Strategies**:
  - **Multi-exchange versatility**: Enables arbitrage (e.g., ETH at $4,000 on OKX vs. $3,800 on FEX).
  - Personal setups: **Spot no-leverage** (hyperliquid preferred), perps on semi-decentralized platforms.
  - **Arbitrage/edge awareness**: Focus daily procedures reveal exchange vulnerabilities.
- No specific algorithms, formulas, or stats detailed beyond RBI; emphasis on high-volume testing (100+ ideas).

## Development Tips & Best Practices
- **Persistence Mindset**: Every loser is progress—eliminates bad ideas, builds reusable components. Competition seeks "magic pills" (1-2 tests); outpace by volume.
- **Avoid Common Pitfalls**:
  - Don't build bots first (speaker's early mistake—years wasted).
  - Skip backtesting → live failure.
  - Overfitting: Stick to standard timeframes initially; optimize later sparingly.
  - Exchange fixation: Minor detail; don't let it delay R&B.
- **Optimization**:
  - **Daily routine**: 4 hours on RBI (research/alpha gen → backtest → implement).
  - Reuse indicators (e.g., VWAP) across strategies for compounding efficiency.
  - **Small live starts**: Use "throwaway" capital; scale on backtest alignment.
  - **Exchange switching**: Learn quirks via CCXT; debug in Discord code-help.
- **Testing**: Backtests aren't 100% predictive (YouTube hype vs. reality); validate 5 winners before live.

## Tools & Technologies
- **Data Sources**:
  - **Free unlimited Discord bot** (boot camp members): Request via channel (e.g., "Mana 1h 100w", "SOLUSD 1m 8w", "ETHUSD 6h 10w", "BTCUSD 1d 300w").
    - Format: **SYMBOL TIMEFRAME WEEKS** (e.g., change symbol like SOL/BTC/WIF; timeframes: 1d/6h/1h/15m/5m/1m).
    - Outputs data instantly; community-visible (e.g., recent: SOLUSD 1m 8w).
    - Free tier: Limited daily requests; unlimited for members (vs. $50-300/month elsewhere).
    - Alternatives mentioned: Free liquidation data ($300/month value).
- **Libraries/Frameworks**:
  - **CCXT**: Unified API for 100+ exchanges (e.g., Binance, Alpaca, Binance.US, FEX, OKX). Handles orders/symbols; small tweaks per exchange.
- **Exchanges/Platforms**:
  | Exchange    | Type                  | Notes |
  |-------------|-----------------------|-------|
  | **FEX**    | CEX (via CCXT)       | Boot camp primary; easy for learning. |
  | **Hyperliquid** | Perps, semi-decentralized | 150+ symbols, fast token adds, instant withdrawals; boot camp update focus. |
  | **DYDX**   | Perps, decentralized | ~20 symbols; trickier API/connection. |
  | **Coinbase**| Spot (no leverage)  | Hyperliquid; not algo-focused. |
  - **VPNs**: For geo-restricted access.
- **Environments**: Discord for data/code-help; boot camp codebases (FEX/CCXT → Hyperliquid).

## Actionable Insights
1. **RBI Implementation**:
   - Research → Generate/backtest 100 ideas → Select 5 winners.
   - Daily: 4h RBI split.
2. **Data Download**:
   - Join Discord (boot camp role required).
   - Post exact format: e.g., `I want BTCUSD 1m 52w`.
   - Aggregate 1m to custom TF (resample/OHLC roll-up).
3. **Exchange Setup**:
   - Start with **FEX via CCXT** (boot camp code).
   - Google "CCXT exchanges" for full list/docs.
   - Switch: Adapt quirks (e.g., Hyperliquid non-CCXT).
   - Test paper/live small post-backtest.
4. **Boot Camp Flow**:
   - Learn FEX/CCXT first (no live orders needed).
   - Update: Hyperliquid setup in next videos.
   - Debug: Post code-help channel.
5. **Live Deployment**:
   - Small size → Monitor vs. backtest → Scale.

## Important Notes & Warnings
- **Risks**:
  - **95% backtests fail**: Normal; persistence key.
  - **Exchange failure**: FTX collapse—funds trapped on CEX (approval delays, insolvency). Prefer **perps DEXes** (instant smart-contract withdrawals).
  - **Live ≠ Backtest**: Markets change; not every winner translates.
  - **US/Legality**: No financial/legal advice; VPNs for access (speaker US-based).
- **Limitations/Caveats**:
  - CCXT needs per-exchange tweaks (e.g., symbols, auth).
  - Data requests take time for large volumes.
  - Hyperliquid/DYDX: Semi-decentralized (team oversight); DYDX limited symbols.
  - **Overfitting risk** on custom TFs.
  - Non-backtestable edges exist (e.g., snipers) but RBI focus maximizes probability.
- **Edge Cases**:
  - Obscure exchanges for arb (e.g., price dislocations).
  - Boot camp members: Unlimited data; free tier limited.
  - No live orders during learning—focus R&B (zero cost/risk).