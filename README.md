# Extracting Stock Data: APIs and Web Scraping

**Practice notebooks comparing two ways to collect financial data: the yfinance API and HTML scraping with BeautifulSoup and pandas.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![yfinance](https://img.shields.io/badge/yfinance-API-6001D2) ![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-4B8BBE) ![IBM Data Science](https://img.shields.io/badge/IBM-Data%20Science%20Certificate-052FAD?logo=ibm&logoColor=white)

## Notebooks

| Notebook | What it covers |
|---|---|
| `sraping_stock_website.ipynb` | Apple (AAPL) company info, price history and dividends with `yfinance` |
| `project_with_yfinance.ipynb` | Exercise using AMD: company info, sector and price history |
| `stock_extracting_using_web_extracting.ipynb` | Scraping a historical price table with `requests` and BeautifulSoup |
| `extracting_using_pandas.ipynb` | The same extraction done with `pandas.read_html` |

Saved outputs: `data/apple.json` and `amd.json` (company metadata).

## Run it

```bash
pip install -r requirements.txt
jupyter notebook
```

Part of the IBM *Python Project for Data Science* course. These techniques feed into the [Tesla vs GameStop revenue dashboard](https://github.com/Slimjoey56/Revenue-Data-and-Building-a-Dashboard-v1).

## Author

**Jehosaphat Brobbey Impiani**
[GitHub](https://github.com/Slimjoey56) · [LinkedIn](https://www.linkedin.com/in/jehosaphat-brobbey-impiani-9797b8252/)
