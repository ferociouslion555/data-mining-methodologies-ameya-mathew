# From Business Question to Deployed Prototype: A CRISP-DM Walkthrough on NYC Taxi Trip Duration

*Ameya Mathew · MS Software Engineering (Data Science), San José State University*

*Code, notebooks, and every artifact referenced below: [github.com/ferociouslion555/data-mining-methodologies-ameya-mathew](https://github.com/ferociouslion555/data-mining-methodologies-ameya-mathew/tree/main/crisp-dm-nyc-taxi)*

*▶ Video walkthrough (YouTube): [https://www.youtube.com/watch?v=P8jLDNBdcq8](https://www.youtube.com/watch?v=P8jLDNBdcq8) · Run it yourself: [Open in Colab](https://colab.research.google.com/github/ferociouslion555/data-mining-methodologies-ameya-mathew/blob/main/crisp-dm-nyc-taxi/notebooks/CRISP_DM_NYC_Taxi.ipynb)*

---

Most taxi trip-duration tutorials start with a CSV and end with a leaderboard score. That skips the two questions a real project has to answer: *who will use this prediction, and when is it good enough to ship?* The Cross-Industry Standard Process for Data Mining (CRISP-DM) forces both questions onto the page. This article walks through one complete CRISP-DM cycle on 200,000 New York City taxi trips, from the business problem to a FastAPI prediction service, and reports where the model fails as carefully as where it succeeds.

CRISP-DM defines six phases: Business Understanding, Data Understanding, Data Preparation, Modeling, Evaluation, and Deployment. The phases are iterative. In this project, the evaluation phase sent me back to the business definition more than once, and those loops are described below.

## 1. Business Understanding

### The problem

A passenger who requests a ride wants to know how long the trip will take. A dispatcher wants comparable estimates across vehicles. An operations analyst wants to know whether estimates are getting better or worse. An underestimate breaks a promise to the passenger; an overestimate makes the service look slow and distorts capacity planning.

The analytical task is therefore a supervised regression problem: predict `trip_duration` in seconds using only information available *at the moment the estimate is requested*. That last clause became the single most important constraint in the project.

### Stakeholders and the decision each one makes

| Stakeholder | Decision supported | Required output |
|---|---|---|
| Passenger | Is the expected arrival time acceptable? | ETA in minutes |
| Dispatcher | Which vehicle or service option to prioritize | Comparable duration estimates |
| Operations analyst | Is model performance improving? | Time- and segment-level error report |
| Model owner | Deploy, retrain, or roll back? | Evaluation, drift, and limitation evidence |

### Success criteria, fixed before any modeling

I wrote the criteria down before looking at a single model score, so that the evaluation could not be bent to fit the result.

| Dimension | Criterion |
|---|---|
| Modeling | Beat a transparent linear baseline on a held-out *future* period |
| Primary metric | Root mean squared logarithmic error (RMSLE), because a 5-minute error matters more on a 10-minute trip than on a 60-minute trip |
| Operational metric | Mean absolute error (MAE) and median absolute error in seconds |
| Generalization | Compare a random split with a chronological split |
| Trustworthiness | Report exclusions, leakage checks, segment errors, and unsupported claims |
| Deployment | A reproducible prediction contract and model card; no production-readiness claim without integration tests |

### Risks identified up front

The dataset contains no traffic, weather, road-closure, or event information, which are the obvious drivers of trip time. Coordinates may contain GPS defaults or errors. Random train/test splits can be optimistic because the same routes and hours appear in both partitions. Destination coordinates are only valid predictors when the destination is known at request time — true for app bookings, false for street hails.

## 2. Data Understanding

The sample contains 200,000 trips and 11 raw columns: trip ID, vendor ID, pickup and drop-off timestamps, passenger count, pickup and drop-off coordinates, a store-and-forward flag, and the target `trip_duration`. The data spans January 1 to June 30, 2016.

The quality audit was cleaner than expected on structural checks and messier on domain checks:

| Check | Result |
|---|---|
| Missing cells | 0 |
| Duplicate rows / duplicate trip IDs | 0 / 0 |
| Unparseable timestamps | 0 |
| Median duration | 663 s (11.05 min) |
| Mean duration | 954 s (15.90 min) |
| Maximum duration | 86,390 s (about 24 hours) |
| Trips ≥ 2 hours | 311 |
| Trips ≥ 80,000 s | 256 |
| Trips with 0 passengers | 10 |
| Pickups outside the NYC display window | 26 |

The gap between mean and median shows a heavy right tail. Figure 1 makes this concrete: on the raw scale almost every trip sits in one bar, while the log scale reveals an approximately bell-shaped distribution. This plot was the evidence for choosing RMSLE and for modeling `log1p(trip_duration)` instead of raw seconds.

![Figure 1](https://raw.githubusercontent.com/ferociouslion555/data-mining-methodologies-ameya-mathew/main/crisp-dm-nyc-taxi/artifacts/data_understanding/fig_01_duration_distribution.png)
*Figure 1. Trip duration on the raw scale (left) and the log1p scale (right).*

The 256 trips near 86,400 seconds are almost certainly meters left running for a full day rather than real journeys. I did not delete them at this stage. Data Understanding records evidence; Data Preparation makes decisions.

Figure 2 shows how trip volume and median duration move across the day. Volume bottoms out around 5:00, while median duration is lowest around 6:00 and peaks in the mid-afternoon. These patterns motivated hour-of-day features, but they are descriptive only — they do not show that the hour *causes* longer trips.

![Figure 2](https://raw.githubusercontent.com/ferociouslion555/data-mining-methodologies-ameya-mathew/main/crisp-dm-nyc-taxi/artifacts/data_understanding/fig_02_hourly_patterns.png)
*Figure 2. Trip volume (blue, left axis) and median duration (orange, right axis) by pickup hour.*

Figure 3 plots pickup and drop-off coordinates. The dense diagonal is Manhattan; the isolated cluster to the east corresponds to the JFK airport area. Pickups and drop-offs share a geography, which suggested that straight-line distance between them would be the most informative engineered feature.

![Figure 3](https://raw.githubusercontent.com/ferociouslion555/data-mining-methodologies-ameya-mathew/main/crisp-dm-nyc-taxi/artifacts/data_understanding/fig_03_spatial_density.png)
*Figure 3. Pickup (left) and drop-off (right) coordinate samples.*

## 3. Data Preparation

### Population rules

I defined the modeling population with three fixed rules, chosen before any model comparison:

- duration between 60 and 7,200 seconds (1 minute to 2 hours);
- passenger count between 1 and 8;
- valid timestamps and finite coordinates.

These rules excluded 1,473 records for duration and 4 for passenger count, keeping 198,523 of 200,000 rows (99.26%). Every row, retained or excluded, is written to `exclusion_audit.csv` with its reason and its quality flags. A reviewer can therefore reconstruct exactly which records were removed and why. The rules define the population the model is responsible for; they are not claims that each excluded trip is physically impossible.

### Feature engineering

| Feature | Rationale |
|---|---|
| `haversine_km` | Great-circle distance between pickup and drop-off; the strongest expected driver of duration |
| `pickup_hour`, `pickup_weekday`, `pickup_month` | Daily, weekly, and seasonal demand patterns |
| `hour_sin`, `hour_cos`, `weekday_sin`, `weekday_cos` | Cyclic encoding, so that 23:00 and 00:00 are close rather than 23 units apart |
| Raw coordinates, vendor, passenger count, store-and-forward flag | Retained as base predictors |

### The leakage check

`dropoff_datetime` is the most dangerous column in this dataset: subtracting the pickup time from it gives the target exactly. It is not known when a passenger requests an estimate. The preparation script writes an explicit predictor allowlist of 15 fields, and a check confirms that the allowlist has no overlap with `dropoff_datetime`, `trip_duration`, or `log_trip_duration`. The result, `predictor_target_overlap = none`, is saved in `preparation_summary.csv`.

## 4. Modeling

I compared two models trained on identical features with the same random seed:

- **Ridge regression** with standardized inputs, as a transparent baseline;
- **Histogram gradient boosting** (`HistGradientBoostingRegressor`), as the candidate.

Both models predict `log1p(trip_duration)`. Predictions are converted back with `expm1` and clipped at zero before scoring.

Each model was evaluated under two protocols. The random 80/20 split is the common tutorial setup. The chronological split trains on January through May and tests on June. The chronological split is the primary protocol, because the business use is predicting *future* trips.

| Model | Split | RMSLE | MAE (s) | Median AE (s) |
|---|---|---:|---:|---:|
| Ridge | Random 80/20 | 0.5385 | 4,882.7 | 209.4 |
| Gradient boosting | Random 80/20 | 0.3419 | 187.9 | 119.9 |
| Ridge | Jan–May → June | 0.5412 | 397.1 | 219.6 |
| Gradient boosting | Jan–May → June | **0.3508** | **203.6** | **127.7** |

*Table 1. Model comparison under both validation protocols.*

Two observations follow from Table 1. First, gradient boosting beats the baseline under both protocols, so the selection does not depend on the split. Second, the boosting model scores worse on the June holdout (0.3508) than on the random split (0.3419). That gap is the random-split optimism the business-understanding phase anticipated, and it is why June is the number I report.

The Ridge MAE of 4,882.7 seconds on the random split is not a typo. A linear model on the log scale can produce a few very large back-transformed predictions, and MAE on raw seconds is sensitive to them. The median error of 209 seconds shows that most Ridge predictions were reasonable; a handful were not.

### Which features matter? An ablation

The first critique round asked which features actually carry the improvement, and what happens when the destination is not known, as with a street hail. I refitted the June model with groups of features removed.

| Variant | Features | June RMSLE | MAE (s) |
|---|---:|---:|---:|
| Full feature set | 15 | 0.3508 | 203.6 |
| Without haversine distance | 14 | 0.3887 | 222.4 |
| Without cyclic time encodings | 11 | 0.3521 | 204.7 |
| Pickup-only (no destination) | 12 | **0.6720** | 418.4 |

*Table 2. Feature ablation on the June holdout.*

The engineered distance is worth about 0.04 RMSLE even though the raw coordinates remain. The cyclic encodings add almost nothing for a tree model, which recovers the same information from the raw hour. The last row changes the conclusion: without the destination, the model is worse than the Ridge baseline that has it. The "destination known at request time" assumption is not a detail. It decides whether this model is usable at all, and it restricts the model to booked trips.

## 5. Evaluation

A single aggregate metric can hide the failures that matter most to a stakeholder. I broke the June errors down by trip length, distance, and hour.

![Figure 4](https://raw.githubusercontent.com/ferociouslion555/data-mining-methodologies-ameya-mathew/main/crisp-dm-nyc-taxi/artifacts/evaluation/fig_04_evaluation_segments.png)
*Figure 4. June holdout: MAE by pickup hour (left) and signed residuals versus haversine distance (right).*

The segment analysis surfaced three findings:

1. **Short trips have the largest proportional error.** Trips of 1–5 minutes had RMSLE 0.4958. A 90-second error is small in absolute terms but large relative to a 3-minute trip.
2. **Long trips are systematically underpredicted.** For trips of 40–120 minutes, RMSLE was 0.4606 and the mean signed error was −670.3 seconds. The model tells these passengers they will arrive about 11 minutes earlier than they do. This is the most serious operational weakness, and the aggregate MAE of 203.6 seconds hides it.
3. **Afternoon trips are hardest.** MAE peaked at about 263 seconds at 16:00 and 258 seconds at 17:00 (Figure 4, left), which is consistent with — but does not prove — the effect of rush-hour traffic, a variable the dataset does not contain.

### How uncertain is an estimate?

A point estimate alone does not tell a passenger how much to trust it. I built a split-conformal 80% interval: train on January–April, measure the spread of log residuals on May, and apply that spread to June predictions, so June is never used. The interval runs from 0.68× to 1.53× the estimate. On June it contains 79.9% of actual durations, which is well calibrated overall. By band, coverage falls to 57% for 1–5 minute trips and 72% for 40–120 minute trips. The interval is least reliable exactly where the point estimate is weakest.

### Returning to Business Understanding

CRISP-DM's evaluation phase asks whether the model meets the *business* criteria, not just the statistical ones. The model meets the modeling criterion (it beats the baseline on future data). It does not yet meet an implicit business criterion: a passenger on a long airport run would receive a materially optimistic ETA. The honest conclusion is that this model is suitable for a prototype, and that long-trip and rush-hour behaviour must be addressed with traffic or route data before operational use.

Each phase was also reviewed by an AI critic over two rounds, and every change was re-executed (`reports/critique_log.md`). The ablation and the interval above both came from the first round. Its remaining objections stand: one June holdout is not evidence of year-round performance, and the hyperparameters were set by judgement rather than by a search.

## 6. Deployment

The deployment phase packages the model as a prediction service with an explicit contract.

`deployment/train_model.py` refits the selected model and serializes it, together with its feature allowlist and the `log1p` target declaration, to `model.joblib`. Bundling the feature list with the model ensures that the service cannot silently receive columns in a different order.

`deployment/app.py` is a FastAPI service with two endpoints:

- `GET /health` reports whether the model artifact loaded;
- `POST /predict` accepts a validated trip request and returns the estimate in seconds and minutes.

Input validation is handled by a Pydantic schema. Passenger count must be between 1 and 8, hour between 0 and 23, latitude between −90 and 90, and so on. The service rebuilds the haversine and cyclic features with the same formulas used in training, which keeps training and serving consistent.

```json
POST /predict
{
  "pickup_latitude": 40.7614, "pickup_longitude": -73.9776,
  "dropoff_latitude": 40.6413, "dropoff_longitude": -73.7781,
  "passenger_count": 1, "pickup_hour": 17, "pickup_weekday": 4, "pickup_month": 6
}
```

I exercised the service over HTTP with FastAPI's test client. `/health` returned `model_loaded: true`. The request above, a Friday 17:00 trip from Midtown to JFK, returned 4,169 seconds (69.5 minutes). A request with `passenger_count: 0` and `pickup_hour: 25` was rejected with HTTP 422 before it reached the model. Given the long-trip underprediction found in evaluation, an airport estimate like this one should be read as a likely lower bound. A model card (`deployment/model_card.md`) states the intended use, metrics, and limitations.

One practical lesson: a pickled scikit-learn model is tied to the library version that produced it. My first `model.joblib` would not load under a newer scikit-learn, and newer versions also shift tree-model results in the fourth decimal place. The project now pins `scikit-learn<1.8` in `requirements.txt` and stores the version inside the model bundle. The deployment phase also includes a monitoring plan with explicit triggers: weekly RMSLE above 0.40, mean signed error on trips over 40 minutes below −900 s, input drift on distance and hour, and interval coverage below 75%.

The service is labelled a *prototype*. A systematic malformed-input test suite, load and latency tests, monitoring for drift, a security review, and a rollback procedure are all required before it could serve real passengers. Listing these gaps is part of the deployment phase, not an admission that it was skipped.

## What CRISP-DM Changed About This Project

Four decisions in this project came directly from the methodology rather than from modeling instinct:

- **The chronological split** came from the business statement that the model predicts future trips. Without that statement, the random-split score of 0.3419 would have been reported.
- **The leakage allowlist** came from defining what is known *at request time*. That definition removed `dropoff_datetime` before any model had a chance to exploit it.
- **The long-trip finding** came from evaluating against stakeholders rather than against a leaderboard. A passenger on a 60-minute trip does not experience the average error.
- **The destination dependency** came from testing an assumption that Business Understanding had written down. Without the ablation, the model would have looked suitable for any taxi request.

CRISP-DM is sometimes criticized as documentation overhead. In this project the documentation was where the important decisions were made.

## Reproduce It

The complete project runs in one notebook: [open it in Colab](https://colab.research.google.com/github/ferociouslion555/data-mining-methodologies-ameya-mathew/blob/main/crisp-dm-nyc-taxi/notebooks/CRISP_DM_NYC_Taxi.ipynb) and choose *Runtime → Run all*. It takes about two minutes. To run the API locally:

```bash
git clone https://github.com/ferociouslion555/data-mining-methodologies-ameya-mathew.git
cd data-mining-methodologies-ameya-mathew
pip install -r requirements.txt
cd crisp-dm-nyc-taxi/deployment
python train_model.py
uvicorn app:app --reload    # then open http://127.0.0.1:8000/docs
```

*Video walkthrough: [watch on YouTube](https://www.youtube.com/watch?v=P8jLDNBdcq8)*

*This is the first of three articles applying CRISP-DM, SEMMA, and KDD to different datasets. The companion articles cover [SEMMA on student performance](https://medium.com/@ameya.mathew/sample-explore-modify-model-assess-predicting-student-outcomes-with-semma-484bf19cad54) and [KDD on online retail transactions](https://medium.com/@ameya.mathew/from-541-909-transactions-to-actionable-knowledge-a-kdd-process-case-study-in-online-retail-3f9f4b89df99).*

**Tags:** Data Science · CRISP-DM · Machine Learning · MLOps · Python
