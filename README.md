# Credit Derivatives Statistical Arbitrage

A prototype of a **statistical arbitrage strategy in the credit market**, built on the side of my MSc thesis
in credit derivatives quantitative research (Politecnico di Milano × Allianz Trade, 2025).

> **This is not my thesis.** The thesis was on a related but different subject: *Strategic Utilization of CDS
> Overlay for Hedging Excess Credit Risk within Trade Credit Insurance*, and it is not included here. While working
> on it I explored nearby ideas with CDS indices and cointegration; this repository gathers those experiments.

The idea is **pairs trading**: find two credit instruments whose spreads share a long-run equilibrium
(cointegration), trade the deviation of their spread from that equilibrium, and close the position when it mean-reverts.
Two pairs are studied:

1. **Cash vs synthetic high-yield credit:** the **iTraxx Europe Crossover** CDS index (3Y) against the
   **iBoxx EUR High Yield Non-Financials** bond index (asset swap spread).
2. **Credit vs equity:** the **iTraxx Europe Main** CDS index (5Y) against the **EURO STOXX 50**.

A third part looks at **regime switching**, to detect when these relations are likely to break down.

## 1. iTraxx Crossover vs iBoxx HY Non-Financials (2009–2023)

Both measure European high-yield credit risk, one through CDS (synthetic) and one through bonds (cash). Their
spreads should not drift apart for long; when they do, the gap (a form of CDS–bond basis) should close.

- **Cointegration:** Engle–Granger (OLS) and Johansen (MLE) tests and cointegrating vectors.
- **Signal:** z-score of the cointegrated spread over a 60-day rolling window.
- **Rules:**
  - go short the spread when z > 2, and long when z < −2;
  - exit when |z| < 0.5.
- **Results** (daily, July 2009 – December 2023):
  - Sharpe ratio ≈ 1.0 over 66 trades;
  - annualised P&L ≈ 141 bp of spread for an annualised volatility ≈ 138 bp;
  - maximum drawdown ≈ 31%.
- **Hedging view:** the same pair used to hedge the credit risk of a high-yield bond portfolio with the
  Crossover index (OLS hedge ratio on daily spread changes), comparing hedged and unhedged cumulative credit returns.

File: [`XOVER_IBOXX_NONFIN.mlx`](XOVER_IBOXX_NONFIN.mlx) (MATLAB live script).

## 2. iTraxx Main vs EURO STOXX 50 (2012–2023)

Credit spreads and equity prices move in opposite directions: when firms' equity falls, their default risk, and
so their CDS spread, rises (Merton's structural view). This part reproduces and extends the approach of the Lund
University MSc thesis *Algorithmic Trading in CDS and Equity Indices Using Machine Learning and Statistical
Arbitrage*.

- **Static cointegration** (Engle–Granger, Johansen) over the whole sample. On its own it is weak: the
  Engle–Granger p-value is about 0.11. This motivates a time-varying relation.
- **Time-varying hedge ratio**, estimated three ways and compared:
  - static OLS;
  - rolling OLS (30-day window);
  - a **Kalman filter**, which treats the intercept and slope as random walks.
- **Strategy:**
  - entry when the residual leaves a ±0.75σ band (rolling σ);
  - a 30-day cooldown between trades;
  - trade log with the P&L of each long and short leg.

Files:

- [`EUROSTOXX50_MAIN_Cointegration.mlx`](EUROSTOXX50_MAIN_Cointegration.mlx), with an HTML export: the MATLAB version;
- [`Pairs_Trading.ipynb`](Pairs_Trading.ipynb): the Python version. It starts with an introduction to pairs trading
  (cointegration vs correlation, on synthetic data), then covers OLS, rolling OLS, Kalman filter, z-score strategy
  and backtests;
- [`test.ipynb`](test.ipynb): a Python port of the MATLAB strategy.

## 3. Regime switching

A pairs trade assumes the equilibrium holds, but credit markets change regime (2011 sovereign crisis, Covid-19,
2022 energy crisis). A two-state **Markov-switching autoregressive model** ("expansion" and "recession") is fitted on
the EURO STOXX 50 and iTraxx Main, to flag the periods where the spread relation is more likely to break.

File: [`EUROSTOXX50_MAIN_SwitchingModels.mlx`](EUROSTOXX50_MAIN_SwitchingModels.mlx), with an HTML export.

## Limits

These are research backtests, not a deployable strategy:

- the cointegration relation in part 1 is estimated on the full sample, so the backtest is in-sample;
- no transaction costs, bid–ask spreads, roll costs or funding are included;
- P&L is measured in basis points of spread, not in money: the legs are not DV01-weighted;
- cointegration between credit indices can break during market stress, which is the reason for part 3.

## Repository content

| File | Content |
|:--|:--|
| `XOVER_IBOXX_NONFIN.mlx` | Pair 1: cointegration, z-score strategy, P&L, performance metrics, hedging |
| `EUROSTOXX50_MAIN_Cointegration.mlx` / `.html` | Pair 2: static and rolling cointegration, strategy, trade log |
| `EUROSTOXX50_MAIN_SwitchingModels.mlx` / `.html` | Markov-switching models on pair 2 |
| `Pairs_Trading.ipynb`, `test.ipynb` | Python versions: OLS, rolling OLS, Kalman filter, backtests |
| `XOVERDATA.txt`, `IBOXXHYNONFIN.xlsx`, `MAIN.csv`, `euro_stoxx_50_data.csv` | Daily input data (spreads and index levels, up to December 2023) |
| `SwitchingModelsPart1/2.mlx`, `Switching Models in Econometrics Part I/II.pdf`, `license.txt`, `SECURITY.md` | MathWorks *Switching Models in Econometrics* examples and slides, used as a starting point (MathWorks licence) |
| `cds_price.m` | CDS mark-to-market pricer (O'Kane–Turnbull model), by Rogier Swierstra |
| `cointegrationTests.m`, `correlationTest.m` | Reference examples of cointegration and time-series momentum tests |

## Requirements

- **MATLAB** with the Econometrics Toolbox (`egcitest`, `jcitest`, `msVAR`).
- **Python 3** with `numpy`, `pandas`, `matplotlib`, `seaborn`, `statsmodels`, `scikit-learn` and `pykalman`.
  Some notebook cells load data from absolute local paths: point them to the files at the repository root.
