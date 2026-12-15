# Data: NYC Taxi Trip Duration (200,000-trip sample)

| Item | Detail |
|---|---|
| File | `NYC_sample_200k.csv` (26.8 MB, committed) |
| Source | Kaggle competition *New York City Taxi Trip Duration*, `train.csv`: https://www.kaggle.com/c/nyc-taxi-trip-duration |
| Underlying data | 2016 NYC Yellow Cab trip records, NYC Taxi and Limousine Commission |
| Sample | 200,000 trips drawn from the competition training set; pickups 2016-01-01 to 2016-06-30 |
| Columns | `id`, `vendor_id`, `pickup_datetime`, `dropoff_datetime`, `passenger_count`, `pickup_longitude`, `pickup_latitude`, `dropoff_longitude`, `dropoff_latitude`, `store_and_fwd_flag`, `trip_duration` (target, seconds) |

The raw file must not be edited. All cleaning happens in the notebook and is recorded row by row in `artifacts/data_preparation/exclusion_audit.csv`.
