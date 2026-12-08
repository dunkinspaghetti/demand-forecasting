# DATA.md

Source: Kaggle, Store Item Demand Forecasting Challenge, https://www.kaggle.com/competitions/demand-forecasting-kernels-only
Licence: Kaggle competition rules. The data is not redistributed here.
Downloaded: 2026-11 (local copy used for all runs; the file is not committed)

Download `train.csv` into `data/train.csv` (a Kaggle login is needed and the competition rules must be accepted once). Do not commit it.

Expected file: columns date, store, item, sales; 913,000 rows; 10 stores; 50 items; 500 series of 1,826 daily values from 2013-01-01 to 2017-12-31. The notebook checks each of these and prints what it finds.

## Choices made in the notebook

- Holdout: 2017-10-01 to 2017-12-31 (92 days), cut from `train.csv` because `test.csv` has no sales. Train: 2013-01-01 to 2017-09-30.
- Three picked series: highest mean daily sales, lowest mean daily sales, and the series with the largest peak-month to trough-month ratio among series averaging at least 10 units a day (the floor stops a tiny series winning on noise).
- STL: robust, period 7 on the daily series; period 52 on the weekly mean series for the yearly cycle. Variance shares are the variance of each component over the variance of the observed series and need not add to 1.
- MAPE drops days with zero actual sales; the share dropped is printed. SMAPE counts a zero actual with a zero forecast as zero error.
- Baselines: training mean, last value, seasonal naive period 7 (the last training week repeated), seasonal naive period 364 (same weekday-aligned day one year earlier). Nothing is tuned on the holdout.
- Step 7 leakage demo uses a plain linear regression (day-of-week dummies plus a time index) on one series, random 80/20 split with seed 42 against the honest holdout.

## Results

Act 1 (2026-11-21): mean MAE on the holdout, seasonal naive 364 8.35, training mean 10.19, seasonal naive 7 12.02, last value 17.20.

Act 2 (2026-11-24): one global LightGBM, every feature at least 92 days old, set-up chosen on 2016-10-01 to 2016-12-31. Holdout mean MAE 5.79 against 8.35 (seasonal naive 364) and 7.09 (smoothed last year times growth); lower than seasonal naive 364 on 500 of 500 series. Rough Poisson noise floor 5.74 (an assumption). A 7-day origin scored 5.78.

## Act 3 (2026-12-01)

Honesty note: all cost ratios (1 to 1, 3 to 1, 9 to 1) and the 1.2 censoring factor are assumed, not measured. Act 3 daily MAE (5.78 model, 7.08 smooth, 8.34 snaive 364) is on the 13 whole weeks and differs slightly from the 92-day Act 2 figures (5.79, 7.09, 8.35).


- Decision: a weekly order per store and item, Monday to Sunday, no stock carried over. Holdout 2017-10-02 to 2017-12-31 (13 whole weeks; Sunday 2017-10-01 dropped). Buffer fixed on 2016-10-03 to 2016-12-25 (12 weeks).
- Cost ratios of a unit short to a unit left over (1 to 1, 3 to 1, 9 to 1) and a 20 percent censoring factor are assumptions. The data has no price, margin, waste or stock.
- Tiers (low, middle, high) cut on mean daily sales to 2016-09-30. The Act 2 set-up (ratio target, absolute-error loss, 100 rounds) is read from `outputs/act2_results.json` and not re-chosen.
- Lead times of 7, 28, 56 and 92 days: one retrain each on the same set-up; the 2016 ratio tables are rebuilt per lead time.
- Results: 80 percent interval coverage on 2017 is 81.9 (model), 80.2 (smooth), 74.0 (seasonal naive 364). The model keeps at least a 21.6 percent cost saving over the smooth benchmark at every lead time tested (7 to 92 days); nothing beyond 92 days was tested. Full numbers are in `outputs/act3_results.json`.
- Re-run check (2026-12-08): the three notebooks were re-executed from a clean copy against the local `train.csv`; `outputs/act2_results.json` and `outputs/act3_results.json` came out identical to the committed ones.
