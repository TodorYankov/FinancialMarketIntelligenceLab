# FinancialMarketIntelligenceLab

An exploratory Data Science project examining Bitcoin market dynamics, relationships with traditional financial markets, and the adequacy of a Gaussian random walk model.

**SoftUni Data Science — Final Exam Project**  
**Updated:** 12 December 2026.

## Research questions

1. How do Bitcoin and S&P 500 returns and volatility vary over time, and how are they associated with interest-rate changes and public interest in Bitcoin?
2. Are historical Bitcoin log-price dynamics consistent with a Gaussian random walk with independent and identically distributed increments?

The aim is to assess observed statistical relationships and model limitations, not to assume that Bitcoin prices are predictable.

## Data sources

| Source | Series | Role |
|---|---|---|
| [Yahoo Finance](https://finance.yahoo.com/) | BTC-USD, ^GSPC | Bitcoin reference and S&P 500 price index |
| [FRED / Federal Reserve Board](https://fred.stlouisfed.org/series/DGS10) | DGS10 | US 10-year Treasury yield (%) |
| [Google Trends](https://trends.google.com/) | bitcoin | Worldwide relative search interest (0–100) |
| [Bitstamp](https://www.bitstamp.net/api/v2/ohlc/btcusd/) | BTC/USD | Direct exchange price comparison |
| [Coin Metrics](https://github.com/coinmetrics/data/blob/master/csv/btc.csv) | BTC | USD prices and network indicators |

Yahoo Finance data were obtained through `yfinance`. Historical snapshots and reported Binance BTC/USDT data are retained for the redundancy audit; their original provenance is not fully verified.

Google Trends measures relative search interest, not search counts or investor sentiment. Treasury yields represent interest-rate levels, not investment returns. Different sources can share market inputs.

## Research workflow and key results

### 01 — [Data Exploration](notebooks/01_data_exploration.ipynb)

Validate six Bitcoin datasets and assess redundancy and cross-source agreement. Across 3,065 common daily dates, Bitstamp and Coin Metrics differ from Yahoo Long by 0.235% and 0.271% on average in absolute relative terms; daily return correlations exceed 0.99.

Yahoo Long is retained as the reference because of its broad coverage and agreement with the other sources.

### 02 — [Market Data Validation](notebooks/02_market_data_validation.ipynb)

Align Bitcoin, S&P 500, Treasury yields and Google Trends into 106 complete calendar months (January 2018–October 2026), producing 105 paired monthly returns.

| Metric | Result |
|---|---:|
| Bitcoin monthly return standard deviation | 19.13% |
| S&P 500 monthly return standard deviation | 4.69% |
| BTC–S&P 500 Pearson correlation | 0.400 |
| BTC–S&P 500 Spearman correlation | 0.433 |
| 24-month rolling Pearson correlation range | −0.049 to 0.614 |
| Search interest vs. signed BTC returns (Pearson) | −0.010 |
| Search interest vs. absolute BTC returns (Pearson) | 0.170 |

Bitcoin monthly returns are approximately 4.1 times as variable as S&P 500 returns. Bitcoin returns have near-zero correlations with Treasury yield changes. Search attention has a weak positive association with absolute monthly returns, which measure net movement magnitude rather than realized volatility.

Moving-block bootstrap intervals for the BTC–S&P 500 Pearson correlation exclude zero for all three block lengths (3, 6 and 12 months). The six-month interval is [0.196, 0.565].

### 03 — [Hypothesis Testing](notebooks/03_hypothesis_testing.ipynb)

Test the zero-slope hypothesis using OLS with Newey–West (HAC) standard errors.

| Main result (six lags) | Value |
|---|---:|
| Slope | 1.633 |
| 95% confidence interval | [0.997, 2.270] |
| Two-sided p-value | 4.956 × 10⁻⁷ |

Reject the zero-slope hypothesis at the 5% level for all three lag choices. A one-percentage-point higher S&P 500 return is associated with a 1.633-percentage-point higher fitted Bitcoin return. The hypothesis was selected after examining the data, so inference is exploratory.

### 04 — [Random Walk Simulation](notebooks/04_random_walk_simulation.ipynb)

Analyze 3,243 daily Bitcoin prices (January 2018–November 2026) and 3,242 log returns using ADF, KPSS, ACF/PACF, Ljung–Box and normality tests.

- Log prices show evidence of non-stationarity; log returns are consistent with level stationarity.
- Squared returns exhibit serial dependence, consistent with volatility clustering.
- Log-return skewness is −0.941 and excess kurtosis is 14.929; both normality tests reject under their standard assumptions.
- All five historical diagnostic statistics fall outside their central 95% reference intervals in 10,000 Gaussian Monte Carlo realizations. Exceedance probabilities are below the nominal Bonferroni threshold (0.01).

The Gaussian IID random walk is an inadequate benchmark for important historical Bitcoin return characteristics. This is an in-sample model evaluation, not a forecast.

### 05 — [Volatility and Market Relationships](notebooks/05_volatility_and_market_relationships.ipynb)

Calculate monthly realized volatility from daily log returns across 105 complete months (February 2018–October 2026). Average realized volatility is 16.64% for Bitcoin and 4.62% for the S&P 500; both peak in March 2020.

| Same-month relationship | Pearson | Approximate 95% block-bootstrap interval |
|---|---:|---|
| BTC vs. S&P 500 realized volatility | 0.524 | [0.067, 0.775] |
| BTC volatility vs. Treasury yield change | −0.195 | [−0.373, −0.044] |
| BTC volatility vs. search interest | 0.379 | [0.068, 0.669] |
| S&P 500 volatility vs. Treasury yield change | −0.134 | [−0.323, 0.143] |
| S&P 500 volatility vs. search interest | −0.022 | [−0.173, 0.186] |

Search attention is more strongly associated with Bitcoin realized volatility than with signed returns. The bootstrap intervals are exploratory and not adjusted for multiple comparisons; associations do not establish causation.

## Project structure

```text
FinancialMarketIntelligenceLab/
├── data/
│   ├── raw/          # Nine local input CSV files
│   └── processed/
│       ├── market_monthly_2018_2026.csv
│       ├── market_monthly_volatility_2018_2026.csv
│       └── random_walk/  # Nine generated research CSV files
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_market_data_validation.ipynb
│   ├── 03_hypothesis_testing.ipynb
│   ├── 04_random_walk_simulation.ipynb
│   └── 05_volatility_and_market_relationships.ipynb
├── src/             # Reserved for future reusable modules
├── tests/           # Reserved for future automated tests
├── .gitignore
└── README.md
```

## Setup and reproducibility

Python 3.12.16, Conda, Jupyter, NumPy, pandas, Matplotlib, seaborn, SciPy, statsmodels and yfinance.

```bash
conda create -n financial-ds python=3.12.16 -y
conda activate financial-ds
python -m pip install numpy==2.5.5 pandas==3.1.2 matplotlib==3.11.2 seaborn==0.13.2 scipy==1.18.1 statsmodels==0.15.0 yfinance==1.8.0 notebook==7.6.6 ipykernel==7.4.0
python -m ipykernel install --user --name financial-ds --display-name "Python (financial-ds)"
cd notebooks
python -m notebook
```

These are the development-environment versions recorded for the project; installation in a clean environment has not been independently verified.

Place the original data snapshots in `data/raw/` before execution:

| Required input file | Source or role |
|---|---|
| `bitcoin-price-history.csv` | Historical audit |
| `btc_1d_data_2018_to_2025.csv` | Reported Binance BTC/USDT |
| `btc_usd_yahoo.csv` | Short Yahoo snapshot |
| `btc_usd_yahoo_2018_2026.csv` | Bitcoin reference |
| `btc_usd_bitstamp.csv` | Bitstamp |
| `btc_usd_coinmetrics.csv` | Coin Metrics |
| `google_trends_bitcoin.csv` | Google Trends |
| `sp500_yahoo_2018_2026.csv` | S&P 500 |
| `treasury_10y_fred.csv` | FRED DGS10 |

Select the **Python (financial-ds)** kernel, restart it and run notebooks 01–05 in order. Notebook 02 produces the 15-column monthly CSV required by Notebook 03. Notebook 04 exports nine research CSV files. Notebook 05 uses the daily prices and monthly dataset to export the monthly volatility dataset.

Raw and processed data are excluded from Git; cloning the repository alone is insufficient to reproduce the results. Input hashes and source limitations are documented in Notebook 01.

## Project status

| Notebook | Executed code cells | Saved execution errors |
|---|---:|---:|
| 01 | 12 | 0 |
| 02 | 13 | 0 |
| 03 | 3 | 0 |
| 04 | 14 | 0 |
| 05 | 6 | 0 |
| **Total** | **48** | **0** |

All five notebooks have been consolidated and their saved outputs checked. Reproduction from a clean environment and independent acquisition of identical raw snapshots remain unverified.

## Conclusion and limitations

Bitcoin and S&P 500 returns exhibit a positive but time-varying contemporaneous association. Interest-rate changes and search attention have limited linear association with signed Bitcoin returns, but Bitcoin realized volatility is positively associated with search attention and negatively associated with yield changes in this exploratory sample. Bitcoin returns exhibit heavy tails and volatility clustering that the fitted Gaussian random walk does not adequately reproduce.

The study uses different trading calendars and non-synchronous observations. Monthly realized volatility is estimated from daily closes rather than intraday data; S&P 500 trading-session completeness has not been independently verified against the exchange calendar. The S&P 500 price index excludes dividends. Statistical tests and simulations are exploratory, and model parameters are fitted in-sample.

Future work may investigate heavy-tailed innovations, ARCH/GARCH models, intraday volatility, reusable validation tools, and time-aware out-of-sample forecasting.

**This educational project does not establish causality, reliable predictability or trading profitability and is not financial advice.**
