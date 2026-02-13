# Day 42 day 42    million agent and tiktok agent.en

*Summary generated from transcript*

---

# Day 42: Million Agent and TikTok Agent Summary

## Overview
This video (Day 42 of a series) demos two new, early-stage AI agents from the **Quant Elite GitHub repo**:
- **Million Agent**: Harnesses **Gemini Flash 2.0**'s **1 million token context window** to query massive knowledge bases from text files, obsoleting traditional RAG for large contexts.
- **TikTok Agent**: Automates TikTok "For You" page scraping for **social arbitrage**—spotting trends in video descriptions and comments *before* Wall Street (via credit card data lags). Inspired by "Dumb Money" traders (Dallas-based, scaled $20k–$30k to millions by riding TikTok hype).

Focus: Data collection tools for quants. No live trading/backtests yet; emphasis on plugging into algos/ML for trend detection. Code is Python-based, modular via **ModelFactory**, but TikTok agent is ~1000-line monolith needing refactor.

## Key Concepts & Technical Details
### Trading Strategies/Techniques
- **Social Arbitrage**: 
  - Buy trending products/companies from TikTok comments/trends (real-time retail sentiment).
  - Sell when Wall Street catches up (credit cards aggregate weeks behind; ignores comments).
  - Edge: Run on shopper demographics (e.g., 30+ women TikTok feeds spend more).
  - Variants: Bullish trends *or* opposite (fear/collapsing companies).
- No formulas/algos implemented; raw data for downstream ML/sentiment analysis.

### Million Agent
- **Core Logic**:
  ```python
  # Pseudo-code from demo
  knowledge_base = load_all_txt_files("knowledge_base/")  # Concat all into single string
  while True:
      query = input("What do you want to know? ")
      response = model.generate_response(prompt=f"{knowledge_base}\nQuery: {query}")
      print(response)
  ```
