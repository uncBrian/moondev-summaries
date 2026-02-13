# Day 29 day 29    intro to genetic algos and grammatical evolution.en

*Summary generated from transcript*

---

# Day 29: Intro to Genetic Algorithms and Grammatical Evolution

## Overview
This video introduces **genetic algorithms (GAs)** and **grammatical evolution (GE)** for automated trading strategy discovery, drawing parallels to biological evolution (mating, mutation, reproduction). The speaker shares their ongoing experimentation, references a 6-hour YouTube video (to be posted in chat/Quant Elite) reading 4 rare papers on the topic, and walks through Python code for a hybrid GA/GE implementation. The goal is a "pipe dream" system that continuously evolves millions of strategies from any data/inputs (e.g., OHLCV, indicators, Forex + BTC cross-data), outperforming manual strategy hunting by quants like Jim Simons. Demos show 4 hybrid runs generating **100,000 strategies each** after 18 hours, outputting complex expressions like `sign(protected_exp(high))`, `protected_log(low)`, RSI on close exponents. Code is shared for replication; speaker invites community tweaks and live Q&A.

## Key Concepts & Technical Details
- **Genetic Algorithms (GAs)**: 
  - Optimize parameters of **existing strategies** (e.g., mate/mutate SMA/EMA/RSI/MACD variants).
  - Fitness-driven: Strategies "mate" (crossover), mutate, and compete via tournament selection; survivors based on backtest metrics.
- **Grammatical Evolution (GE)**: 
  - Deeper than GAs: Evolves **unlimited new strategies** purely from math operators (`+`, `-`, `*`, **protected `/`**) applied to terminals (inputs/indicators).
  - Strategies are mathematical expressions on data like OHLCV, liquidation, open interest (OI), or cross-asset (e.g., BTC + Forex → incomprehensible human strategies).
  - **Protected Operations** (to avoid errors like div-by-zero or overflow):
    - **Protected Divide**: `if denominator == 0: return 1 else: return numerator / denominator`.
    - **Protected Exponent**: Custom function (code-defined) to safeguard `exp()`.
  - **Primitive Set**: Defines grammar for evolution:
    | Category | Examples |
    |----------|----------|
    | **Operators** | `+`, `-`, `*`, `/` (protected), `protected_exp`, `protected_log`, `sign` |
    | **Terminals (Inputs)** | `open`, `high`, `low`, `close`, `volume` |
    | **Terminals (Indicators)** | SMA, EMA, RSI, MACD (add any via input level) |
  - **Fitness Function**: 
    - Backtests each evolved strategy using `backtesting.py`.
    - Returns metrics: **return %**, **Sharpe ratio**, **Sortino ratio**, **Calmar ratio**, **drawdown**, **# trades**.
    - Current default: **total return %** (highest return survivors); easily swap (e.g., low drawdown, high Sharpe).
  - **Evolution Process**:
    - Individuals: Tree-based expressions (genetic programming via DEAP toolbox).
    - Population: 300 individuals.
    - Generations: 40 (configurable; scales to 100+).
    - Operators: Tournament selection (size configurable), crossover, mutation.
    - Output: Up to 1M strategies (tested 3k–100k; speaker aims for 1M per run).
  - **Hybrid Approach**: Combines GA parameter optimization + GE expression evolution.
  - Example Outputs: `sign(protected_exp(high))`, `protected_log(low)`, `RSI(protected_exp(close))`.

No explicit formulas beyond protected ops; evolution is stochastic, biology-inspired (parents → offspring with mutations).

