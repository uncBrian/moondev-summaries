# Day 48 day 48    ez bot for solana.en

*Summary generated from transcript*

---

# Summary: "Day 48: EZ Bot for Solana"

## 1. Overview
This video introduces **easy.py**, a beginner-friendly algorithmic trading bot for **Solana tokens** (e.g., meme coins). It automates patient **dollar-cost averaging (DCA)-style entries and exits** to avoid buying at peaks or selling in panic. The bot targets **demand zones** (support areas with lower wicks where "banks buy") for buys and **supply zones** (resistance areas with upper wicks) for sells. It supports gradual position building/closing over time (e.g., small orders every 10 minutes) and retries failed transactions. Designed for semi-automated use—even manual traders can run it for better entries/exits. Assumes Solana/meme coin revival; code is from "Mundev trading bots" GitHub (Solana section, accessible in "quantite").

## 2. Key Concepts & Technical Details
- **Trading Strategies**:
  - **DCA Entries/Exits**: Build/reduce positions gradually (e.g., $50 orders every 10 min to reach $10K total) for better average prices vs. lump-sum buys (e.g., 50% pullback example: $1M buy → could buy $1.5M worth post-dip).
  - **Zone-Based Trading**:
    - **Demand Zone**: Areas under resistance with lower wicks (buy signals).
    - **Supply Zone**: Areas above support with upper wicks (sell signals).
    - Bot checks if current price is **within zone** before acting.
  - **Actions** (user-selected integer input):
    | Action | Description |
    |--------|-------------|
    | **0** | **Chunk close**: Gradually sell full position (market sells in pieces over time). |
    | **1** | **Time-based buy**: DCA buy to target USD size (e.g., loop orders every `sleep_between_orders` sec). Stops when position filled. |
    | **2** | **Demand zone buy**: Only buy if price in demand zone; uses `orders_per_open` retries. |
    | **3** | **Supply zone close**: Chunk sell only if price in supply zone. |

- **Algorithms & Implementations**:
  - **Main Loop Logic** (in `easy.py`):
    - Fetch `token_price` and `get_position`.
    - For buys: `for i in range(orders_per_open): market_buy(order_size); sleep(sleep_between_orders)`.
    - For sells: `chunk_kill` (repeated market sells until position ≈0).
    - Position check: Compares current USD value vs. `total_usd_size`.
  - **Supply/Demand Zones Calculation** (`supply_demand_zones` function):
    - Fetches OHLCV data via `get_data` (Birdeye API).
    - Analyzes historical data (`supply_demand_days_back` days, specified `timeframe` e.g., "15m", "4h").
    - Identifies zones from wicks (demand: low-wick supports; supply: high-wick resistances).
    - **Config Impact**: Shorter timeframe (15m) → tighter zones; longer (4h) → broader zones. Changes "drastically."
  - **Transaction Handling**:
    - Market buys/sells (no limits).
    - Retries: `orders_per_open` (default 2; increase to 4 in competitive markets—assumes 25% success rate).
    - **Chunk Kill**: Iterative market sells (uses `get_decimals` for token amounts).

- **No Explicit Math/Stats**:
  - Zones are heuristic (wick-based); no formulas shown (e.g., no pivot points, volume profiles).
  - Position sizing: `order_size = total_usd_size / num_orders` (implicit).

## 3. Development Tips & Best Practices
- **Coding Tips**:
  - Modularize in `nice_funks.py`: Separate functions (e.g., `market_buy`, `market_sell`, `chunk_kill`) for reuse.
  - Use loops for retries/DCA: `for _ in range(orders_per_open): ... sleep(...)`.
  - Always refetch `token_price`/`get_position` in loops for real-time accuracy.
  - Handle Solana failures: Higher `orders_per_open` compensates for tx drops.

