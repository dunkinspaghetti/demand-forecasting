# DATA.md

Source: Kaggle, Store Item Demand Forecasting Challenge, https://www.kaggle.com/competitions/demand-forecasting-kernels-only
Licence: Kaggle competition rules. The data is not redistributed here.
Downloaded: (fill in the date when you download it)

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
