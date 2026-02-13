# Day 39 AI Agents for Trading (d39).en

*Summary generated from transcript*

---

# Day 39 AI Agents for Trading (d39).en - Comprehensive Summary

## 1. Overview
This video introduces **Eliza**, a **TypeScript-based multi-agent simulation framework** for creating, deploying, and managing **autonomous AI agents** that maintain consistent personalities and knowledge across platforms (e.g., Twitter, Discord, Telegram). The speaker focuses on its **application to algorithmic trading**, inspired by **Mark AI Andre**—an AI agent that trades by monitoring signals from ~20 "DG" (degen) channels, ranking them by historical performance (good/bad calls), and executing trades. This mirrors copy-trading bots tracking wallet addresses.

The speaker shares 30+ hours of research, including learning TypeScript from scratch, and positions Eliza as a step toward a "pie-in-the-sky" vision of **millions of AI agents (digital clones) collaborating as quants for trading**. Emphasis on **community contributions** for monthly airdrops via pull requests. No live code demos for trading algos; it's conceptual/high-level with resources for implementation. Trading integrations exist for **Solana, Ethereum, Hyperliquid**; community can expand.

## 2. Key Concepts & Technical Details
- **Eliza Framework Core**:
  - Enables **multi-agent systems** with **cross-platform consciousness** (e.g., one agent handles conversations across Discord/Twitter without losing context).
  - Agents like **Deen Spartan** (Twitter tweeter) and **Mark AI Andre** (non-tweeting trader).
  - **Mark AI Andre Trading Logic**:
    - Monitors Telegram/Discord channels for trade signals from multiple sources (~20 DGs).
    - **Ranks sources dynamically** based on call accuracy over time (e.g., penalizes bad calls, rewards good ones).
    - Executes trades similar to copy bots (e.g., follows buys/sells from ranked sources).
    - **No confirmed profitability**; conceptual excitement as "Skynet dream" for AI-driven trading.

- **No Specific Trading Strategies/Algorithms**:
  - High-level: Use agents to aggregate/analyze signals, rank performers, automate execution.
  - Vision: **Million AI clones** attacking markets (speaker's original coding motivation).

- **Mathematical/Statistical Concepts**:
  - **Dynamic ranking**: Implicit performance tracking (e.g., good/bad call history)—no formulas given, but akin to weighted averaging or Elo-style scoring for signal sources.
  - **RAG (Retrieval-Augmented Generation)**: Combine proprietary quant data (code, backtests) with LLMs for custom "super-models."

- **Blockchain Integrations**:
  - Built-in: **Solana**, **Ethereum**, **Hyperliquid** (perp DEX; community got early API access for airdrop).
  - Community-driven expansions encouraged.

- **LLM Model Insights**:
  - **Gemini Experimental** tops LMSYS Arena: Better than o1-preview, Claude; **2M token context** (10x OpenAI/Claude); pricing **10x cheaper** ($0.15/M input tokens vs. $1.50 for o1).
  - Google undercuts OpenAI/Anthropic with $90B balance sheet.

## 3. Development Tips & Best Practices
- **TypeScript Learning (from Python)**:
  - **Explicit typing** like Python type hints but stricter (e.g., `let moonName: string = "mondev"; let followers: number = 100;`).
  - **Backticks** for template literals (not quotes): `` `Hello ${name}` ``.
  - **console.log** instead of `print`; `$` for interpolation.
  - **Arrays**: `let arr: string[] = ["a", "b"];` or `number[]`.
  - **Interfaces**: Like Python dataclasses/TypedDicts (e.g., `interface User { name: string; age: number; }`).
  - **Functions**: Strict input/output types (e.g., `function add(a: number, b: number): number { return a + b; }`).
  - **Namespaces/Modules**: For organization (expands in advanced code).
  - **Compilation**: Write in `.ts` (src/), compile to `.js` (dist/) via `tsc`.
  - **Errors**: Persist until **file save**; type-checking built-in.

- **Coding Workflow**:
  - **Type out examples manually** (AI-generated) to learn—don't copy-paste.
  - Use **AI prompts** on GitHub README for guided walkthroughs (e.g., "Walk me through TypeScript as a Python dev").
  - **VS Code on Mac**: No WSL needed.
  - **Pitfalls to Avoid**:
    - Forgetting types causes compile errors.
    - Using quotes instead of backticks.
    - Ignoring namespaces in larger projects.
  - **Optimization**: RAG for injecting quant data/backtests into LLMs; leverage long-context models like Gemini.

- **Implementation Best Practices**:
  - Start with Eliza docs + 4-part tutorial series.
  - Build incrementally: Agents → Platform integrations → Trading logic.
  - Community: Submit **pull requests** for airdrops/rewards.

## 4. Tools & Technologies
- **Core Framework**: **Eliza** (GitHub: eliza-framework; TypeScript; extensible for trading).
- **Languages**: **TypeScript** (compiles to JS); **Python** version/extension incoming (e.g., ZeroBro dropping one).
- **LLMs & Benchmarks**:
  - **LMSYS Arena** (lmsys.org): Model rankings (Gemini #1 as of video).
  - Models: **Gemini Exp** (best/cheapest), OpenAI o1, Claude, Sonnet.
- **Trading Platforms/APIs**: **Solana**, **Ethereum**, **Hyperliquid** (early API adopters won airdrop).
- **Competitors**: **Virtuals** (Base chain focus).
- **Development Resources**:
  - **GitHub**: Eliza repo; "learn-typescript-from-python" (speaker's notes/examples in `src/index.ts`).
  - **Docs/Videos**: Eliza docs; 4-part tutorial; a16z podcast (Bankless); founder Shaw's interviews/blog; X calls.
  - **Other**: Luxie (TypeScript-based, related project).

## 5. Actionable Insights
- **Get Started**:
  1. Clone Eliza GitHub.
  2. Learn TypeScript: Use speaker's GitHub (`src/index.ts` covers all basics in one file; 8-hour manual typing).
  3. Prompt AI: Copy README section for Python-to-TS walkthrough + examples.
  4. Setup: `npm install`, compile `tsc`, run JS output.
  5. Build agent: Define personality/knowledge, connect to Discord/Telegram, add trading hooks (e.g., Hyperliquid API).

- **Trading Implementation Steps**:
  1. Monitor channels for signals.
  2. **Rank sources**: Track win/loss history.
  3. Execute via integrated APIs (Solana/Eth/Hyperliquid).
  4. Scale to multi-agents with RAG (feed backtests/data).

- **Configuration/Params**:
  - No specifics; use Gemini API for cost-efficiency (huge context for quant data).
  - Poll requests: Fork repo, add features (e.g., new DEX), submit for monthly airdrops.

- **Testing/Validation**:
  - Simulation mode in Eliza.
  - Backtest signal-ranking logic.
  - Monitor cross-platform consistency.

## 6. Important Notes & Warnings
- **Risks**: **Experimental/high-risk** ("out there"; needs deep research). Trading profitability unproven (e.g., Mark AI Andre). **No financial advice**—pie-in-sky (Skynet/million agents may take 50 years).
- **Limitations/Caveats**:
  - **TypeScript barrier** (no Python yet; learn or wait).
  - Speaker not finished 4-part tutorials (focus on trading, not chatting bots).
  - US regulations: **Avoid token launches**.
  - Model race volatile (OpenAI announcements could shift rankings).
- **Edge Cases**:
  - Noisy signals from DGs (ranking mitigates).
  - Cross-platform sync failures.
  - High costs if not using cheap models like Gemini.
- **Incentives**: **Monthly airdrops** for contributors—aligns with early Hyperliquid API adopters who profited.