# demand-forecasting

26.05 of the Data Science Portfolio: store item demand, decomposition and an honest baseline (Act 1). Act 2 fits one global LightGBM model on the same holdout (`notebooks/act2_forecast_model.ipynb`, same data file, `pip install -r requirements.txt` plus `lightgbm`).

Run: put `train.csv` in `data/` (see DATA.md), `pip install -r requirements.txt`, then execute `notebooks/act1_decomposition_baseline.ipynb` top to bottom. Without the file, `DEMAND_SMOKE=1` runs the code on synthetic data of the same shape to check it works; those numbers mean nothing.
