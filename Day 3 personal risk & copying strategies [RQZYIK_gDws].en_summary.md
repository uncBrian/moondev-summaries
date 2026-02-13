# d3： personal risk & copying strategies [RQZYIK gDws].en

*Summary generated from transcript*

---

# Video Summary: "d3： personal risk & copying strategies [RQZYIK gDws].en"

## Overview
This video (part of an algo trading bootcamp) shifts focus from traditional trade risk management (e.g., stop losses/take profits) to **personal and emotional risk management**. It emphasizes automating trading to remove human emotions, protecting your "personal algorithm" from biases, and **strongly warns against copying others' strategies or bots**. The speaker shares personal experiences to advocate for self-developed, coded strategies via research, backtesting, and iteration. No new code or strategies are taught here—it's motivational with references to prior projects (e.g., liquidation map).

## Key Concepts & Technical Details
- **Emotional Risk in Markets**: Market movements (e.g., abnormal volume spikes) reflect competitors' emotions and liquidations. References the **liquidation map project** (built earlier in bootcamp) to visualize others' emotions/liquidations, helping you stay objective.
- **Personal Algorithm**: Your mindset/coding routine as the core risk manager. External inputs (Twitter, texts) introduce biases, leading to bullish/bearish bots influenced by social media.
- **Strategy Lifecycle**: 
  - Develop **original strategies** (not copies).
  - **Backtest** on historical data to validate profitability.
  - Implement in bots with **small position sizes** initially.
- **Alpha Decay**: If everyone runs the same strategy, **alpha (edge) goes to zero** due to math—whales with large capital ($10M+ trades) capture it, leaving no room for retail.
- **Drawdown Dynamics**: Profitable algos cycle like charts (up/down). Without understanding the strategy, you'll panic and shut off during **10%+ drawdowns**, missing recovery.
- No specific algorithms, math formulas, stats, or code snippets discussed. General process: **research → backtest → implement → tweak → repeat**.

## Development Tips & Best Practices
- **Code Yourself**: Learn coding (speaker spent **4 hours/day** initially) to own the full stack—backtesting, tweaks (e.g., change SMA from 20 to 25), new bots. Avoid hiring devs ($5-10K per bot/change).
- **Daily Routine for Productivity**:
  - Identify your **most productive time** (e.g., morning for high energy/discipline).
  - Protect first 1-4 hours: No Twitter/texts (avoid subconscious biases); workout, meditate, then code.
- **Iteration Mindset**: No perfect bot day one. Expect constant tweaks as markets change. Build multiple bots (2nd, 3rd) to test ideas.
- **Collaboration**: Form small **"clans" (2-5 people)** in Discord for motivation (like video game clans with daily practice/battles). Share ideas but **limit group size** to preserve edge.
- **Pitfalls to Avoid**:
  - Building emotion-driven bots (e.g., long-only when euphoric, short when down).
  - Seeking "most profitable strategy" in Discord—leads to quick/easy path failure.
  - Over-reliance on hires: Can't maintain secretive edges cheaply.

## Tools & Technologies
- **Research Sources**: Google Scholar, YouTube for strategy ideas (even if they "don't make sense"—backtest to validate).
- **Bootcamp Context**: References prior projects (liquidation map for spotting emotions). Assumes coding environment from earlier videos (not specified here).
- **Platforms**: Discord for community/clans; no libraries, APIs, or data sources detailed.
- **General**: Backtesting tools implied (from bootcamp); crypto trading focus.

## Actionable Insights
1. **Build Personal Routine**:
   - Morning (or peak time): Workout/meditate → 4 hours coding → Output (e.g., backtested strategy).
2. **Strategy Development Process**:
   - Brainstorm ideas (personal experience, Scholar/YouTube).
   - **Backtest rigorously** (profit-focused, regardless of intuition).
   - Code/implement bot with **small sizes**.
   - Monitor; tweak parameters (e.g., SMA periods); scale if viable.
3. **Start Small Clan**:
   - Post in Discord: "Join my 2-5 person clan for daily 4-hour algo sessions at [time]."
   - Practice like game clans (e.g., daily "battles"/tests).
4. **Validate Before Live**: Always backtest past performance; go live only after confirmation.
5. **Test Edge Ideas**: Even counterintuitive strategies—**backtest decides profitability**.

## Important Notes & Warnings
- **Risks**:
  - **Human Bias**: Morning social media = biased bots (bearish/bullish echo chambers).
  - **Copy Bots Fail**: Alpha erodes with popularity; unknown strategy → panic off during drawdowns → miss rebounds.
  - **Whale Dominance**: Large players absorb edge from crowded strategies.
- **Limitations/Caveats**:
  - No instant profits—requires coding skills, iteration (speaker: 3.5 years process).
  - Shared strategies erode if group >5 people.
  - Bootcamp teaches *how to build*, not "plug-and-play" bots.
- **Edge Cases**:
  - Profitable algos drawdown like charts—**know your strategy** to endure.
  - Funds/copy services only work if they hoard the algo (raise money, run privately)—retail copies get zeroed.
  - New learners: Protect peak energy time; avoid "quick wins" seekers.
- **Speaker's Cred**: 15+ years tech (1000+ products, 200+ devs hired), switched to self-coding for algos; crypto focus.

*Thorough summary captures all insights—no deep tech here, but strong philosophy for quant devs. Watch prior videos for liquidation map/code.*