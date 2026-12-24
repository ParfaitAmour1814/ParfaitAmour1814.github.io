I have been involving with cofee for my whole life. Roasting, grinding and delivering packs to my customers.
I ussually heard a saying whenever the price of local green beans increasing "oh, its cause of World Price".
This answer always etching my mind, so today, i decide to find (or at least understand) if the price of local raw coffee beans are correlated with World Commodity price.
In this case, the specification will be as follow:
1. The bean mentioned is Robusta.
2. The commodity price will be collected from London Quoted price, daily basic.
3. An analysic correlation will be conducted, based on historical data of 5 years, from today end of December 2026.
4. A time series prediction will also be produced, with a set of machine learning parameter hypertuning.

As im working mainly on Fabric, data set will be uploaded here and then copy to a public API on Fabric for Medalion storage and Analysic.


PRELIMINARY FINDINGS

Data collected: 525 days, in pairs, for 2 markets, November 2024 to December 2026. Each Dak Lak price is matched to the last London robusta close before it.

![London futures vs Dak Lak price](docs/london_vs_daklak.png)

| Test | Result |
|---|---|
| Return correlation with the previous London close | 0.85 |
| Return correlation with earlier closes (1 to 5 back) | about 0 |
| Domestic move for a 1% London move (same lag) | about 0.65% |
| Daily domestic movement explained (lags 0–3) | 72% |
| Cointegration without exchange rate | not established (p = 0.12) |

**Takeaway:** London moves show up in the next Dak Lak quote, with no clear extra effect in later days.

**Limitations:** about two years of data, London is a continuous futures series with contract rolls, and USD/VND is not yet included.

**Next:** walk-forward forecasting against a naive baseline, then retest with USD/VND.

## Data
| Series | Unit | Source | Status |
|---|---|---|---|
| London robusta futures | USD/tonne | Investing.com (manual download) | Nov 2024 to Dec 2026 |
| Dak Lak robusta (green bean) | VND/kg | chocaphe.vn | Nov 2024 to Dec 2026 |
| Exchange rate | VND per USD | To choose | Not started |

Raw data is not included in this repository.

## Plan
- [ ] Ingestion: daily scraper and API pull
- [ ] Medallion layers (bronze, silver, gold): local first, then Fabric
- [x] Analysis: returns correlation, stationarity, cointegration (first pass, without exchange rate)
- [ ] Forecasting: naive baseline vs ARIMA/ARIMAX, walk-forward validation
- [ ] Optional: machine learning model
- [ ] Write up findings

## Progress log
- 2026-12-23: project set up, collected domestic price history
- 2026-12-24: first London vs Dak Lak correlation and lag analysis
