# How to code in 2024 for regular people [GkohKinSSxU].en

*Summary generated from transcript*

---

# Summary: "How to code in 2024 for regular people [GkohKinSSxU].en"

## Overview
This video is a **complete beginner-to-intermediate Python coding tutorial** (A-Z fundamentals) delivered as a live, hands-on demo in **Google Colab**. The creator (Mev, self-taught algo trader) motivates viewers with high entry-level coder salaries ($230k–$261k at companies like Stripe/Instacart) and emphasizes coding as an accessible skill ("like learning English"). Focus: Automate trading bots to remove emotion, trade 24/7. No prior experience needed—if you scroll social media, you can code. Covers core Python concepts via typing along, with heavy emphasis on **Googling as the #1 skill**. Ends with pandas for data (time series like stock prices). ~2 hours packed into "2 years of learning." Goal: Unlock high-paying jobs/careers anywhere with laptop + WiFi.

## Key Concepts & Technical Details
No full trading strategies/algos built; basics enable building bots (example: live BTC bot made 133% in 2 weeks). All code in Python.

### Core Syntax & Data Types
- **Comments** (ignore lines): `#` (single line), `"""triple quotes"""` or `'''` (multi-line), single quotes `''` (less reliable).
- **Print**: `print("Hello")` or `print(variable)`—displays output. Single/double quotes interchangeable for strings.
- **Variables** (storage boxes): `var = value`. Names: No starting number, use underscores (snake_case: `sentence_one`). Reassign: `var = new_value`.
  - **Strings** (sentences): `"text"` or `'text'`. Concat: `"a" + "b"` (must match types; convert int/float to str).
  - **Booleans**: `True`/`False`. E.g., `3 > 4` → `False`.
  - **Numbers**:
    | Type   | Description          | Example     |
    |--------|----------------------|-------------|
    | `int`  | Whole (no decimal)  | `5`, `type(5)` → `<class 'int'>` |
    | `float`| Decimal             | `5.5`, `type(5.5)` → `<class 'float'>` |
    - Convert: `int(5.5)` → `5` (rounds down).
- **Indexing/Slicing** (counting starts at **0**; negative backward: -1=last):
  - String/list: `word[0]` (first char/item), `word[1:5]` (slice 1 to 5), `word[:5]` (start to 5), `word[-5:]` (last 5).
- **Math Operators**:
  | Operator | Meaning     | Example      |
  |----------|-------------|--------------|
  | `+`      | Add        | `3.4 + 34`  |
  | `-`      | Subtract   | `34.4 - 34` |
  | `*`      | Multiply   | `34.4 * 34` |
  | `/`      | Divide     | `34.4 / 34` |
  | `**`     | Power      | `34 ** 3`   |
- **Data Structures**:
  - **Lists** (`[]`): Multiple items. `mylist = [56, "hey", 67.3]`. Access: `mylist[2]` or `mylist[-1]` (last).
  - **Dictionaries** (`{}`): Key-value. `mydict = {"name": "Moon", "age": 30}`. Access: `mydict["name"]`.
- **Conditionals** (if/elif/else; indent w/ tab/4 spaces):
  ```
  if num1 > num2:
      print("hey")
  elif num1 < num2:
      print("yo")
  else:
      print("moto")
  ```
  - **Comparison Operators**: `==` (equal), `!=` (not equal), `>`, `<`, `>=`, `<=`.
- **Loops**:
  - **While**: Runs until false. `hours = 2; while hours < 2.1: print("play"); hours += 0.01`.
  - **For**: Through iterable. `for y in mylist: print(y)` or `for x in range(10): print(x)` (0–9).
- **Functions**:
  ```
  def storage_unit(car="Toyota"):  # Default arg
      return ["Jordans", "Zelda"]  # Or print
  shoes = storage_unit("BMW")[0]  # Call, index return
  ```
  - Params: Required (no `=`) or default (`param="default"`). Pass: `func(arg)`.
- **Imports/Modules/Packages** (pre-built apps): `import math`; `from math import sqrt`. `import pandas as pd`.
- **Pandas** (data frames = Excel/Sheets):
  - `df = pd.read_csv("path.csv")`.
  - View: `df.head(50)`, `df.tail(20)`, `df[0:100]`, `df[-10:]`.
  - Columns: `df["Close"]`, `close_df = df["Close"]`.
  - Filter: `df40k = df[df["Close"] > 40000]`.
  - Specific value: `df3 = df.loc[df["Close"] == 398.29, "Date"].values[0]`.

## Development Tips & Best Practices
- **Type everything**: Follow along; rewatch w/ your own values.
- **Google/Stack Overflow**: "how to [thing] in Python". Copy errors verbatim + "Python".
- **Auto-complete**: Parens/quotes auto-pair; hover for types.
- **Keyboard Shortcuts** (Mac): Cmd + \ (comment block), Cmd + Shift + ← (select line).
- **Indentation**: Tab/4 spaces after `:` (if/for/def/while).
- **Persistence**: Stuck? Google. No memorization—professional "Googler".
- **Avoid Pitfalls**: Match types (str vs int/float); close parens/quotes; double `==` for compare (single `=` assigns); names no-start w/ number; snake_case.
- **Optimization**: Use functions to reuse code; lists/dicts for data storage; pandas for large data.
- **Read Docs**: Pandas/Python docs for depth (e.g., 10minpandas.com).

## Tools & Technologies
- **IDE**: **Google Colab** (free, browser-based; new notebook via google.com/collab).
- **Editor**: **Visual Studio Code** (free download; for production bots).
- **Libraries**:
  - `pandas as pd`: Data frames, CSV read, filter/slice.
  - `math`: Basic math.
- **Data Sources**: Yahoo Finance (download CSV: e.g., BTC-USD historical).
- **Other**: Discord (Algo Trade Camp), book *"Learn Python the Hard Way"*.

## Actionable Insights
1. **Setup**: Go to colab.research.google.com → New Notebook. Type/run code in cells (play ▶️).
2. **Practice Flow**:
   - Comments/print/vars → Numbers/booleans → Lists/dicts → If/loops → Functions → Pandas.
   - E.g., Download BTC CSV → `df = pd.read_csv(path)` → Filter `df[df.Close > 40000]`.
3. **Build Bot**: Use fundamentals + imports (e.g., trading APIs) for 24/7 algos.
4. **Test**: Print everything; use `type()`; head/tail for data validation.
5. **Params**: Defaults in funcs; range(11) for 0–10.
6. **Next**: Pandas video; VS Code setup; build project (e.g., trading strategy).

## Important Notes & Warnings
- **Risks**: Trading bots risky (emotion removed, but markets volatile; example bot +133% past 2w—no guarantees). **Not financial advice**.
- **Limitations**: Mobile coding limited (use laptop). Colab files delete on leave (save elsewhere). No advanced math needed.
- **Caveats**: Coding intimidating due to jargon (e.g., "concatenate", "positional argument")—just vocab. Errors common (syntax, types)—Google them. While loops can infinite-loop (crash tab).
- **Edge Cases**: Indexing out-of-bounds errors; type mismatches (e.g., str + int); indentation errors.
- **Motivation**: "Great equalizer"—unlocks global jobs regardless of background. Persistence > genius.