## Development Tips & Best Practices
- **Coding Tips**:
  - **Type code manually** (don't just copy-paste; aids understanding).
  - Screenshot/type from video; full code posted in **Quant Elite** (community resource).
  - Debug data mapping: Print column names post-renaming; feed errors + schema to AI (e.g., ChatGPT) for fixes.
  - Add indicators dynamically (e.g., ATR, ADX) to primitive set → rerun for 1M variants.
- **Best Practices**:
  - Start small: Test 3k strategies before 100k+ (18hr runtime on powerful local machine).
  - Customize **fitness metric** to goals (e.g., Sharpe > return if risk-averse).
  - Tweak hyperparameters: Population (300), generations (40), tournament size → experiment for "juice".
  - Data prep: Strip whitespace, `pd.to_numeric()`, drop NaNs → ensure clean OHLCV.
- **Common Pitfalls**:
  - AI confusion on column names (include schema in prompts).
  - Zero-division/overflow → always use protected ops.
  - Long runtimes: Use cloud if local < powerful rig.
- **Optimization**:
  - Scale to **Replicate.com** (GPUs, 2x speedup vs. local; easier than AWS).
  - Query GPT: "My specs vs. Replicate → where to run?"
  - Vision: Modular program → input any data/ideas → auto-1M strategies.

## Tools & Technologies
- **Libraries**:
  - **deep**: Core GA/GE library (add terminals, primitives; dive deeper for advanced features).
  - **deap**: `toolbox` for GP setup (primitives, individuals, population, operators).
  - **backtesting.py**: Strategy evaluation/backtesting (returns stats like return%, Sharpe).
  - **pandas**: Data loading/cleaning (e.g., `pd.read_csv()`, column mapping, `to_numeric()`, `dropna()`).
- **Platforms**:
  - **Replicate.com**: Cloud GPUs for scaling (recommended over AWS for ease).
- **Data Sources**:
  - Standard **OHLCV** (crypto/BTC example); extensible to Forex, futures, liquidation, OI, satellite data.
- **Environments**:
  - Local Python (speaker's powerful PC: 18hr/100k strategies).
  - YouTube video: 6hr paper readings (watch 1.5–2x speed).

## Actionable Insights
1. **Setup Data**: Load CSV → strip whitespace → map `{'DateTime': 'datetime', 'Open': 'open', ...}` → `pd.to_numeric()` on prices → drop NaNs → verify `df.dtypes`.
2. **Define Protected Ops**:
   ```python
   def protected_div(x, y): return 1 if y == 0 else x / y
   # Similar for protected_exp, protected_log
   ```
3. **Build Primitive Set**: Use `deap.gp.PrimitiveTree` + `toolbox` → add operators/terminals (OHLCV + SMA/EMA/RSI/MACD).
4. **Fitness Eval**: Integrate `backtesting.py` → `evaluate_strategy(tree, data)` → return `stats['Return [%]']` (or Sharpe, etc.).
5. **Evolve**:
   ```python
   toolbox = base.Toolbox()
   toolbox.register("expr", gp.genHalfAndHalf, pset=pset, min_=1, max_=3)
   toolbox.register("individual", tools.selTree, toolbox=toolbox)
   pop = toolbox.population(n=300)
   hof = tools.HallOfFame(1)
   pop, log = algorithms.eaSimple(pop, toolbox, cxpb=0.9, mutpb=0.1, ngen=40, halloffame=hof)
   ```
6. **Run**: `main(n_strategies=100000)` → generates/saves strategies.
7. **Test**: Backtest top outputs; add new terminals (e.g., ATR) → rerun.
8. **Scale**: Port to Replicate.com for 1M+ strategies.

## Important Notes & Warnings
- **Overfitting Risk**: First runs (400k strategies) likely **overfit to historical data**; validate OOS (out-of-sample), use multiple fitness (Sharpe/drawdown).
- **Compute Intensity**: 100k strategies = **18 hours local**; 1M impractical without cloud/GPU.
- **Limitations**: 
  - Early stage ("first hack edit"); speaker re-watching papers for depth.
  - Human-comprehensible? Outputs like `sign(protected_exp(high))` need breakdown.
  - No live trading yet; focus on discovery.
- **Edge Cases**: 
  - Bad data (NaNs, non-numeric) → crashes; always clean.
  - Zero/overflow → protected ops mitigate.
  - Cross-data (BTC+Forex) → powerful but untested/brain-melting.
- **Risks**: Evolved strategies unproven; **not financial advice**. Past performance ≠ future; quants manually post daily but automate for edge. Collaborate via Quant Elite/lives to avoid solo pitfalls.