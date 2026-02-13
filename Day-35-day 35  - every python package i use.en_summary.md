# Day 35 day 35    every python package i use.en

*Summary generated from transcript*

---

# Summary: "Day 35 - Every Python Package I Use"

## Overview
This video is a walkthrough of the presenter's `requirements.txt` file from their ~1-year-old Python environment used for algorithmic trading, backtesting, machine learning, bots, and data analysis. It lists ~300 packages, with explanations for key ones relevant to **algo trading**. The goal is to inspire viewers to study these deeply for "alpha" (e.g., hidden insights in NumPy/Pandas). No specific trading strategies or code examples are shown—just package purposes, use cases, and tips. The presenter promises to post the full `requirements.txt` in their "Quant Elite" section.

## Key Concepts & Technical Details
No explicit trading strategies, algorithms, formulas, or quantitative methods are detailed (focus is on tools). Highlights include:

- **Backtesting Libraries**:
  - **backtrader**: Original library used; supports **multi-asset data**, **custom columns** beyond OHLCV (open/high/low/close/volume).
  - **backtesting.py**: Preferred for **better/prettier stats**; switched back to backtrader recently for flexibility.
  - Note: Both are "incredible" for every algo trader; quirks exist (e.g., lack of maintenance), prompting exploration of new libraries.

- **Machine Learning & Optimization**:
  - **DEAP**: Genetic algorithms and ML features.
  - **scikit-learn (sklearn)**, **XGBoost**, **TensorFlow**, **Keras** (easier TensorFlow install on Mac), **PyTorch**: General ML; Keras/TensorFlow tricky on macOS.
  - **Numba**: **Compresses numerical calculations** for speed (e.g., evolutionary algorithms, HFT); makes Python computations faster (closer to C-level performance).
  - **statsmodels**: Used in **arbitrage bots**.
  - **Hugging Face**: Pre-trained **LLM/ML models** for sentiment analysis (e.g., Twitter bot via old API).

- **Technical Indicators**:
  - **pandas_ta**: **150-200 indicators**, Pandas-formatted.
  - **TA** and **ta-lib**: **Hundreds more indicators** (combined ~400 across packages).

- **Data/Speech Processing**:
  - **Google Cloud Speech**: Real-time transcription during streams → AI summarization (e.g., last 5 minutes as "short-term memory").
  - **OpenAI Whisper**: Speech-to-text.
  - **YouTube Transcript API**: Extracts transcripts for video analysis.
  - **PyPDF**: PDF-to-text (e.g., research papers → LLMs).

No mathematical formulas or stats calculations explained.

## Development Tips & Best Practices
- **Deep Study**: Treat packages like NumPy/Pandas as multi-month studies—**screenshot lists and Google/AI-dive** for alpha.
- **Speed Optimization**:
  - Use **Numba** for numerical-heavy tasks (e.g., evolutionary algos, HFT—"every second counts").
  - **Polars** > Pandas for **faster data ops** (Rust-based alternative).
- **Environment Management**: `pip freeze > requirements.txt` to export your full pip list instantly.
- **Web Dev**: **Flask** for quick servers/backends (easy front-end integration); FastAPI is trendier/modern alternative (people "make fun" of Flask but it's simple).
- **Bots/Automation**: Combine **Selenium** (browser control) + AI for advanced bots (e.g., tab-clicking).
- **Documentation**: **Jupyter notebooks** for process documentation (data science roots).
- **Scheduling**: **schedule** package for timed tasks.
- **Avoid Pitfalls**: Backtesting libs have **quirks/lack maintenance**—consider building your own. Regex (**re**) annoying but essential for parsing messy web data.

## Tools & Technologies
**Core Libraries for Algo Trading**:
- **Data Handling**: **pandas** (Excel/CSV powerhouse, #1 package), **numpy** (equations/functions), **polars** (faster Pandas).
- **Plotting**: **matplotlib** (essential for finance plotting), **seaborn**.
- **Backtesting**: **backtrader**, **backtesting.py**.
- **Indicators**: **pandas_ta**, **ta**, **ta-lib**.
- **Exchanges/APIs**: **ccxt** (all exchanges + Coinbase), **coinbase**, **hyperliquid** (decentralized, bootcamp tutorials), **solana** (Solana txns), **yfinance** (financial data).
- **ML/AI**: **DEAP**, **scikit-learn**, **tensorflow**, **keras**, **xgboost**, **huggingface-hub**, **openai**, **open-interpreter**, **whisper**.
- **Web/Scraping**: **beautifulsoup4** (scraping), **selenium** (browser automation), **requests** (HTTP).
- **Audio/Speech**: **pyaudio**, **speechrecognition**, **google-cloud-speech**.
- **Other**: **discord.py** (Discord bots, e.g., YouTube transcript analyzer), **flask**/**fastapi** (servers), **pyautogui** (GUIs), **pypdf** (PDFs), **notion-client** (Notion DB stats tracking), **filelock**, **regex**, **play-sound** (motivation timers), **schedule**.

**Environments**: macOS (TensorFlow/Keras install issues), Jupyter notebooks.

## Actionable Insights
1. **Export Your Env**: Run `**pip freeze > requirements.txt**` → study/share.
2. **Backtesting Setup**:
   - Start with **backtrader** for multi-asset/custom data.
   - Use **backtesting.py** for quick stats.
3. **Speed Up Code**:
   - `@numba.jit` decorator on numerical functions.
   - Switch to **polars** for large DataFrames: `import polars as pl; df = pl.read_csv(...)`.
4. **Indicators**: `import pandas_ta as ta; df.ta.strategy("all")` for 150+ indicators.
5. **Sentiment Bot**: Hugging Face models + old Twitter API (adapt for current limits).
6. **Notion Tracking**: Connect via **notion-client** API for live stats DB.
7. **Speech Summary**: Google Cloud Speech → OpenAI for real-time stream notes.
8. **Test**: Post full `requirements.txt` in communities like Quant Elite; screenshot for reference.

## Important Notes & Warnings
- **Maintenance Issues**: Backtesting libs (backtrader/backtesting.py) have **quirks, unmaintained**—build/test your own or find alternatives.
- **Platform Quirks**: TensorFlow/Keras **tricky on macOS** (use Metal variant); some installs experimental (e.g., `tensorflow-macos-metal`).
- **API Limits**: Twitter sentiment harder now (post-API changes); adapt Hugging Face models.
- **Speed Critical**: Python slower than C for HFT/evo algos—**Numba/Polars essential**, but not a full substitute.
- **No Guarantees**: Packages enable alpha, but **deep study required** (e.g., NumPy = months of learning).
- **Risks**: General trading risks implied (arbitrage bots, HFT); no specific warnings, but unmaintained tools could fail in production.
- **Edge Cases**: Multi-asset/custom data needs backtrader; regex for "weird characters" in scraping.