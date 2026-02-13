# DAY 2   Coding Basics and Things you need to know [OCwnHh0o F0].en

*Summary generated from transcript*

---

# Summary: DAY 2 - Coding Basics and Things You Need to Know [OCwnHh0o F0].en

## 1. Overview
This video is **Day 2 of an algorithmic trading bootcamp**, serving as a **fundamentals-focused introduction** to coding setup and essential Python basics for quant trading (primarily crypto via CCXT, but adaptable to stocks). The instructor emphasizes rapid setup, key tools/packages, learning strategies, and a mindset for self-directed mastery. No specific trading algorithms, strategies, or backtests are implemented—focus is on **environment configuration, package recommendations, debugging tips, and iterative learning** to prepare for subsequent algo-building videos. Aimed at beginners transitioning to intermediate quant dev, with encouragement to research deeply and practice 4+ hours/day.

## 2. Key Concepts & Technical Details
- **No trading strategies, algorithms, or quantitative methods** covered yet—this is pure setup. Future videos will build on these foundations for algos, backtesting, and live trading.
- **Core Python Basics Referenced** (assumed prior knowledge; links/resources recommended):
  - Variables, loops (for/while), functions.
  - Python **3.x** (e.g., 3.8.5)—**newest version only**; ignore Python 1/2 (analogy: don't buy iPhone 1 when iPhone 15 exists).
- **Import Mechanics**:
  - `import pandas as pd` → Call via `pd.` (alias shortens usage; e.g., `import ccxt as c` → `c.`).
  - After `pip install`, restart editor for full integration (green highlight indicates readiness).
- **No formulas/calculations**—video teases packages like NumPy for math, TA for indicators, Backtrader for backtesting.

## 3. Development Tips & Best Practices
- **Debugging & Learning Workflow ("Rule of 3")**:
  - Google: `"[exact question] stack overflow"` (e.g., "how do I print in python stack overflow").
  - Open **3-5 tabs**, read **question first**, then **all answers**. Type out solutions manually.
  - Benefits: Answers evolve your question; exposes unexpected knowledge; overcomes intimidating code syntax (it's "just English").
  - Apply to YouTube videos/docs too—**watch/read 3+ sources**.
- **Package Mastery Plan**:
  - Dedicate **1 hour/day per package**: Google `"[package] documentation"`, read user guide, type out "10 Minutes to [Package]" tutorials.
  - Iterative: Intimidating at first, but typing builds fluency.
- **Daily Commitment**: **4 hours/day** (e.g., 2x 2-hour sessions with breaks for recovery, like athlete training). Instructor did this for 2 years to build expertise.
- **Common Pitfalls**:
  - Skipping basics (loops/functions)—do free 3-4 hour YouTube courses first.
  - Not using virtual envs—leads to package conflicts.
  - Copy-pasting code—**always type manually** to learn.
- **Optimization**: Use Anaconda for isolated envs (e.g., 'Quant' for trading); restart VS Code after pip installs.

## 4. Tools & Technologies
- **IDE/Editor**: **Visual Studio Code (VS Code)**—primary editor for bootcamp. Download via Google; install **Python extension** (search "Python").
  - Recommended Extensions:
    | Extension          | Purpose                  |
    |--------------------|--------------------------|
    | Color Highlight    | Syntax coloring          |
    | Auto Docstring     | Auto-generate docstrings |
    | Error Lens         | Inline error highlighting|
    | Path Intellisense  | File path autocompletion |
    | Pylance/Python     | Python language server   |
- **Python Environment**:
  - **Python 3.8.5** via **Anaconda** (virtual envs prevent conflicts; e.g., create 'Quant' env for trading).
  - Setup link/note promised in video description.
- **Key Packages** (pip install via terminal; study docs deeply):
  | Package     | Alias/Usage                  | Purpose |
  |-------------|------------------------------|---------|
  | **ccxt**   | `import ccxt` or `as c`     | Connect to **crypto exchanges** (adaptable to stocks). Core for live trading. |
  | **pandas** | `import pandas as pd`       | **Data manipulation** (most important; "10 Minutes to Pandas" tutorial). |
  | **numpy**  | `import numpy as np`        | **Math/array operations**. |
  | **datetime**| `import datetime`           | Date/time handling. |
  | **ta**     | `pip install ta`<br>`import ta` | **Technical analysis** (indicators like RSI, MACD). |
  | **backtrader** | `pip install backtrader` | **Backtesting framework**—heavy use in bootcamp. |
- **Package Installation**: Terminal: `pip install [package]` (e.g., `pip install ta`). Links to PyPI.org for verification.
- **Resources** (video description):
  - Anaconda setup guide.
  - Python book.
  - Free YouTube: Python basics, VS Code/Anaconda setup, loops/functions, pip/import.

## 5. Actionable Insights
- **Setup Steps**:
  1. Download/install **VS Code**.
  2. Install **Anaconda** → Create virtual env (e.g., `conda create -n Quant python=3.8.5`; activate with `conda activate Quant`).
  3. In VS Code: Install Python + listed extensions.
  4. Terminal (in env): `pip install ccxt pandas numpy ta backtrader`.
  5. Test: `import pandas as pd` (no errors = success).
- **Study Schedule**:
  | Day Focus          | Action |
  |--------------------|--------|
  | Pandas             | Read docs, "10 Minutes to Pandas". |
  | NumPy/CCXT/TA/Backtrader | 1 hour/package; type examples. |
  | Basics             | 3-4 hour YouTube on loops/functions/variables. |
- **Trading Adaptation**: CCXT code works for stocks (adapt exchange connections later).
- **Validation**: Google issues → Rule of 3. Type code manually. Restart VS Code post-install.

## 6. Important Notes & Warnings
- **Risk Considerations**: No live trading yet—focus on **fundamentals as Lego blocks**. Build **your own edge/algos**; shared strategies → arbitrage → zero profit.
- **Limitations/Caveats**:
  - Bootcamp assumes basic Python; pause for free courses if needed.
  - Crypto-focused (CCXT), but **stocks compatible** (adapt connectors).
  - Packages may need env-specific installs; instructor uses separate video env.
  - Industry is **secretive**—no "billion-dollar algo" handouts; reverse-engineering risk.
- **Edge Cases/Mindset**:
  - **Practice like pros**: Athlete analogy (multiple daily sessions); Wayne Gretzky quote ("miss 100% of shots not taken") → **test more strategies faster**.
  - **Alpha from originality**: Master packages/docs → innovate.
  - **Overwhelm Fix**: Iterative (4 hrs/day); envious of bootcamp condensers' efficiency vs. instructor's self-taught path.