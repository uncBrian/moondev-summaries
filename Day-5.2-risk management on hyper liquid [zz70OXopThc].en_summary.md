# d5 risk management on hyper liquid [zz70OXopThc].en

*Summary generated from transcript*

---

# Summary: "d5 risk management on hyper liquid [zz70OXopThc].en"

## 1. Overview
This video (Day 5 of an algo trading bootcamp) focuses on implementing **risk management tools** for **Hyperliquid**, a decentralized perpetual futures exchange (safer alternative to CEXs like FTX due to quick fund withdrawal). It demonstrates direct integration with Hyperliquid's Python SDK (not CCXT, though CCXT portability is emphasized for switching exchanges). Core builds: `get_position()` to fetch position details, `pnl_close()` for automated take-profit/stop-loss via limit orders, and `kill_switch()` for forceful position closure. Additional risk checks (e.g., max positions, account minimum). Emphasizes modularity via `nice_funcs.py`, emotional discipline (algos don't override stops), and integration into future bots (Bollinger Bands, Supply/Demand Zones, VWAP on Hyperliquid + CCXT bots).

## 2. Key Concepts & Technical Details
### Trading Strategies & Risk Techniques
- **PnL Monitoring & Auto-Closure**: Continuously checks **PnL % (returnRoE * 100)**. Closes via limit orders (not market) on **target profit** (e.g., +5%) or **max loss** (e.g., -5%). Uses `kill_switch()` for elegant closure.
- **Kill Switch**: Force-closes specific symbol position:
  - Loop: `while in_position`: Cancel all orders → Get L2 bid/ask → `position_size = abs(size)` → If long: sell limit at **ask** (reduceOnly=True); if short: buy limit at **bid** (reduceOnly=True). Sleep → Recheck position.
- **Additional Risk Controls**:
  - **Max Positions**: E.g., if >1 position, kill all (prevents over-exposure).
  - **Account Minimum**: If `account_value < minimum` (e.g., $7 on $10 account), kill position.
- **Position Fetching**: `get_position()` queries user state, filters by symbol, extracts: `in_position`, `size` (float), `position_symbol`, `entry_px`, `pnl_perc` (float(position['returnRoE']) * 100), `long` (True/False/None).

