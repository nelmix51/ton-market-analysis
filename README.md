# Beyond Bitcoin: What Drives the Price of TON?

**CSS 330 — Data Wrangling and Visualization | Final Project**

## About the project

In this project, we study how the price of TON (Toncoin, later traded as GRAM in our data) changed between August 8, 2024 and October 31, 2026.

We want to understand how TON is related to the cryptocurrency market, market sentiment, and important events in the TON and Telegram ecosystem. Our target audience is people who want to understand cryptocurrency market behavior and risk.

## Research questions

- How did TON perform compared to Bitcoin (BTC) and Ethereum (ETH)?
- Is TON more volatile than BTC and ETH?
- How much of TON's daily return variation can be explained by market factors?
- Is the Fear & Greed Index related to TON's daily or next-day returns?
- How did TON behave around important ecosystem events?

## Data sources

| Source | Data | Format |
|---|---|---|
| [Binance Public Data](https://data.binance.vision/) | Daily prices, trading volume and number of trades for TON, GRAM, BTC and ETH | ZIP / CSV |
| [Alternative.me](https://alternative.me/crypto/fear-and-greed-index/) | Crypto Fear & Greed Index | JSON API |
| Telegram, TON and news publications | Dates and descriptions of five selected ecosystem events | CSV created by our team |

The historical sentiment data can be obtained from [this API](https://api.alternative.me/fng/?limit=0). Event references are stored in `data/raw/ton_events.csv` and in the advanced analysis notebook. Data belong to their original providers and are subject to their respective terms of use.

## Data cleaning and analysis

We downloaded monthly Binance archives and market sentiment data. We combined the monthly files, added column names, converted timestamps to dates in UTC, checked missing values and duplicates, and validated the Open, High, Low and Close prices.

We combined TON and GRAM price history into one series while keeping the original trading symbols. We merged the datasets by date. The cleaned dataset contains 815 daily rows and 16 columns, with no duplicate rows. One TON price date (July 1, 2026) and one sentiment date (October 26, 2024) are missing. We kept these missing values instead of inventing data.

We calculated daily returns, moving averages, 30-day volatility, drawdown and normalized prices. We used summary statistics, correlation, group-by, pivot tables, regression and statistical tests. The final dataset contains 815 rows and 45 columns.

## Main results

| Metric | TON | BTC | ETH |
|---|---:|---:|---:|
| Total price return | -80.54% | +25.77% | -15.91% |
| Daily volatility | 3.91% | 2.29% | 3.53% |
| Maximum drawdown | -83.16% | -52.97% | -67.55% |

TON lost more value and had higher daily volatility than BTC and ETH during the study period. TON's daily returns had a positive correlation with BTC (0.51) and ETH (0.56).

### Regression analysis

| Model | R² |
|---|---:|
| BTC | 25.62% |
| BTC + ETH | 31.65% |
| BTC + ETH + Fear & Greed | 31.72% |

The final model explains 31.72% of the variation in TON's daily returns. Adding the Fear & Greed Index improved R² by only 0.07 percentage points. We found no statistically significant difference in average returns between sentiment categories (p = 0.9002) and no significant relationship between the index and next-day TON returns in our model (p = 0.868).

### Advanced part: Event Study

We used a regression model based on BTC and ETH returns to estimate TON's expected return. For each event, the model was fitted using days -90 to -11 before the event. We then compared actual and expected returns over seven days, from day -3 to day +3.

Abnormal return (AR) is the difference between actual and expected return. Cumulative abnormal return (CAR) is the sum of abnormal returns in the selected window.

| Event | 3-day CAR | 7-day CAR |
|---|---:|---:|
| $400M Token Investment | +0.36% | +5.05% |
| Collectible Gifts | +0.52% | -5.16% |
| GRAM Rebranding Vote | +2.80% | -1.73% |
| Telegram TON Partnership | +8.56% | -4.76% |
| US Wallet Launch | +0.04% | +1.20% |

Only two of the five selected events had positive seven-day CAR. Positive news did not always coincide with positive abnormal returns over the full event window.

## Project structure

```text
.
├── 01_data_collection.ipynb
├── 02_data_cleaning.ipynb
├── 03_eda.ipynb
├── 04_statistical_analysis.ipynb
├── 05_advanced_analysis.ipynb
├── data/
│   ├── raw/
│   └── processed/
├── README.md
├── TON_Final_Report.docx
└── TON_Beyond_Bitcoin.pptx
```

The interactive Tableau dashboard is a separate project deliverable. Add its file to the repository when available.

## How to run the project

1. Install Python 3 and Jupyter Notebook, or open the project in VS Code with the Python and Jupyter extensions.
2. Open a terminal in the main project folder and install the libraries:

   ```bash
   python -m pip install pandas numpy requests matplotlib seaborn scipy statsmodels jupyter
   ```

3. Run the notebooks in order, using the main project folder as the working directory. Select **Run All** in each notebook before moving to the next one.

| Notebook | Purpose |
|---|---|
| `01_data_collection.ipynb` | Download the original datasets |
| `02_data_cleaning.ipynb` | Clean and merge the data |
| `03_eda.ipynb` | Create new features and explore the data |
| `04_statistical_analysis.ipynb` | Run regression and statistical tests |
| `05_advanced_analysis.ipynb` | Analyze ecosystem events |

The study uses TONUSDT archives from August 2024 to June 2026, GRAMUSDT archives from July to October 2026, and BTCUSDT and ETHUSDT archives from August 2024 to October 2026. November archives were not needed. The data collection step also saves `data/raw/fear_greed_raw.json`.

The notebooks generate the following files in `data/processed/`:

- `ton_cleaned.csv`
- `ton_analysis.csv`
- `crypto_performance.csv`
- `regression_comparison.csv`
- `ton_statistical.csv`
- `event_study_results.csv`
- `event_summary.csv`
- `ton_final.csv`

## Dashboard

The processed CSV files can be used in Tableau to explore historical prices, risk, market relationships and event-study results. The main dataset is `ton_final.csv`; the event tables provide detailed event-level analysis.

## Conclusion and limitations

TON is related to the wider cryptocurrency market, but market factors alone do not fully explain its daily returns. The Fear & Greed Index did not show a significant relationship with next-day returns in our model, and the selected ecosystem events showed mixed results.

We recommend looking at several market and risk indicators rather than relying on one index or a single news announcement.

Our results apply only to the selected period and data. We did not analyze blockchain transactions directly or use the TON Center API. The event study includes only five events, and we did not test the statistical significance of CAR separately. Regression results show relationships, not proof of causation. The models were not validated on a separate test dataset.
