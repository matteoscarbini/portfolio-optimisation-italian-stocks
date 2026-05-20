# Portfolio Optimisation – Italian Stock Market
 
**Economics of Financial Markets | University of Bologna**
 
## Overview
This project analyses monthly price data for 86 Italian listed companies (2015–2022) and implements several portfolio optimisation strategies. The work covers the full data pipeline: from raw CSV ingestion and cleaning, through return computation and statistical analysis, to portfolio construction and visualisation.
 
## Data
- **Source:** Monthly stock prices for companies listed on the Italian stock exchange
- **Format:** CSV file (`stocks monthly.csv`) with dates as index and tickers as columns
- **Preprocessing:** Removal of delisted securities, handling of missing values, computation of log returns
## Methodology
The notebook implements and compares the following portfolio optimisation models:
- **Global Minimum Variance (GMV)** – minimises portfolio variance
- **Black-Litterman** – incorporates investor views into expected return estimates
- **Pure Bayesian** – applies Bayesian inference to estimate return distributions
## Structure
```
├── Stocks_Monthly_final.ipynb   # Main notebook
├── stocks monthly.csv           # Dataset
└── README.md
```
 
## Requirements
```
pandas
numpy
matplotlib
seaborn
scipy
statsmodels
```
 
Install with:
```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels
```
 
## How to Run
1. Clone the repository
2. Place `stocks monthly.csv` in the same folder as the notebook
3. Open `Stocks_Monthly_final.ipynb` in Jupyter and run all cells