- **Best Practices**:
  - **Patient Execution**: Time-based spacing beats lump-sum (e.g., 1/10 manual trades lucky).
  - **Semi-Auto Friendly**: Run on-demand (input contract address/action); no full automation required.
  - **Config Tuning**: Test zone `days_back`/`timeframe`—visualize charts to validate.
  - **Priority Fees**: Scale dynamically (200k micro-lamports ≈ $0.0035; adjust for congestion).

- **Common Pitfalls**:
  - Impulsive trading: Bot enforces patience.
  - Zone Misconfig: Wrong timeframe/days → invalid zones (e.g., 15m vs. 4h).
  - Tx Failures: Solana congestion—bump retries/fees.
  - Overbuying: Bot stops at `total_usd_size`.

- **Optimizations**:
  - Increase `orders_per_open` for competition.
  - Reuse `fetch_wallet_holdings` for any Solana position checks.

## 4. Tools & Technologies
- **Libraries/Frameworks**:
  - Python (core).
  - Pandas: DataFrames for OHLCV in `get_data`.
  - Custom: `nice_funks.py` (import as `nice`).

- **APIs/Data Sources**:
  - **Birdeye API**: `token_price` (current), `get_data` (OHLCV: open/high/low/close/volume).
  - Solana RPC: Implicit for tx (buys/sells, decimals, wallet holdings).

- **Development Environment**:
  - GitHub: "Mundev trading bots" > Solana section (in "quantite" community).
  - Run: `python easy.py` → CLI prompts (contract address, action 0-3).

- **Key Functions** (from `nice_funks.py`):
  | Function | Purpose |
  |----------|---------|
  | `token_price(token)` | Birdeye current price. |
  | `get_position(wallet, token)` | USD value of token in wallet. |
  | `fetch_wallet_holdings(wallet)` | All token balances. |
  | `market_buy(token, usd_amount)` | Market buy (2 parts: calc tokens, execute). |
  | `market_sell(token, usd_amount)` | Market sell. |
  | `chunk_kill(token)` | Iterative sells to zero position. |
  | `get_decimals(token)` | Token decimals for amounts. |
  | `get_data(token, timeframe, days_back)` | OHLCV DataFrame. |
  | `supply_demand_zones(data)` | Computes zones (reusable indicator). |

## 5. Actionable Insights
- **Setup Steps**:
  1. Clone GitHub repo (Mundev > Solana).
  2. Config vars: `supply_demand_days_back`, `timeframe` ("15m"), `sleep_between_orders` (600s=10min), `total_usd_size` ($5k-$10k), `orders_per_open` (2-4), `priority_fee` (200000).
  3. Input: Contract address, action (0-3).
  4. Run: Bot loops/sleeps automatically.

- **Example Config**:
  ```
  total_usd_size = 10000
  order_size = 50  # Per chunk
  sleep_between_orders = 600  # 10min
  orders_per_open = 2
  ```
  → Builds $10k position in ~20 chunks.

- **Testing**:
  - Dry-run: Monitor prints (price, position, zone checks).
  - Backtest zones: Plot `supply_demand_zones` on charts.
  - Validate: Small sizes; check wallet post-run.

## 6. Important Notes & Warnings
- **Risks**:
  - **High Volatility**: Meme coins swing 50-70%; bot mitigates but doesn't eliminate.
  - **Solana Congestion**: Tx may fail (use retries/fees); not guaranteed fills.
  - **No Guarantees**: Zones heuristic—not foolproof (tune per token/timeframe).
  - **Capital Loss**: Example: Buy at peak → 50% drawdown halves buying power.

- **Limitations/Caveats**:
  - Beginner-focused: No advanced risk mgmt (e.g., stops, leverage).
  - Birdeye-dependent: API downtime/rate limits.
  - Timeframe Sensitivity: Zones "change drastically" (test visually).
  - Manual Input: Not HFT; for swing/DCA.

- **Edge Cases**:
  - Zero position: Buys proceed; sells skip.
  - Zone Miss: No action (patient wait).
  - Competition: Bump retries/fees if "more competitive."
  - Holidays/Weekends: Low vol → wider zones?