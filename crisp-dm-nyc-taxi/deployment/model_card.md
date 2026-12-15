# Model card: NYC taxi trip-duration prototype

| Field | Value |
|---|---|
| Model | `HistGradientBoostingRegressor` (250 iterations, learning rate 0.08, 31 leaves, L2 = 1.0, seed 42) |
| Target | `log1p(trip_duration)`; predictions returned in seconds and minutes |
| Training data | 166,632 cleaned trips, 2016-01-01 to 2016-05-31, from the Kaggle NYC Taxi Trip Duration sample |
| Features | 15 request-time features, including pickup and drop-off coordinates and haversine distance (`model.joblib` stores the list) |
| Library | scikit-learn 1.7 (version stored in the bundle) |
| Intended use | Educational prototype of an ETA service for **booked trips with a known destination** |
| Out of scope | Street hails (no destination): RMSLE 0.672, worse than the baseline; any operational dispatch |

## Performance (June 2016 holdout, 31,891 trips)

| Metric | Value |
|---|---|
| RMSLE / MAE / median absolute error | 0.3508 / 203.6 s / 127.7 s |
| Mean signed error, trips of 40–120 min | −670 s (underpredicts) |
| 80% interval (0.68×–1.53× of the estimate) | 79.9% coverage overall; 57.1% for 1–5 min trips; 72.3% for 40–120 min trips |

## Limitations

The model covers a single six-month period of 2016 and has no traffic, weather, or event data. It underpredicts long trips, and its interval under-covers the shortest and longest trips. It has not passed load, security, or rollback testing. The monitoring plan is in `reports/CRISP_DM_Report.md` §6.2.
