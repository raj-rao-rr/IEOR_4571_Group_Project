# IEOR_4571_Group_Project
We examine the efficacy of quantitative trading strategies in capturing market trends and identifying potential price reversals. By evaluating their historical performance against conventional passive investment approaches, we seek to determine whether systematic trading signals can meaningfully improve investment outcomes on both an absolute and risk-adjusted basis.

## 1. Data
The paper leverages daily prices for the iShares’s iBoxx $ Investment Grade Corporate Bond ETF (LQD). The ETF is among the largest and most liquid, providing diversified exposure to USD denominated investment-grade corporate bonds. Launched in July 2002, the fund manages approximately $33 billion in assets as of November 2026, ranking third among passive U.S.-listed corporate bond ETFs by assets under management.

## 2. Methodologies
In our analysis, trading signals are constructed using price information available at time T, with the corresponding positional returns realized at T+1, with positions struck at the closing price at  T. This temporal separation mitigates look-ahead bias and ensures that investment decisions are conditioned solely on information available to market participants at the time of signal formation. For analytical tractability, we abstract from transaction costs, motivated by LQD’s high degree of liquidity and relatively tight bid–ask spreads. We assume that the associated trading costs are negligible relative to the magnitude of strategy returns. 

### 2.1. Moving Average Strategy
- INSTRUCTIONS
  - See `strategy_moving_average.ipynb` for full details on local strategy run-book.
- **CONCEPT**
  - The moving-average strategy is trend-following, holding LQD while a short-horizon (fast) average of prices sits above a long-horizon (slow) average, on the premise that technical signals can persist due to market inefficiency and dislocations between investor returns horizons can create opportunities to exploit mismatches (Brock, Lakonishok & LeBaron, 1992).

### 2.2. Relative Strength Index (RSI) Strategy
- INSTRUCTIONS
  - See `strategy_rsi.ipynb` for full details on local strategy run-book.
- **CONCEPT**
  - The RSI strategy is a mean-reversion strategy which assumes that LQD trades around a “fair value”, and that a rapid move away from it tends to reverse: a fast advance ("overbought") is a signal to sell, and a fast decline ("oversold") a signal to buy (Wilder, 1978).

### 2.3. Short-Term Momentum Strategy
- INSTRUCTIONS
  - See `strategy_momentum.ipynb` for full details on local strategy run-book.
- **CONCEPT**
  - The momentum strategy assumes that a short-term price move in LQD continues its current trajectory and is analogous to the moving average strategy, albeit with short-horizons. The idea follows the time-series momentum evidence of Moskowitz, Ooi & Pedersen (2012), who find that an asset’s own recent return predicts its next return across asset classes including bonds, and the trading-range break-out rules. 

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
