# Day 33 day 33    ML to predict best indicators in pandas ta and talib.en

*Summary generated from transcript*

---

# Video Summary: "Day 33: ML to Predict Best Indicators in pandas_ta and TA-Lib"

## 1. Overview
This video (Day 33 of a trading algorithm series) demonstrates using machine learning (ML) to evaluate the **predictive power of technical indicators** from **pandas_ta** (~130 indicators) and **TA-Lib** (~160 indicators), totaling ~300. The approach trains multiple regression models on 5-minute BTC OHLCV data to predict **future close prices**, but the **primary goal is feature importance ranking** of indicators rather than direct price prediction. Two main scripts test specific vs. all indicators; a third organizes results. Code is experimental ("version 0"), shared for extension, with emphasis on feature engineering over model choice. Runtime for full scan: ~12 hours on presenter's machine.

## 2. Key Concepts & Technical Details
- **Core Technique**: Use indicators as **features** to predict **next close price** (`close_future = df['close'].shift(-1)`). Train/test split (80/20). Evaluate with **MSE** (Mean Squared Error) and **R²** (coefficient of determination). Extract **feature importance** from tree-based models (RandomForestRegressor, XGBRegressor).
- **ML Models Tested** (5 regressors):
  | Model                  | Feature Importance Support | Notes |
  |------------------------|----------------------------|-------|
  | **LinearRegression**  | No                        | Baseline linear model. |
  | **RandomForestRegressor** | Yes (via `feature_importances_`) | Handles non-linearity; key for importance. |
  | **SVR** (Support Vector Regression) | No | Kernel-based. |
  | **MLPRegressor** (Multi-Layer Perceptron) | No | Neural network; default params. |
  | **XGBRegressor** (XGBoost) | Yes (via `feature_importances_`) | Gradient boosting; handles importance differently from RF. |
- **Data Preparation**:
  - Load OHLCV data (e.g., 5-min BTC CSV).
  - Compute indicators (e.g., RSI, ADX, CCI for quick tests).
  - Drop NaNs.
  - Features: Indicators + raw OHLCV.
  - Target: `close.shift(-1)`.
- **Indicator Discovery**:
  - Script enumerates all pandas_ta indicators via `panda_ta_indicators = pt.get_all_indicators()` (approx. method).
  - TA-Lib via `talib.get_functions()`.
  - Save to `results.json` for looping.
- **Full Loop Logic** (300+ indicators):
  - For each indicator: Compute it, prepare features/target, train 5 models, evaluate, save per-indicator results (MSE, R², importance if available).
- **Post-Processing**:
  - Aggregate CSVs by model.
  - Filter: Drop rows with **R² > 0.95** (suspected overfitting).
  - Sort/export top features per model.
- **No Custom Formulas**: Standard sklearn metrics (`mean_squared_error`, `r2_score`). Feature importance is model-specific (e.g., Gini for RF).

## 3. Development Tips & Best Practices
- **Coding Tips**:
  - Use **tqdm** for progress bars on long loops (e.g., `for name, model in tqdm(models.items())`).
  - Suppress warnings: `import warnings; warnings.filterwarnings('ignore')`.
  - Hardcode paths initially; make dynamic later (e.g., via `os.path`).
  - Debug with **prints** everywhere (e.g., model scores, feature shapes).
  - Save incrementally: Models (`joblib.dump`), metrics/importance to CSVs/JSONs to resume if crashed.
- **Best Practices**:
  - **Feature Engineering First**: Quote Stanford ML course—models are commoditized; engineer features (indicators) well.
  - Test small (6 indicators) before full 300+ run.
  - Use **80/20 train/test split** (`train_test_split(test_size=0.2)`).
  - Plot importance optionally: Bar charts via matplotlib/seaborn.
  - Customize: Swap data/symbols; add models (e.g., via Stanford course ideas).