### Mathematical/Statistical Concepts & Formulas
- **PnL %**: `pnl_perc = float(position['returnRoE']) * 100` (Hyperliquid's equity return metric).
- **Position Direction**: `if size > 0: long=True; elif size < 0: long=False; else: None`.
- **Size Normalization**: Custom `get_sz()` for Hyperliquid's weird decimals (e.g., formats size to exchange precision).
- No advanced stats here; focuses on threshold-based rules (e.g., `if pnl_perc > target` or `pnl_perc <= max_loss`).

### Code Implementations
```python
# Core Structure (pseudocode-like)
def get_position(symbol, account):
    user_state = info.user_state(account.address)
    print(f"Account value: {user_state['marginSummary']['accountValue']}")
    positions = []
    for pos in user_state['assetPositions']:
        if pos['position']['coin'] == symbol and float(pos['position']['szi']) != 0:
            positions.append(pos)
            in_position = True
            size = float(pos['position']['sz'])
            position_symbol = pos['position']['coin']
            entry_px = float(pos['position']['entryPx'])
            pnl_perc = float(pos['position']['returnRoE']) * 100
            print(f"PnL %: {pnl_perc}")
            break
    else:
        in_position, size, position_symbol, entry_px, pnl_perc = False, 0, None, 0, 0
    if size > 0: long = True
    elif size < 0: long = False
    else: long = None
    return in_position, size, position_symbol, entry_px, pnl_perc, long

def pnl_close(symbol, target, max_loss, account):
    print("Entering PnL close")
    in_position, size, position_symbol, entry_px, pnl_perc, long = get_position(symbol, account)
    print(f"Position: size={size}, symbol={position_symbol}, entry={entry_px}, PnL%={pnl_perc}, long={long}")
    if pnl_perc > target:
        print(f"PnL gain {pnl_perc} > target {target}. Closing as win.")
        kill_switch(symbol, account)
    elif pnl_perc <= max_loss:
        print(f"PnL loss {pnl_perc} <= max_loss {max_loss}. Closing as loss.")
        kill_switch(symbol, account)
    else:
        print("Not closing (no target/max loss hit)")
    print("Finished PnL close")

def kill_switch(symbol, account):
    while True:
        pnl_pos = get_position(symbol, account)  # Recheck
        in_position, size, *_ = pnl_pos
        if not in_position: 
            print("Position successfully closed")
            break
        cancel_all_orders(account)
        bid_ask_l2 = ask_bid(symbol)  # L2 data
        position_size = abs(size)
        if pnl_pos[5]:  # long
            limit_order(symbol, is_buy=False, sz=position_size, limit_px=bid_ask_l2['ask'], reduce_only=True)
            print("Kill switch sell submitted")
        else:
            limit_order(symbol, is_buy=True, sz=position_size, limit_px=bid_ask_l2['bid'], reduce_only=True)
            print("Kill switch buy submitted")
        time.sleep(1)  # Pause for order fill
```
- **Supporting Functions**:
  - `limit_order(symbol, is_buy, sz, limit_px, reduce_only)`: Uses `get_sz(symbol)` for precision, submits via `exchange.order()`.
  - `cancel_all_orders(account)`: `open_orders = exchange.all_orders(account=account.address); for order in open_orders: exchange.cancel(order['id'])`.
  - `account_balance(account)`: `user_state = info.user_state(account.address); return float(user_state['marginSummary']['accountValue'])`.
  - `ask_bid(symbol)`: Fetches L2 book for bid/ask.

## 3. Development Tips & Best Practices
- **Modularity**: Move functions to `nice_funcs.py`, import as `import nice_funcs as n` → Use `n.get_position()`, `n.kill_switch()`. Keeps main script clean.
- **Indentation Trick**: **Cmd + [ / ]** (Mac) to shift code blocks left/right (fixes common formatting errors).
- **Error Handling**: Always re-fetch position in loops; spell-check API fields (e.g., `returnRoE`, `marginSummary.accountValue`).
- **Testing**: Print everything (account value, PnL, positions). Run standalone before bot integration. Pause video to type code manually.
- **Common Pitfalls**:
  - Indentation/size reference errors (e.g., define `size` before `if size > 0`).
  - Hyperliquid decimals: Use `get_sz()` helper.
  - No `reduce_only=True` → Opens opposite position instead of closing.
- **Optimization**: Copy-paste tested helpers (limit_order, get_sz); repetition builds muscle memory.

## 4. Tools & Technologies
- **Core Libraries**:
  - **Hyperliquid SDK**: `hyperliquid.info` (user_state), `hyperliquid.exchange` (order/cancel), `hyperliquid.utils.constants`.
  - `eth_account` (LocalAccount from private key).
  - `ccxt` (mentioned for portability; lists 100+ exchanges like Binance/Kraken).
- **Data/APIs**: Hyperliquid REST/WebSocket (user_state for positions/balance, L2 for bid/ask).
- **Other**: `pandas as pd`, `datetime`, `schedule`, `requests`, `json`, `time`. Secrets in `dont_share.py` (import as `d`, use `d.private_key`).
- **Env**: Python (VSCode implied); no backtesting here (future videos).

## 5. Actionable Insights
- **Setup**:
  1. `secret_key = d.private_key` (from dont_share).
  2. `account = LocalAccount.from_key(secret_key)`.
  3. Params: `max_loss=0.05`, `target=0.05` (customize), `account_minimum=7`, `size=10`, `symbol='BTC'`.
- **Run PnL Close**: `n.pnl_close(symbol, target=0.05, max_loss=-0.05, account=account)`.
- **Integration Steps**:
  1. Build `get_position`, `account_balance`, `cancel_all_orders`, `ask_bid`, `get_sz`, `limit_order`.
  2. Build `kill_switch`.
  3. Wrap in `pnl_close`.
  4. Add to bot loop: e.g., `schedule.every(60).seconds.do(pnl_close, ...)` or call per trade.
  5. Risk Add-ons: `if len(user_state['assetPositions']) > 1: n.kill_switch(symbol, account)`; `if account_balance(account) < account_minimum: n.kill_switch(symbol, account)`.
- **Testing**: Print position details; simulate with small size; verify closures via Hyperliquid dashboard.

## 6. Important Notes & Warnings
- **Risks**: **CEX collapse** (FTX example) → Prefer DEXs like Hyperliquid for self-custody. **Emotional overrides** common in manual trading; algos enforce discipline.
- **Limitations**: Hyperliquid-specific (decimals, API fields); adapt for CCXT. No slippage protection (uses limit at bid/ask). Assumes single position/symbol.
- **Edge Cases**:
  - Zero/no position: `szi == 0` → `in_position=False`.
  - Partial fills: Loop + sleep handles.
  - Multiple positions: Check `len(assetPositions)`.
  - Low balance: Enforce `account_minimum`.
- **Caveats**: Video fast/typos (remade due to pause); type manually. Not production-ready (add retries, logging). **Backtest first** (RBI system: Research/Backtest → Implement). Bootcamp repetition; use AI for stuck points (analogies + 5 code examples).