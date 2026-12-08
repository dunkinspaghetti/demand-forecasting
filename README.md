# demand-forecasting

Forecasting daily store-item demand on the public Kaggle Store Item Demand Forecasting data, then pricing the forecast in a weekly ordering decision. Part of a data science portfolio (piece 26.05).

Read this first: the data has no price, margin, waste or stock level. Every cost figure in Act 3 rests on assumed cost ratios (a unit short costs 1, 3 or 9 times a unit left over) and one made-up censoring factor. Those are assumptions, not measurements, and no Act 3 number is a business result. The forecast errors (Acts 1 and 2) are measured on a held-out future window.

## Data and split

500 series (10 stores x 50 items), 1,826 daily values each, 2013-01-01 to 2017-12-31. Train to 2017-09-30, holdout 2017-10-01 to 2017-12-31 (92 days). Time order is respected throughout; nothing is tuned on the holdout. See DATA.md for sourcing and every choice made.

## Results (all from the executed notebooks and `outputs/`)

Act 1, decomposition and baselines (mean MAE in units a day, holdout): seasonal naive 364 days 8.35, training mean 10.19, seasonal naive 7 days 12.02, last value 17.20. Seasonal naive 364 is the honest baseline to beat. A random 80/20 split on one series gave MAE 18.20 against 21.19 on the honest holdout, which shows the leak a random split hides.

Act 2, one global LightGBM (target is the ratio to a seasonal level, absolute-error loss, 100 rounds, every feature at least 92 days old, set-up chosen on 2016-10-01 to 2016-12-31): holdout mean MAE 5.79 against 8.35 (seasonal naive 364) and 7.09 (smoothed last year times growth). It beats seasonal naive 364 on 500 of 500 series and the smooth benchmark on 497 of 500. A rough Poisson noise floor is 5.74 (an assumption), so little room remains. A 7-day origin scored 5.78.

Act 3, forecast to a weekly order (a weekly order per store and item, Monday to Sunday, 13 whole weeks from 2017-10-02, no stock carried over; the order buffer is fixed on the 2016 window before 2017 is scored):

- Weekly MAPE: LightGBM 4.74, smooth benchmark 5.97, seasonal naive 364 7.28. Weekly error is lower in percent than the daily 12.87 because daily noise cancels in a weekly sum; the two are not comparable.
- Assumed cost per series per week with the buffer (units of one left-over unit), LightGBM, smooth, seasonal naive: 1 to 1: 15.84, 20.29, 26.57. 3 to 1: 25.72, 32.79, 44.08. 9 to 1: 36.09, 46.29, 64.54. LightGBM saves about 22 percent against the smooth benchmark at 3 to 1 (21.6 percent at a 92-day lead time).
- At 3 to 1 LightGBM orders leave 2.00 units short and 19.71 over per series-week, fill rate 99.5 percent. Without the buffer: 6.87 short, 8.79 over, fill 98.2 percent. At 1 to 1 the buffer slightly hurts LightGBM (15.66 without, 15.84 with).
- 80 percent weekly interval coverage on 2017: LightGBM 81.9, smooth 80.2, seasonal naive 74.0.
- Lead time of 7, 28, 56 and 92 days: LightGBM weekly MAPE stays between 4.3 and 5.6 across the 13 weeks, and its saving over smooth at 3 to 1 is 23.4, 23.4, 22.6 and 21.6 percent, never under 10 percent. Nothing beyond 92 days was tested.
- If the true shortage were 20 percent worse than recorded sales show (a made-up factor), the saving rises from 21.6 to 23.6 percent.

Limitations: costs are assumed; sales are not demand (a sell-out hides what customers wanted, so every shortage is a floor); one holdout quarter and one origin at the year end, with a buffer fitted on one earlier year, so staleness cannot be separated from the December calendar.

## Run

1. Get `train.csv` into `data/` (see DATA.md; it is not redistributed here).
2. `pip install -r requirements.txt`
3. Execute `notebooks/act1_decomposition_baseline.ipynb`, `act2_forecast_model.ipynb`, `act3_forecast_to_order.ipynb` in order, from `notebooks/` or the repo root. Act 2 takes about 70 seconds and Act 3 about 35 seconds on a multi-core CPU. The `*_executed.ipynb` files are saved runs with outputs.
4. Without the data, `DEMAND_SMOKE=1` runs Act 1 on synthetic data of the same shape to check the code; those numbers mean nothing.

Figures and result files are written to `outputs/`.

## Licence

MIT, see LICENSE. The Kaggle data is under the competition rules and is not included.
