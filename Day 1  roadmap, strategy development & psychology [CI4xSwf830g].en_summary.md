# d1：  roadmap, strategy development & psychology [CI4xSwf830g].en

*Summary generated from transcript*

---

# Summary: "d1： roadmap, strategy development & psychology [CI4xSwf830g].en"

## Overview
This video introduces Day 1 of a 15-day (expanding to 100+ days) algorithmic trading bootcamp. It covers the speaker's **RBI process** (Research, Backtest, Implement small) for strategy development, psychological mindset for out-trading emotional "hand traders," and a detailed roadmap for bootcamp success. Emphasis is on community support via Discord (members chat, code help, quant strategies section), persistence in learning coding/backtesting, and building a "personal algorithm" (daily routine) to avoid biases. No live code or specific algos are shown—focus is motivational/process-oriented, with promises of technical details in later videos (e.g., liquidation data analysis, backtesting code).

Target: Beginners to intermediates transitioning from manual trading; assumes no prior coding knowledge.

## Key Concepts & Technical Details
- **Trading Opponents**: Emotional hand traders (demographics: young, fast-paced, panic-selling on volume spikes). Use **liquidation data** (e.g., $1M–$1B events across crypto) to identify panic (buy when others sell). Bootcamp will teach liquidation data analysis for edge.
- **RBI Process** (Speaker's 3.5-year refined procedure):
  | Step | Description |
  |------|-------------|
  | **R: Research** | Ideate strategies. No specific algos coded here, but examples: news-based trading (risk-adjusted), statistical arbitrage, pairs trading, trend following, VWAP (volume decomposition). Combine pieces for hedging portfolios (e.g., multiple strategies where winners offset losers). |
  | **B: Backtest** | Code historical simulations to validate profitability. Aim for **5 winning backtests** per strategy before proceeding. Competition skips this—test friends' strategies too. Full coding/backtest examples promised in bootcamp. |
  | **I: Implement** | Deploy to live bots **with small size** (e.g., "something I don't care about"). Live performance **won't match backtests perfectly**—monitor for **similarities/relative likeness** before scaling. Avoid big sizes early. |
- **No Mathematical/Statistical Concepts or Formulas**: High-level only. Mentions Sharpe ratio, drawdowns, volatility, risk appetite qualitatively (match to personal prefs). Alpha from academic rigor.
- **Strategy Sourcing**:
  - **Google Scholar**: Preferred (academic filter: theses, PhDs). Search "trading strategies," "VWAP strategies," etc.
  - AI (e.g., ChatGPT): Generate 20 ideas (e.g., trend following) → refine searches.
  - Other: Twitter (bright minds, less filter), YouTube (lower quality, but idea-sparking), Discord "Quant Strategies" (team-summarized papers—hundreds available, not plug-and-play).

## Development Tips & Best Practices
- **Slow Down**: Avoid hand-trading pitfalls (FOMO, high leverage, untested ideas). Test everything—past performance increases future likelihood (not guaranteed).
- **Edge Building**: Piece strategies together for uniqueness. Hedge across systems.
- **Coding/Learning**:
  - If no coding experience: Day 1 video (3 hours) teaches basics—repeat until proficient.
  - **AI Prompt for Stuck Code**: "Please teach me these concepts by giving me **3 analogies and 3 coding examples** so I fully understand how to use/code this."
  - Repetition: Watch bootcamp 3x (passive → code-along → review/clarify).
- **Common Pitfalls**:
  - Skipping RBI (speaker did: built unprofitable bots immediately).
  - Big sizes on unproven bots.
  - External biases (news, social media) influencing strategies.
  - Gambling untested ideas like competition.
- **Optimization**: Stack 5 backtested winners before live. Grow size only on live/backtest similarity.

## Tools & Technologies
- **Research**: Google Scholar, AI (ChatGPT/"Luxie"/"Chaty BT"), Twitter, YouTube.
- **Community**: Members-only Discord (Quant Strategies section, code help—pinned post for submissions, mods/quants active daily).
- **Development**: 
  - Coding: Python implied (bootcamp provides code files; type manually for learning, download for debugging).
  - Data: Liquidation data (upcoming), historical for backtests.
- **Contact**: mev@...gmail.com or moon@algotrade.com. Discord: @Mev (beware impersonators—speaker rarely DMs first).
- **Bootcamp Resources**: 15+ days videos/code files in Discord "boot camp videos section." Expanding (Day 16–45 planned). AI masterclasses, live events.

## Actionable Insights
1. **Daily Routine ("Personal Algorithm")**:
   - Wake → Gym (20+ min blood flow, no phone).
   - Meditation: Visualize goals (positive focus beats negativity).
   - Code 2–4 hours (no external input first).
   - Commit daily time block.
2. **Bootcamp Roadmap (Commit 100 Days)**:
   | Pass | Approach | Time Est. |
   |------|----------|-----------|
   | 1 | Passive watch (consume). | 15 days (1–2/day). |
   | 2 | Code-along every example. | +15–30 days. |
   | 3 | Review/clarify code (use AI prompts). | +30–55 days. |
   | Total | 100 days for mastery. |
   - If coder: Faster. Non-coder: Extra Day 1 reps.
   - Post goals in chat for accountability.
3. **RBI Implementation**:
   - Research → 5 backtests → Small live bots → Scale on similarity.
4. **Testing/Validation**: Backtests first; live small-size monitoring. No guarantees—depends on work ethic.

## Important Notes & Warnings
- **Risks**: Past performance ≠ future. Bots underperform backtests (slippage, fees, market changes). **Start small**—speaker warns big sizes = self-inflicted loss.
- **Limitations**: No plug-and-play strategies (build your own edge). Research endless but filter for fit (volatility/drawdown prefs).
- **Edge Cases**: Panic liquidations = buy opportunities. Avoid morning bias (emotional selling visible in volume).
- **Mindset Warnings**: You're not alone (community/family). Persistence beats talent. No overnight millions—separate from "fast fast fast" gamblers. Watch DM scams.
- **No Promises**: Profitable bots depend on your effort; coding proficiency guaranteed with 100 days.

*Thorough but high-level video—technical depth (code, data, math) in subsequent bootcamp days.*