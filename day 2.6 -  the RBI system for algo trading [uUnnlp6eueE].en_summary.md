# day 2    the RBI system for algo trading [uUnnlp6eueE].en

*Summary generated from transcript*

---

# Summary: Day 2 - The RBI System for Algo Trading [uUnnlp6eueE].en

## Overview
This video (Day 2 of an algo trading bootcamp) provides an introductory update on **workspace setup in Visual Studio Code (VS Code)** for beginners and introduces the speaker's **RBI system** (Research, Backtest, Implement) as the core workflow for automating trading. It emphasizes **slowing down** to avoid common pitfalls like rushing into bot-building without validation. No live code or backtests are shown; focus is on process, folder organization, and mindset for intermediate quants transitioning to automation. Upcoming videos cover building "data streams" and "productivity app" projects for quick wins.

## Key Concepts & Technical Details
- **RBI System**: Speaker's personal procedure for profitable algo trading automation:
  | Step | Description | Goal |
  |------|-------------|------|
  | **Research** | Find strategies from academic papers (e.g., RSI, MACD+RSI via Google Scholar searches like "RSI strategy"). Use Discord's "Quant read" for paper-based ideas and Quant Elite section for shared backtest code. Add personal **edge** to strategies—no "magic bullet." | Generate ideas; compete by reading what others ignore. |
  | **Backtest** | Validate strategies historically. Show **5-10 profitable backtests** before proceeding. Cycle: Research → Backtest → Discard failures → Repeat. | Prove edge exists; free activity to filter winners. |
  | **Implement** | Code bots **only** for proven backtests. Start **small size**; monitor ~**30 days** for live match to backtest. Scale if aligned. | Automate 24/7 emotion-free trading; be the "casino" (house edge) vs. player. |
- No specific algorithms, math, stats, formulas, or code snippets shown—focus on high-level process.
- Trading context: Crypto-focused (e.g., mentions Solana sniper bot as non-backtestable opportunity derived from RBI).
- Philosophy: Most time (daily routine) spent in Research/Backtest loop. Opportunities beyond pure backtests (e.g., exchange arbitrage, new market regimes).

## Development Tips & Best Practices
- **VS Code Workflow** (addresses beginner confusion):
  - Create a root **Dev** (or "Developer") folder (e.g., Desktop/Dropbox for multi-device sync).
  - Subfolders per project: e.g., `data_streams`, `productivity_app`, `RSI_MACD_backtest`.
  - Launch VS Code → **File > Open Folder** → Select project subfolder (VS Code is a "text editor shell"—blank until folder opened).
  - Create files: Right-click → New File → Name with `.py` extension (e.g., `productivity.py`, `main.py`—name irrelevant).
  - VS Code auto-detects/refreshes folder contents; adds new files (e.g., `.txt`) dynamically.
- **Project Organization**: One Dev folder holds **all projects/backtests/bots/data streams**. Manifest intent (e.g., folder names) to stay focused.
- **RBI Best Practices**:
  - Daily commitment: **1-2 hours** when brain is fresh; treat as non-negotiable.
  - Avoid emotional rush: Trading is fast-paced; algo requires **slow, deliberate** process.
  - Build **portfolio of 5-10 winners** before botting; some backtests fail live.
  - Personal edge: Tweak paper/Discord strategies.
- **Common Pitfalls**:
  - Rushing to bots without backtests (speaker's early mistake—lost money/time).
  - VS Code misuse: Opening blank windows instead of folders.
  - Over-reliance on backtests: Not all translate live; other opportunities (e.g., non-testable snipers) emerge from RBI.
- **Optimization**: Focus > Speed. Productivity app (upcoming) enforces daily RBI focus.

## Tools & Technologies
- **IDE**: **Visual Studio Code** (VS Code)—core for all projects; treated as folder-based text editor.
- **Language**: **Python** (implied; `.py` files for bots/backtests).
- **Resources**:
  - **Google Scholar**: Search trading strategies (e.g., "RSI strategy", "MACD and RSI strategy").
  - **Discord**: "Quant read" channel for paper strategies; Quant Elite section for shared backtest code.
- No libraries/APIs/data sources yet (teased for future: backtests, bots, data streams).
- No specific platforms/exchanges mentioned.

## Actionable Insights
1. **Setup VS Code Workspace**:
   - Create `Dev` folder → Subfolders (e.g., `data_streams`, `productivity_app`, strategy-specific like `RSI_MACD_backtest`).
   - VS Code: **File > New Window** → **File > Open Folder** → Navigate to subfolder → **Allow** if prompted.
   - New file: Right-click in explorer → **New File** → `filename.py`.
2. **Implement RBI Daily**:
   - **Research**: Google Scholar/Discord → Note ideas → Create backtest folder.
   - **Backtest**: Run 5-10 until profitable (tools in future videos).
   - **Implement**: Bot with **small position size** → Live test 30 days → Scale if matches.
3. **Quick Wins**: Follow next videos for `data_streams` (real-time data?) and `productivity_app` (focus timer—running in video).
4. **Testing/Validation**: Backtests first (historical proof); live small-size forward test. No deploy without backtest win.
5. **Routine**: Block **daily fresh-brain time** for RBI loop.

## Important Notes & Warnings
- **Risks**: Bots can fail live even with good backtests—**start small**, expect blowups (fine if size irrelevant). Don't deploy unproven strategies (house vs. gambler odds).
- **Limitations/Caveats**: RBI isn't foolproof; some edges (e.g., Solana sniper) non-backtestable but RBI-derived. No guarantees—add **personal edge**. Research is free but time-intensive.
- **Edge Cases**: 
  - Seasoned traders: Skip research if strategies exist, but **still backtest**.
  - Non-strategy opportunities: Arise during RBI (e.g., exchange events, regimes).
  - Emotion trap: Crypto FOMO leads to bot-rush; counteract with process.
- **Mindset Warning**: Speaker stresses **slow down**—bootcamp shows bots, but RBI prevents losses. "What you put out (focus) you get back." Commit consistently for 100% catch-up.