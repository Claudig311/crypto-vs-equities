# Does Bitcoin diversify an equity portfolio when it matters?

Risk and correlation analysis of Bitcoin and Ethereum versus equity indices and gold (2018–2026), with a focus on market sell-offs. Built in Python (pandas, matplotlib).

> **Status:** work in progress. Project setup and data preparation are complete. Returns, volatility, correlation, drawdown and crisis analysis are next.

## The client question

*Tramuntana Wealth* (fictional) is a Barcelona-based wealth manager. More and more clients ask to add crypto to their portfolios, and the investment committee wants an evidence-based answer to three questions:

1. **How much riskier is crypto than equities?**
2. **Does it move with the stock market, and has that changed over time?**
3. **In sell-offs, does it protect the portfolio (like gold) or fall with it?**

**Hypothesis to test:** Bitcoin is not a crisis hedge; its correlation with equities rises precisely when markets fall.

## Assets

| Ticker | Asset | Role in the analysis |
|---|---|---|
| `BTC-USD` | Bitcoin | Main crypto asset |
| `ETH-USD` | Ethereum | Second crypto asset, for comparison |
| `^GSPC` | S&P 500 | Equity benchmark |
| `^IXIC` | Nasdaq Composite | Tech-heavy equities, in theory closer to crypto |
| `^IBEX` | IBEX 35 | Spanish equities, the client's home market |
| `GC=F` | Gold futures | Traditional safe haven, for contrast |

## Data and method

- **Source:** daily adjusted close prices from Yahoo Finance via `yfinance`, 2 Jan 2018 – 1 Dec 2026.
- **Calendar alignment:** crypto trades 7 days a week, equities only on weekdays. The dataset keeps only S&P 500 trading days, so Monday's crypto return captures the whole weekend, as it does for equities. Other markets' holidays are forward-filled for at most 3 days.
- **Reproducibility:** the cleaned prices are saved to `data/prices.csv` and the analysis reads from that file, so results do not change when Yahoo revises its data.
- **Data quality check:** missing values are checked after every download (`yfinance` occasionally returns an empty series for a single ticker).

## Roadmap

- [x] Client brief, scope and hypothesis
- [x] Data download, calendar alignment and quality checks
- [ ] Log returns and growth of $1
- [ ] Annualised and rolling volatility
- [ ] Correlation with the S&P 500 (full period, rolling, by year)
- [ ] Drawdowns
- [ ] Crisis analysis: COVID-19, 2022 rate hikes, FTX, SVB, 2025 tariffs
- [ ] Robustness check: worst 10% of S&P 500 days
- [ ] Findings and recommendation for the client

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

Then open `notebooks/01_analysis.ipynb` and select the `.venv` kernel.

## Tools

Python · pandas · NumPy · matplotlib · yfinance · Jupyter

## Disclaimer

This is a portfolio project with a fictional client. It is not investment advice.