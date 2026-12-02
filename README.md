# trade-settlement-reconcilliation-tracker
Excel case study reconciling a custody ledger against a broker statement: 325 simulated ASX trades, 69 planted breaks, T+2 settlement, ageing and status tracking

# Trade Settlement & Reconciliation Tracker

An Excel case study that models the daily reconciliation a custodian's Securities Services team runs: comparing the **custody ledger** (the custodian's record of each trade) against the **broker statement** (the broker's record), finding every difference, ageing it against settlement, and tracking it to resolution.

![Summary tab](summary.png)

## What it does

- Generates **325 simulated ASX equity trades** across BHP, CBA, CSL, TLS, WES and MQG, priced between each day's real low and high (1 Oct to 30 Nov 2026).
- Settles each trade on **T+2 business days** (`WORKDAY`, weekends skipped).
- Plants **69 errors** in the broker's records across five break types, with a sealed answer key.
- Reconciles the two sides trade by trade with `INDEX/MATCH`, classifies each break, ages it against settlement, flags fails, and tracks status (Open / Investigating / Resolved).
- Checks its own results against the answer key on the Summary tab.

## Break types

| Type | What differs |
|---|---|
| price | Broker price is 1-3% off |
| quantity | Broker quantity is 100-500 shares higher |
| date | Broker settles 1-3 business days later |
| missing | Trade is on the custody ledger but not the broker statement |
| extra | Trade is on the broker statement but not the custody ledger |

## Workbook tabs

| Tab | Purpose |
|---|---|
| README | Overview, method, assumptions |
| Summary | Headline metrics, breaks by type, check against the key, chart |
| Recon | The reconciliation: side-by-side values, break type, age, FAIL / AT RISK, status |
| Custody | The custodian's 320 trades |
| Broker | Copy of the trades with the errors planted |
| Broker_Statement | What the broker reports |
| Key | Sealed answer key of every planted error |
| Prices / Days | Real ASX daily prices and trading dates |

## Results

| Metric | Value |
|---|---|
| Trades reconciled | 325 |
| Breaks found | 69 (21.2%) |
| Planted vs found | 69 / 69, no false positives |
| Oldest break | 56 days past settlement (as at 30 Nov 2026) |

## Excel skills used

`INDEX/MATCH`, `WORKDAY`, nested `IF`, `COUNTIF`, `AVERAGEIFS`, `SUMIFS`, `IFERROR`, data validation dropdowns, conditional formatting, charts.

## Data and limitations

- **Market prices are real** (ASX daily data from stockanalysis.com, sourced from S&P Global Market Intelligence).
- **Trades, brokers and statuses are simulated.** The five broker names are fictional.
- Simplified on purpose: one custodian and one broker feed, one break per trade, no corporate actions, fees, FX or partial fills.
- The as-at date is fixed at 30 Nov 2026, so every break is already past settlement. Move the date in `Recon!O1` earlier to see AT RISK items.

## How to use it

Open `Trade_Settlement_Reconciliation_Tracker_v2.xlsx`, go to **Recon**, filter `break_type` to anything other than "ok", sort `age_days` from largest to smallest, and work the oldest fails first.

---

Built by Aaron Malla as a portfolio project.
