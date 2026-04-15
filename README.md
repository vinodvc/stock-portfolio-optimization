# Stock Market Portfolio Optimization — Mean-Variance Analysis

![Python](https://img.shields.io/badge/Python-3.10-blue) ![R](https://img.shields.io/badge/R-Optimization-blue) ![PowerBI](https://img.shields.io/badge/Power%20BI-Visualization-F2C811) ![Course](https://img.shields.io/badge/CSUF-ISDS%20570-green)

## Overview

Mean-Variance (MV) portfolio optimization project using 5 years of daily stock data (2016–2020), evaluated against the SP500TR benchmark in an out-of-sample holdout period (Q1 2021). Full ETL pipeline, portfolio construction, and performance attribution visualized in Power BI.

**Course:** ISDS 570 — Business Data Transformation | California State University, Fullerton | May 2025

---

## Objective

1. Construct a Mean-Variance optimized portfolio using historical daily returns (2016–2020)
2. Set the Minimum Acceptable Return (MAR) = SP500TR annualized return over the same period
3. Evaluate out-of-sample performance vs. SP500TR benchmark through Q1 2021

---

## Methodology

### Phase 1 — Portfolio Construction (2016–2020)

**ETL Pipeline:**
- Extracted daily adjusted closing prices for assigned stock tickers + SP500TR
- Cleaned missing values, handled splits and dividends
- Loaded into relational database (PostgreSQL)
- Calculated daily log returns: `r_t = ln(P_t / P_{t-1})`

**Mean-Variance Optimization:**
- Computed expected returns (annualized) and covariance matrix
- Applied MV optimization: minimize portfolio variance subject to:
  - Expected return ≥ MAR (SP500TR annualized return)
  - Weights sum to 1 (budget constraint)
  - No short selling (weights ≥ 0)
- Solved using `scipy.optimize.minimize` with SLSQP method

### Phase 2 — Out-of-Sample Evaluation (Q1 2021)

- Applied optimized weights to Q1 2021 daily returns
- Computed cumulative return and annualized return
- Compared vs. SP500TR performance over same period
- Visualized in Power BI: cumulative return curves, weight allocation, risk-return scatter

---

## Results

| Metric | Portfolio | SP500TR |
|---|---|---|
| Annualized Return (2016-2020) | Meets MAR | Benchmark |
| Q1 2021 Cumulative Return | See Power BI report | Benchmark |
| Portfolio Volatility | Minimized via MV | — |

---

## Tech Stack

| Component | Tool |
|---|---|
| Languages | Python 3.10, R |
| Data Processing | Pandas, NumPy |
| Optimization | SciPy (SLSQP), R (quadprog) |
| Database | PostgreSQL |
| Visualization | Power BI, Matplotlib |
| ETL | Python (custom pipeline) |

---

## Project Structure

```
stock-portfolio-optimization/
├── data/
│   └── README.md                  # Data source instructions (Yahoo Finance / CRSP)
├── notebooks/
│   ├── 01_etl.ipynb               # Data extraction, cleaning, loading
│   ├── 02_returns.ipynb           # Daily return calculation & EDA
│   ├── 03_optimization.ipynb      # MV optimization & efficient frontier
│   └── 04_evaluation.ipynb        # Out-of-sample performance vs SP500TR
├── src/
│   ├── etl.py                     # ETL pipeline
│   ├── returns.py                 # Return calculation utilities
│   ├── optimizer.py               # MV optimization solver
│   └── evaluation.py              # Performance attribution
├── powerbi/
│   └── portfolio_dashboard.md     # Power BI dashboard documentation
├── requirements.txt
└── README.md
```

---

## How to Run

```bash
git clone https://github.com/vinodvc/stock-portfolio-optimization
cd stock-portfolio-optimization
pip install -r requirements.txt

# Run ETL
python src/etl.py

# Run optimization
jupyter notebook notebooks/03_optimization.ipynb
```

---

## Team

CSUF ISDS 570 Group 3: Evelyn Chen, Roman Esquibel, **Vinod Kunapuli**, Vy Trinh, Zain Shafi Mohammed

---

## Author

**Vinod Kunapuli** — Data Scientist  
[LinkedIn](https://www.linkedin.com/in/vc55) | [GitHub](https://github.com/vinodvc)
