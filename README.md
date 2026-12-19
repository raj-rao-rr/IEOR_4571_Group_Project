# IEOR_4571_Group_Project
We examine the efficacy of quantitative trading strategies in capturing market trends and identifying potential price reversals. By evaluating their historical performance against conventional passive investment approaches, we seek to determine whether systematic trading signals can meaningfully improve investment outcomes on both an absolute and risk-adjusted basis.

## 1. Data
The paper leverages daily prices for the iShares’s iBoxx $ Investment Grade Corporate Bond ETF (LQD). The ETF is among the largest and most liquid, providing diversified exposure to USD denominated investment-grade corporate bonds. Launched in July 2002, the fund manages approximately $33 billion in assets as of November 2026, ranking third among passive U.S.-listed corporate bond ETFs by assets under management.

## 2. Methodologies
In our analysis, trading signals are constructed using price information available at time T, with the corresponding positional returns realized at T+1, with positions struck at the closing price at  T. This temporal separation mitigates look-ahead bias and ensures that investment decisions are conditioned solely on information available to market participants at the time of signal formation. For analytical tractability, we abstract from transaction costs, motivated by LQD’s high degree of liquidity and relatively tight bid–ask spreads. We assume that the associated trading costs are negligible relative to the magnitude of strategy returns. 

### 2.1. Moving Average Strategy
- INSTRUCTIONS
  - Notebook: `code/strategy_moving_average.ipynb`. Run all cells from `code/` or the repo root. It reads `data/LQD_Price_Volume.csv`, and downloads it through `sandbox.py` if the file is missing or `REFRESH_DATA = True`.
  - Settings are chosen on the training period (2004-01-01 to 2017-12-31) only. The test period (2018-01-01 to 2026-11-18, the same fixed end as the momentum notebook) is used only to evaluate them; 2003 is used only to warm up the moving averages.
  - Outputs go to `outputs/moving_avg_strategy/`: results, selected settings, drawdown series, cost sensitivity, trade statistics, permutation test, calendar-year returns and charts. The full parameter grids go to `temp/moving_avg_strategy/`.
- **SIGNAL**
  - `P_t` = daily LQD close, adjusted for distributions (total return). `r_t = P_t / P_(t-1) - 1`.
  - Moving averages of the price over `n` days: simple, `SMA_n(t) = mean(P_(t-n+1), ..., P_t)`, or exponential, `EMA_n(t) = a * P_t + (1 - a) * EMA_n(t-1)` with `a = 2 / (n + 1)`.
  - Signal at the close of day `t`: `s_t = +1` if `MA_fast(t) > MA_slow(t)`. If it is below, `s_t = -1` (long/short) or `s_t = 0` (long/flat, cash earning 0%).
  - The position is held from `t+1`: `R_t = s_(t-1) * r_t - c * |s_(t-1) - s_(t-2)|`. `c = 0`: no transaction costs, as for all strategies (LQD is very liquid). `ma_cost_sensitivity.csv` shows the results with 1-20 bp.
  - Grid: fast window 5-50 (step 5), slow window 20-250 (step 10), fast < slow, SMA and EMA, long/short and long/flat (896 settings). For each mode, the chosen setting has the highest training Sharpe averaged over its 3x3 neighbourhood of windows. Selected: 5/90 EMA for both modes.
  - Metrics: `CAGR = V_end^(365.25 / D) - 1`, where `V_end` is the growth of 1 over every day of the period (first day included) and `D` the calendar days from the close before the period's first day to its last day (same as `sandbox.PortfolioEngine`). `Vol = std(R_t) * sqrt(252)`. `Sharpe = CAGR / Vol` (risk-free rate 0). Max drawdown is the largest fall from the running peak.
- **RESULT**
  - 5/90 EMA long/flat reduced risk but did not beat buy & hold out of sample. In 2018-2026, Sharpe was 0.02 vs 0.20, volatility 5.6% vs 9.1% and max drawdown -17.4% vs -25.0%. In 2022 it returned -4.2% vs -17.9%.
  - A permutation test finds timing skill in the training period but not in the test period. The long/short versions lost money out of sample.

