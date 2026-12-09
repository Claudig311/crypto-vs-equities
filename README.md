# Does Bitcoin diversify an equity portfolio when it matters?

Risk, correlation and crisis analysis of Bitcoin and Ethereum versus equity indices and gold (2018–2026), built in Python for a fictional wealth manager.

**Short answer: no.** Bitcoin is about 3x as risky as equities, increasingly moves with them, and falls with stocks in sell-offs, precisely when diversification is needed. Gold, not crypto, behaved like a hedge.

![In equity sell-offs, Bitcoin fell with stocks while gold held up](images/05_crises.png)

## The client question

*Tramuntana Wealth* (fictional) is a Barcelona-based wealth manager. More and more clients ask to add crypto to their portfolios, and the investment committee wants an evidence-based answer to three questions:

1. **How much riskier is crypto than equities?**
2. **Does it move with the stock market, and has that changed over time?**
3. **In sell-offs, does it protect the portfolio (like gold) or fall with it?**

**Hypothesis tested:** Bitcoin is not a crisis hedge; its correlation with equities rises precisely when markets fall. **Result: confirmed.**

## Key results (2 Jan 2018 – 1 Dec 2026)

| Metric | Bitcoin | S&P 500 | Gold |
|---|---|---|---|
| Annualised volatility | 63.8% | 19.2% | 18.0% |
| Annual return (CAGR) | 16.8% | 12.0% | 12.1% |
| Return per unit of risk | 0.26 | 0.62 | 0.67 |
| Maximum drawdown | -81.4% | -33.9% | -33.9% |
| Correlation with S&P 500, normal days | 0.21 | 1.00 | 0.13 |
| Correlation with S&P 500, crisis days | 0.54 | 1.00 | 0.10 |
| Avg return on the S&P 500's worst 10% of days | -2.16% | -2.22% | -0.07% |
| Share of those days it also fell | 69% | 100% | 50% |

### 1. Crypto is far riskier, without proportional reward
Bitcoin has been 3.3 times as volatile as the S&P 500 but returned only 1.4 times as much a year. Ethereum was worse on every measure: 84.0% volatility, 7.3% CAGR and a 93.5% maximum drawdown.

![Bitcoin is about 3x as volatile as the S&P 500](images/02_volatility.png)

### 2. Bitcoin increasingly moves with equities
Its correlation with the S&P 500 was close to zero in 2018–2019, peaked at 0.54 in 2022 and has been rising again since 2025.

![Bitcoin moves increasingly with equities since 2020](images/03_correlation.png)

### 3. In sell-offs, Bitcoin falls with stocks; gold does not
Bitcoin fell as much as equities in COVID-19 (-33.4% vs -33.9%) and more than twice as much in the 2022 rate hikes (-58.8% vs -25.4%). On the S&P 500's worst days it lost almost exactly as much as the index. It also has crises of its own: during the FTX collapse it fell 21.7% while the S&P 500 rose 5.1%.

![On the S&P 500's worst days, Bitcoin fell like equities; gold did not](images/06_worst_days.png)

![Bitcoin lost up to 81% from its peak](images/04_drawdown.png)

## Recommendation

1. **Do not present crypto as a diversifier or a hedge.** It falls with equities when protection is needed most.
2. **If clients ask for exposure, treat Bitcoin as a small, high-risk satellite position**, sized for the losses it can produce: a 5% allocation that falls 80% costs about 4% of the total portfolio.
3. **Do not offer Ethereum** on the evidence of this period.
4. **For diversification, gold is the better candidate**, though not risk-free: it is currently 33.9% below its 2026 peak.

## Data and method

- **Assets:** Bitcoin (`BTC-USD`), Ethereum (`ETH-USD`), S&P 500 (`^GSPC`), Nasdaq Composite (`^IXIC`), IBEX 35 (`^IBEX`) and gold futures (`GC=F`).
- **Source:** daily adjusted close prices from Yahoo Finance via `yfinance`, 2 Jan 2018 – 1 Dec 2026.
- **Calendar alignment:** only S&P 500 trading days are kept, so Monday's crypto return captures the whole weekend, as it does for equities. Other markets' holidays are forward-filled for at most 3 days.
- **Metrics:** daily log returns, CAGR, annualised volatility (√252), 30-day rolling volatility, 60-day rolling correlation, drawdowns.
- **Crises:** COVID-19, 2022 rate hikes, FTX collapse, SVB banking crisis and 2025 tariffs, with dates documented in the notebook.
- **Robustness check:** a date-free stress test using the S&P 500's worst 10% of days.
- **Reproducibility:** cleaned prices are saved to `data/prices.csv`, and a `REFRESH_DATA` switch controls re-downloading (with an automatic retry for tickers that fail).

## Limitations

- Crisis dates are an analyst's choice; the robustness check reduces this dependence.
- Three crises cover only 12–14 trading days, so their correlations are noisy.
- The sample starts close to Bitcoin's 2017 peak, which lowers its measured return.
- Equity indices exclude dividends; gold is measured with futures prices.
- Crypto and equity prices close at different times, which slightly understates correlation.
- Past behaviour does not guarantee future behaviour.

## Repository structure

```
crypto-vs-equities/
├── data/
│   └── prices.csv          # cleaned daily prices
├── images/                 # charts used in this README
├── notebooks/
│   └── 01_analysis.ipynb   # full analysis
├── requirements.txt
└── README.md
```

## How to run

Requires Python 3.11+ (developed with Python 3.13).

```bash
git clone https://github.com/Claudig311/crypto-vs-equities.git
cd crypto-vs-equities
python -m venv .venv
.venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Then open `notebooks/01_analysis.ipynb`, select the `.venv` kernel and run all cells.

## Tools

Python · pandas · NumPy · matplotlib · yfinance · Jupyter

## Disclaimer

This is a portfolio project with a fictional client. It is not investment advice.
