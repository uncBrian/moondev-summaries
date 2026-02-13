# Day 30 day 30    never run out of ai.en

*Summary generated from transcript*

---

# Video Summary: "Day 30: Never Run Out of AI"

## Overview
This Day 30 video in an algorithmic trading education series emphasizes leveraging AI/LLMs (e.g., Claude 3.5 Sonnet, OpenAI o1-preview) for coding efficiency. The speaker shares excitement about rapid AI advancements (e.g., o1 fixing a 3-hour Claude stuck point instantly) and demonstrates **two custom tools** to bypass AI platform limits and streamline development:
- **Moon GPT**: A terminal-based OpenAI API wrapper for unlimited chats with memory.
- **Cursor**: An AI-integrated code editor replacing VS Code + Copilot.
No specific trading strategies are detailed (one example prompt mentions backtesting ADX/ATR with `backtesting.py` and `pandas_ta`), but the focus is on AI workflows for quant dev, like generating backtests. Goal: Maximize AI usage without rate limits/credits exhaustion, boosting productivity 1.6x.

## Key Concepts & Technical Details
- **AI Model Evolution**:
  - Claude 3.5 Sonnet was top coder until OpenAI's **o1-preview** (5x jump overnight; "thinks" before responding, emulating reasoning).
  - o1 excels on hard problems (e.g., grammatical evolution in trading algos).
- **Moon GPT Script** (`moongpt.py`):
  - **Files**:
    | File | Purpose |
    |------|---------|
    | `prompt.txt` | User prompt + **sticky rules** (e.g., "Send code in one block", "Explain in-depth"). Top: dynamic prompt (e.g., "Create backtest using backtesting.py, pandas_ta for ADX/ATR"). Bottom: fixed rules. |
    | `response.txt` | AI output (overwritten/cleared). |
    | `memory.txt` | Conversation history (appends user prompt + AI response). Marked with "MEMORY START" / "MEMORY END" for context injection. |
  - **Core Logic**:
    1. Read `prompt.txt`.
    2. Read/inject `memory.txt` (full history sent to API for context).
    3. Call OpenAI API: `client.chat.completions.create(model="o1-preview", messages=[{"role": "system", "content": memory + prompt}])`.
    4. Save response to `response.txt` and append to `memory.txt`.
  - **API Setup**: Uses `os.getenv("OPENAI_API_KEY")` from `dontshare.py`. Flexible model (e.g., `gpt-4o`, `o1-mini`).
  - No math/stats/formulas; emulates chat memory to avoid "stateless" API calls.
- **Cursor Editor**:
  - VS Code fork with built-in AI (Cmd+K for inline edits/generation, Cmd+L for chat/debug).
  - Applies diffs directly (review/add/remove blocks; "Accept" or Cmd+Enter/Backslash).
  - Example: "Update code to use termcolor for blue/orange terminal prints."

## Development Tips & Best Practices
- **AI Prompting**:
  - Use **sticky rules** in `prompt.txt` bottom (avoids re-specifying; e.g., code blocks, depth).
  - Append conversations for memory; delete `memory.txt` for new chats.
- **Moon GPT Workflow**:
  - Run `python moongpt.py` in terminal (keep open; edit `prompt.txt`, rerun).
  - Copy-paste responses like ChatGPT; proves memory (e.g., "Send backtest from earlier").
- **Cursor Workflow**:
  - Cmd+K: Generate/edit selected code (e.g., "Build Tic-Tac-Toe", "Make terminal colorful with termcolor").
  - Cmd+L: Debug/explain (e.g., paste output: "Debug this error; make colorful").
  - Settings: Customize hotkeys (Cmd+Enter, Cmd+Backslash), add "always-on rules", default models.
  - **Efficiency Hack**: No browser/copy-paste; direct apply saves "seconds → hours" daily.
- **Pitfalls to Avoid**:
  - Don't overload memory.txt (delete for fresh starts).
  - Cursor slows on o1-mini (switch to Claude 3.5 Sonnet for speed).
  - API costs: o1-preview premium; monitor usage.
- **Optimizations**:
  - Cursor: Minis free (o1-mini, GPT-4o-mini); 500 premium requests/month ($20 plan), then throttles (no cutoff).
  - Cancel Copilot ($10 savings); Cursor bundles Claude credits.

## Tools & Technologies
- **AI Platforms/Models**:
  - OpenAI: o1-preview, o1-mini, GPT-4o (API direct).
  - Anthropic: Claude 3.5 Sonnet (via Cursor).
- **Libraries/Frameworks**:
  - `openai` Python client.
  - `termcolor` (for colorful prints, demoed).
  - Trading mentions: `backtesting.py`, `pandas_ta` (ADX, ATR), `pandas`.
- **Development Tools**:
  - **Moon GPT**: Custom Python script (full code shared; ~100 lines; post in "Quan Elite").
  - **Cursor**: AI code editor ($20/month Pro; VS Code-compatible; models: o1-mini free, Sonnet/o1 premium).
  - Replaced: VS Code + GitHub Copilot + browser chats.
- **Data/APIs**: None specific; example uses generic data source for backtests.
- **Environments**: Terminal (macOS-like: Cmd+A delete); Cursor settings for keys/rules.

## Actionable Insights
1. **Build Moon GPT**:
   - Create `prompt.txt`, `response.txt`, `memory.txt`.
   - Add `OPENAI_API_KEY` to `dontshare.py`.
   - Code skeleton:
     ```python
     import os
     from openai import OpenAI
     client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
     # Read prompt + memory, call client.chat.completions.create(model="o1-preview", ...)
     # Append to memory/response.
     ```
   - Run: Edit prompt → `python moongpt.py` → Copy `response.txt`.
2. **Setup Cursor**:
   - Download cursor.sh.
   - Pro: $20/month (500 premium reqs).
   - Hotkeys: Cmd+K (edit), Cmd+L (chat), Cmd+Backslash (accept).
   - Test: Select code → Cmd+K → "Add termcolor blue background".
3. **Trading Example Prompt** (in `prompt.txt`):
   ```
   Create backtest using backtesting.py and pandas_ta for ADX/ATR on [data source].
   [Sticky: Code in one block, explain deeply.]
   ```
4. **Testing**:
   - Moon GPT: Verify memory (prompt recall prior backtest/Tic-Tac-Toe).
   - Cursor: Generate/run game.py; debug outputs.
   - Iterate: Rerun script/editor; delete memory for baselines.

## Important Notes & Warnings
- **Risks**: API costs scale with usage (o1 expensive); monitor OpenAI billing. No trading risks discussed (focus on dev tools).
- **Limitations**:
  - Moon GPT: Requires API key; no native UI (terminal-only).
  - Cursor: $20/month; throttles post-500 premiums (upgrade to $40 for 1000+); still exploring features.
  - AI not perfect (speaker: "Learn alongside"; o1 unproven long-term).
- **Edge Cases**:
  - New models (e.g., GPT-5/8/9): Swap in script (wasted days otherwise).
  - Long memory: Bloats tokens/costs; prune manually.
  - macOS-specific hotkeys (adapt for others).
- **Caveats**: Speaker customizing further (e.g., own chat system); no partnerships. Tools for quant dev efficiency, not live trading. Update on grammatical evolution breakthroughs later.