### 2.2. Relative Strength Index (RSI) Strategy
- INSTRUCTIONS
  - Run all cells in `code/strategy_rsi.ipynb` (from the repo root or from `code/`). It reads `data/LQD_Price_Volume.csv`, grid-searches 27 configurations (RSI window N ∈ {7, 14, 21}, thresholds (L, H) ∈ {(25, 75), (30, 70), (35, 65)}, and three rule types: long/short, long only, long by default) on January 2004 – December 2017, then tests the configuration with the best training Sharpe once on January 2018 – November 2026 (the same windows as the other strategies). Tables and figures are written to `outputs/rsi_strategy/` and `temp/rsi_strategy/`; runtime is under a minute.
  - The selected rule is also run in the RSI section of `summary_analysis.ipynb`.
- **SIGNAL**
  - RSI_t = 100 − 100 / (1 + Ū_t / D̄_t), where Ū_t and D̄_t are Wilder-smoothed (α = 1/N) average daily gains and losses, with N = 21.
  - Long by default: s_t = 0 (cash) if RSI_t > 70; s_t = 1 (long) if RSI_t ≤ 50; otherwise s_t = s_{t−1}. No short positions. The signal set at the close of day t is applied to the return of day t+1.

### 2.3. Short-Term Momentum Strategy
- INSTRUCTIONS
  - TBD
- **SIGNAL**
  - TBD

## 3. Code Structure
Each strategy is implemented independently within a modular research framework, with results consolidated within a central  analytical notebook for cross-strategy evaluation and performance comparison.

```text
IEOR_4571_Group_Project/
│
├── README.md
├── summary_analysis.ipynb
│
├── code/
│   ├── sandbox.py
│   ├── strategy_momentum.ipynb
│   ├── strategy_moving_average.ipynb
│   └── strategy_rsi.ipynb
│
├── data/
│   └── LQD_Price_Volume.csv
│
├── outputs/
│   ├── momentum_strategy/
│   ├── moving_avg_strategy/
│   └── rsi_strategy/
│
└── temp/
    ├── momentum_strategy/
    ├── moving_avg_strategy/
    └── rsi_strategy/
```

### 3.1. Strategy Implementation

**`summary_analysis.ipynb`**: Serves as the primary entry point for reviewing the project's methodology. The notebook provides a consolidated view of the underlying dataset and individual trading strategies, facilitating a comparative assessment of strategy performance.

The `code/` directory contains the implementation of the individual quantitative trading strategies alongside supporting Python functionality.

| File | Description |
| :--- | :--- |
| `sandbox.py` | Supporting Python functions and reusable analytical utilities. |
| `strategy_momentum.ipynb` | Implementation and backtesting of the momentum-based trading strategy. |
| `strategy_moving_average.ipynb` | Implementation and backtesting of the moving-average-based trading strategy. |
| `strategy_rsi.ipynb` | Implementation and backtesting of the Relative Strength Index (RSI) trading strategy. |

Each strategy notebook is structured to support independent analysis and experimentation.

### 3.2 Source Data

The `data/` directory serves as the centralized repository  for the underlying input data.

- `LQD_Price_Volume.csv`: Historical price and trading volume observations for LQD.

Maintaining a common underlying dataset ensures consistency across individual strategy implementations and facilitates comparability of empirical results.

### 3.3. Analytical Outputs

The `outputs/` directory contains final analytical artifacts generated by the individual strategy notebooks. Outputs are segregated by strategy to facilitate independent evaluation and subsequent aggregation within the primary runbook.

### 3.4. Intermediate Computations

The `temp/` directory contains intermediate data and computational artifacts generated throughout the research process. This directory is intended to separate temporary computations from final analytical deliverables.

### Execution Guide

To reproduce the underlying analysis:

1. Ensure the source dataset is available within `data/`.
2. Execute the individual strategy notebooks within `code/`.
3. Verify that the corresponding analytical outputs have been generated within `outputs/`.
4. Execute `summary_analysis.ipynb` from the root directory to review the consolidated results.

## Collaborators
- Dionissios Kakissis, Rajesh Rao, Aarogya Rijal, Kamala Tamizhini Venkatesan