- **Common Pitfalls**:
  - NaNs from indicators: Always `df.dropna()`.
  - Overfitting: High R² (0.99) on indicators = suspicious; filter >0.95.
  - Paths: Update all file paths (data, results).
  - Runtime: Full loop ~12+ hours; scale data or subsample.
- **Optimization**:
  - Parallelize loops if possible (not implemented).
  - Subsample data for prototyping.
  - Incremental saves prevent data loss.

## 4. Tools & Technologies
- **Libraries**:
  | Category | Tools |
  |----------|-------|
  | **Indicators** | `pandas_ta` (130+), `TA-Lib` (160+) |
  | **ML** | `sklearn` (LinearRegression, RandomForestRegressor, SVR, MLPRegressor), `xgboost` (XGBRegressor) |
  | **Data/ML Utils** | `pandas`, `numpy`, `joblib` (model save), `tqdm` (progress), `json`, `warnings`, `sklearn.metrics` (MSE, R²), `sklearn.model_selection` (train_test_split) |
  | **Plotting (Optional)** | `matplotlib`/`seaborn` for importance bars |
- **Data Sources**: Custom 5-min BTC OHLCV CSV (user-provided; e.g., from exchange APIs like Binance).
- **Environment**: Python (Jupyter/IDE); folder structure: root + `/results/` for JSON/CSVs.
- **Resources Referenced**: Stanford free YouTube ML course (emphasizes feature engineering); Harvard/Stanford online classes.

## 5. Actionable Insights
1. **Setup**:
   - Create `/results/` folder.
   - Run `list_all_indicators.py`: Imports pandas_ta/TA-Lib → `get_all_indicators()`/`get_functions()` → Save `results.json`.
2. **Quick Test (6 Indicators)**: `predict_best_indicators.py`
   - Edit `INDICATORS_PANDAS_TA = ['RSI', 'ADX', 'CCI', ...]` (customize).
   - Set data path, results path.
   - Run: Computes indicators → 80/20 split → Train 5 models → Predict → MSE/R² → Feature importance → Save CSVs/models → Optional plot.
3. **Full Scan**: `loops_all_indicators.py`
   - Load `results.json`.
   - Loop all indicators (TA-Lib + pandas_ta).
   - Same ML pipeline per indicator → Incremental CSV saves (`feature_importance_*.csv`).
4. **Organize Results**: `top_indies.py`
   - Load aggregated CSVs.
   - Split by model (e.g., MLP, RF).
   - Filter R² < 0.95.
   - Sort/export top features per model to separate CSVs/folders.
5. **Customization**:
   - Change data: `df = pd.read_csv('your_5min_btc.csv')`.
   - Params: Default ML params; tune via GridSearchCV.
   - Test: `if __name__ == '__main__': main()`.
6. **Validation**: Compare MSE/R² across models/indicators; inspect top features (e.g., RF/XGB importances).

## 6. Important Notes & Warnings
- **Risks**: **Not for live trading**. ML on price prediction is "low-hanging fruit"—if it worked perfectly, markets would adjust. Use for **indicator selection** only.
- **Limitations/Caveats**:
  - **Experimental Code**: "Version 0"; not polished. Results data-dependent (different data → different rankings).
  - High R² (>0.95, e.g., 0.99) = **likely overfitting**; auto-filtered but verify.
  - **Runtime**: 12+ hours for full loop; depends on hardware/data size.
  - Feature importance varies by model (only RF/XGB native; others approximated or none).
  - Assumes clean OHLCV; no lookahead bias handled explicitly.
- **Edge Cases**:
  - Indicators with many NaNs (e.g., long-period) → Short data.
  - Single-asset (BTC 5-min); generalize to stocks/forex/multi-timeframes.
  - No cross-validation (simple train/test); add for robustness.
- **Philosophy**: Explore 300+ indicators to spark ideas; combine with evolutionary algos (from prior videos). Share results in community for iteration.