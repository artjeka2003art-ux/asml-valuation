
# ASML Valuation | Monte Carlo Simulation

Probabilistic fundamental valuation of ASML Holding N.V. using stochastic discounted cash flow modeling.

Academic project for the International Asset Valuation course at MGIMO University, 2026.

## Methodology

- Discounted Cash Flow (FCFF)
- 100,000 Monte Carlo simulations
- Triangular probability distributions
- Gaussian copula for dependent variables
- Spearman rank correlation analysis
- Numerical convergence analysis

## Model Parameters

| Parameter | Minimum | Mode | Maximum |
|---|---:|---:|---:|
| Revenue growth | 2% | 8% | 14% |
| Operating margin | 30% | 39% | 45% |
| WACC | 7% | 9% | 12% |
| Terminal growth | 1.5% | 2.5% | 3.5% |

## Valuation Results

| Metric | Value |
|---|---:|
| Reference market price | €1,214.60 |
| Mean valuation | €634.52 |
| Median valuation | €618.68 |
| Standard deviation | €142.14 |
| 5th percentile | €431.11 |
| 95th percentile | €892.97 |
| Simulated values above market price | 0.06% |

## Valuation Distribution

![Monte Carlo valuation](charts/valuation.png)

## Sensitivity Analysis

![Sensitivity analysis](charts/sensitivity.png)

## Technology Stack

- Python
- NumPy
- Pandas
- SciPy
- Matplotlib
- Jupyter Notebook

## Getting Started

```bash
git clone https://github.com/artjeka2003art-ux/asml-valuation.git
cd asml-valuation

python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
```

Open `valuation.ipynb` in a Jupyter-compatible editor, select the virtual environment as the kernel, and run all cells.

## Data Sources

- ASML Annual Report 2025
- ASML Q3 2026 Financial Results
- ASML Investor Day 2024
- Yahoo Finance
- Aswath Damodaran's valuation literature

## Limitations

The model uses scenario-based probability distributions, simplified reinvestment assumptions and an approximate equity value calculation. WACC is treated as an assumed range rather than independently estimated from market data.

The results are conditional on the selected assumptions and should not be interpreted as an investment recommendation.

## Author

Evgeny Artemyev

MGIMO University, MSc in Finance and Credit, 2026.