- Loads **all .txt files** from folder → 1M context prompt → Gemini query.
- Example: "Top 10 policies to follow" from Facebook ad policy docs → Accurate summary.
- Replaces RAG: "One context call" for huge docs (backup for OpenAI's small windows).

### TikTok Agent
- **Automation Flow** (non-live videos only):
  1. Open TikTok For You page.
  2. Press **down arrow** → Next video.
  3. Copy URL → Check `'live'` substring → Skip if live (UI quirks).
  4. Detect **share button** (AI vision) → Adjust click positions.
  5. Click **chat button**.
  6. **Screenshot** comments + video gist.
  7. **GPT-4o-mini** analyzes: Extract **video description** + **all comments** → Log to CSV/DataFrame.
  8. Repeat (configurable `max_videos`; e.g., ran 385 videos in hours).
- **Output CSV Columns** (inferred):
  | Video Description | TikTok Features | Comments List |
  |-------------------|-----------------|---------------|
  | "Two women dressed in white dresses who are pregnant and holding ultrasound videos or photos" | N/A | ["comment1", "comment2", ...] |
- Handles **live detection**:
  ```python
  url = copy_current_url()  # Cmd+A, Cmd+C
  if 'live' in url:
      navigate_away_from_live()  # Special clicks/scrolls
  ```
- **AI Prompts** (top of code for easy tweak):
  - Analysis: Describe video + list *all* comments from screenshot.
  - Share button detection: "Is there a share button? Coordinates?"

### Shared Infrastructure
- **ModelFactory**: Factory pattern for LLMs.
  ```python
  from source.models import ModelFactory
  model = ModelFactory.get_model("gemini-flash-2.0")  # Or "gpt-4o-mini"
  response = model.generate_response(prompt)
  ```
  - Supports: Gemini, OpenAI, DeepSeek, Grok, Llama.
  - Features: API key mapping, availability checks, OpenAI-like interface (unified `generate_response`).
- **BaseModel**: Abstract class for standardization.
- **GeminiModel**: Inherits BaseModel, uses `google-generativeai`.

No math/stats: Pure automation + vision LLM extraction.

## Development Tips & Best Practices
- **Coding Tricks**:
  - **Config at top**: `tiktok_url`, `screenshots_dir`, `data_dir`, `max_videos`, `model_name` for quick tweaks.
  - **Screen automation**: PyAutoGUI-style (mouse clicks by coords, down arrow, Cmd+C/A for URL/copy).
  - **Position finder tool**: Use provided helper to get exact x,y for chat/share buttons (resolution-specific).
  - **Error handling**: Check screenshot exists, live URLs, share button → Retry/branch logic.
  - **Data-first**: Log raw CSV → Analyze later (ML/ChatGPT for trends).
- **Best Practices**:
  - Model-agnostic via Factory.
  - Unattended runs: Evenings/away from PC.
  - Multi-account: Diverse feeds (basketball vs. shopping).
- **Pitfalls to Avoid**:
  - **Monolithic code**: Break >1000 lines into files.
  - Live videos break layout → Always detect/skip.
  - UI changes → Recalibrate coords.
  - Overkill LLMs → GPT-4o-mini suffices for screenshots.
- **Optimizations**:
  - Cheap vision model for scale.
  - 24/7 potential (human-like browsing evades some limits).

## Tools & Technologies
- **LLMs/APIs**:
  | Model | Use | Context |
  |-------|-----|---------|
  | Gemini Flash 2.0 | Million Agent queries | 1M tokens |
  | GPT-4o-mini | TikTok screenshot analysis | Vision (cheap/fast) |
- **Libraries**:
  - **AI**: `google-generativeai`, `openai`.
  - **Automation**: PyAutoGUI (screenshots, clicks, keys: down arrow, Cmd keys).
  - **Data**: Pandas (DataFrames → CSV).
  - Custom: `ModelFactory`, `BaseModel`.
- **Platforms/Data**:
  - TikTok web (For You page URLs).
  - GitHub: **Quant Elite** repo (full code).
- **Environments**: macOS (Cmd key), local Python, browser (Chrome?).

## Actionable Insights
1. **Clone & Run Million Agent**:
   - `git clone [Quant Elite repo]`
   - Add .txt to `knowledge_base/`.
   - `python million_agent.py` → Query interactively.
   - Integrate: `response = million_agent_query(full_context, question)`.

2. **Setup TikTok Agent**:
   - Config vars:
     ```python
     TIKTOK_URL = "https://www.tiktok.com/foryou"  # Your feed
     MAX_VIDEOS = 100
     MODEL = "gpt-4o-mini"
     ```
   - Run position finder → Set coords (chat_btn_x, share_btn_region, etc.).
   - `python tiktok_agent.py` → Watches, logs `data/tiktok_analysis.csv`.
   - Scale: Multiple scripts/accounts → Aggregate CSVs.

3. **Next Steps/Testing**:
   - Short runs (max_videos=10) → Verify coords/logs.
   - Analyze CSV: LLM prompt "Find trends/stocks in comments" or scikit-learn TF-IDF/sentiment.
   - Backtest: Correlate trends → stock moves (e.g., hype → +5% in 1-2 weeks?).

## Important Notes & Warnings
- **Risks**:
  - **ToS/Legal**: UI scraping may violate TikTok rules → Account bans. Use proxies/VPNs/multi-accounts ethically.
  - **Trading**: Speculative; trends ≠ profits (e.g., hype fades, or inverse signals). No guarantees vs. Wall Street.
  - **Costs**: LLM API (low, but scales with videos); compute for 24/7.
- **Limitations/Caveats**:
  - **Fragile**: Screen/resolution/browser-dependent. TikTok UI updates break coords.
  - **Prototypes**: Early/unpolished; refactor needed. No API → Slow/human-speed.
  - **Data Quality**: Noisy comments; feed-biased (e.g., speaker's = basketball/Puerto Rico).
  - **Lives**: Skipped (quirky UI); ~few % of feed.
- **Edge Cases**:
  - Share button absent → Different click zones.
  - Long videos/missing comments → Incomplete screenshots.
  - Rate limits → Mimic human (pauses? Not shown). 

**Repo**: Search "Quant Elite" on GitHub for full code. Ideal for quants building trend algos!