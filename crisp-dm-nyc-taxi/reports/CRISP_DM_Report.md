# CRISP-DM Report: NYC Taxi Trip Duration

Student: Ameya Mathew
SJSU ID: 019110936
Course: CMPE 255 Data Mining, Fall 2026

Executable version: [`notebooks/CRISP_DM_NYC_Taxi.ipynb`](../notebooks/CRISP_DM_NYC_Taxi.ipynb) · Critique and revision history: [`critique_log.md`](critique_log.md) · Adversarial review: [`hostile_review.md`](hostile_review.md)

## Summary

This report follows one project through all six phases of the Cross-Industry Standard Process for Data Mining (CRISP-DM) and covers each of the phases' generic tasks. The business problem is estimating taxi trip duration at request time. On a chronological holdout (train January–May 2016, test June 2016), a histogram gradient-boosting model reached a root mean squared logarithmic error (RMSLE) of 0.3508, against 0.5412 for a Ridge baseline. Evaluation by stakeholder segment found that trips of 40–120 minutes are underpredicted by about 11 minutes on average. An ablation showed that the model depends heavily on knowing the destination. The model is deployed as a FastAPI prototype with a documented input contract, an 80% prediction interval, and a monitoring plan. It is not recommended for production until the long-trip bias is addressed.

Table 1 maps each generic task to the section that addresses it.

| Phase | Generic tasks | Section |
|---|---|---|
| Business Understanding | Determine business objectives · Assess situation · Determine data-mining goals · Produce project plan | §1.1–1.4 |
| Data Understanding | Collect initial data · Describe data · Explore data · Verify data quality | §2.1–2.4 |
| Data Preparation | Select data · Clean data · Construct data · Integrate data · Format data | §3.1–3.5 |
| Modeling | Select modeling technique · Generate test design · Build model · Assess model | §4.1–4.4 |
| Evaluation | Evaluate results · Review process · Determine next steps | §5.1–5.3 |
| Deployment | Plan deployment · Plan monitoring and maintenance · Produce final report · Review project | §6.1–6.4 |

*Table 1. CRISP-DM generic tasks and where they are addressed.*

## 1. Business Understanding

### 1.1 Determine business objectives

**Background.** A taxi or ride-hailing service shows an estimated trip duration before or at pickup. Passengers use it to decide whether a trip is acceptable, and dispatchers use it to compare vehicles and plan capacity. An underestimate breaks a promise to the passenger; an overestimate makes the service appear slow and distorts capacity plans.

**Business objective.** Give passengers and dispatchers a trip-duration estimate that is accurate enough to plan around, using only information available when the estimate is requested.

| Stakeholder | Decision supported | Required output |
|---|---|---|
| Passenger | Whether the expected arrival time is acceptable | ETA in minutes |
| Dispatcher | Which vehicle or service option to prioritize | Comparable duration estimates |
| Operations analyst | Whether estimate quality is improving | Time- and segment-level error report |
| Model owner | Whether to deploy, retrain, or roll back | Evaluation, drift, and limitation evidence |

*Table 2. Stakeholders and the decisions the model supports.*

**Business success criteria.** (i) Estimates are better than a simple, explainable baseline on trips from a later period than the training data. (ii) No stakeholder group suffers a large systematic bias hidden by the aggregate metric. (iii) The service has a documented and validated input contract.

### 1.2 Assess situation

**Inventory of resources.** The data is a 200,000-trip sample of the Kaggle *NYC Taxi Trip Duration* training set, covering January–June 2016. The software is Python with pandas, scikit-learn, matplotlib and seaborn, FastAPI, and joblib. Compute is a Google Colab CPU runtime or a laptop; no GPU is needed. Personnel is one analyst. Generative AI was used as a reviewer (see `critique_log.md`), and every result it influenced was re-executed.

**Requirements, assumptions, and constraints.** Predictors must be known when the estimate is requested. The destination is assumed to be known at request time, which holds for app bookings but not for street hails; §4.4 tests how much the model depends on this assumption. The sample is assumed to represent the period it covers and no other. No traffic, weather, road-closure, or event data is available.

**Risks and contingencies.**

| Risk | Contingency |
|---|---|
| Target leakage through `dropoff_datetime` | Explicit predictor allowlist with an automated overlap assertion (§3.5) |
| Optimistic random-split validation | Chronological Jan–May → June holdout as the primary protocol (§4.2) |
| Erroneous GPS or meter records | Auditable exclusion rules with per-row reasons (§3.2) |
| Aggregate metric hides subgroup failure | Segment evaluation by hour, distance, and duration (§5.1) |
| Pickled model breaks across library versions | Version pin in `requirements.txt`; library version stored in the model bundle (§6.1) |

*Table 3. Risks and contingencies.*

**Terminology.** *RMSLE* is the root mean squared logarithmic error, which penalizes relative error. *MAE* is the mean absolute error in seconds. *Haversine distance* is the great-circle distance between pickup and drop-off. A *chronological holdout* trains on earlier months and tests on a later one. *Leakage* is the use of information at training time that would not exist at prediction time.

**Costs and benefits.** The data has no cost information, so a monetary analysis is not possible. Qualitatively, an underestimate is treated as costlier than an overestimate of the same size, because a missed ETA damages trust more than a conservative one. This asymmetry is why signed error is reported alongside absolute error.

### 1.3 Determine data-mining goals

The data-mining goal is supervised regression: predict `trip_duration` in seconds from request-time features. The data-mining success criteria are listed in Table 4.

| Dimension | Criterion |
|---|---|
| Primary metric | RMSLE on the June holdout, lower than the Ridge baseline |
| Operational metrics | MAE and median absolute error in seconds |
| Generalization | Report both random and chronological splits; the chronological result is the headline |
| Subgroup behaviour | RMSLE and mean signed error by hour, distance band, and duration band |
| Uncertainty | An empirical prediction interval with measured June coverage |

*Table 4. Data-mining success criteria, fixed before modeling.*

### 1.4 Produce project plan

The plan proceeds through Data Understanding (quality report, Figures 1–3), Data Preparation (exclusion audit, features, leakage check), Modeling (two models under two protocols, plus ablation), Evaluation (segments, intervals, criteria check, process review), and Deployment (model artifact, tested API, monitoring plan). As the initial assessment of techniques, Ridge regression was chosen as a transparent linear baseline. Histogram gradient boosting was chosen because it captures non-linear interactions between distance, time, and location, trains quickly on 200,000 rows, and needs no scaling. Both models are fitted on `log1p(trip_duration)`, which aligns the training loss with the RMSLE objective.

## 2. Data Understanding

### 2.1 Collect initial data

The file `data/NYC_sample_200k.csv` contains 200,000 trips and 11 columns: trip ID, vendor ID, pickup and drop-off timestamps, passenger count, pickup and drop-off coordinates, a store-and-forward flag, and `trip_duration`. It loaded without errors, and every timestamp parsed. No other sources were integrated.

### 2.2 Describe data

Pickups range from 1 January to 30 June 2016. Duration ranges from 1 s to 86,390 s, with a median of 663 s (11.05 min) and a mean of 954 s (15.90 min). Passenger counts range from 0 to 6. `dropoff_datetime` was classified as target-derived at this stage: subtracting the pickup time from it gives the target exactly.

### 2.3 Explore data

Figure 1 (`artifacts/data_understanding/fig_01_duration_distribution.png`) shows a heavy right tail on the raw scale and a near-symmetric distribution on the log scale. This motivated the log target and RMSLE. Figure 2 (`fig_02_hourly_patterns.png`) shows trip volume lowest around 05:00, and median duration lowest around 06:00 and highest in mid-afternoon. Figure 3 (`fig_03_spatial_density.png`) shows Manhattan and a separate cluster at JFK airport, which suggested that the distance between pickup and drop-off would be the strongest engineered feature. All three figures are descriptive and do not establish causes.

### 2.4 Verify data quality

| Check | Result |
|---|---|
| Missing cells, duplicate rows, duplicate IDs, unparseable timestamps | 0, 0, 0, 0 |
| Trips under 60 s | 1,162 |
| Trips of 2 h or more | 311 |
| Trips of 80,000 s or more (≈ 24 h, meters left running) | 256 |
| Zero-passenger trips | 10 |
| Pickups outside the NYC display window | 26 |

*Table 5. Data quality report.*

The structural checks pass; the domain checks identify probable non-trips. They are documented here, and the decisions about them are made in Data Preparation.

## 3. Data Preparation

### 3.1 Select data

The modeling population is trips of 60–7,200 s with 1–8 passengers, valid timestamps, and finite coordinates. These rules define the population the model is responsible for. They do not claim that every excluded record is impossible. All columns except the target-derived `dropoff_datetime` were retained as candidate predictors.

### 3.2 Clean data

The rules are applied in a fixed order, and the first failing rule is recorded for each row in `artifacts/data_preparation/exclusion_audit.csv`, together with four quality flags. 1,473 rows were excluded for duration and 4 for passenger count, leaving 198,523 rows (99.26%).

### 3.3 Construct data

The derived attributes are haversine distance; pickup hour, weekday, and month; and sine/cosine encodings of hour and weekday. The rank correlation between haversine distance and duration is 0.793.

### 3.4 Integrate data

Not required: the project uses a single source table. Weather and traffic integration is listed as future work (§5.3).

### 3.5 Format data

The store-and-forward flag is encoded as 0/1, and the target is modeled as `log1p(trip_duration)`. A 15-field predictor allowlist is written to `predictor_allowlist.csv`. An assertion stops the notebook if the allowlist ever overlaps with `trip_duration`, `log_trip_duration`, or `dropoff_datetime`. The recorded overlap is `none`.

## 4. Modeling

### 4.1 Select modeling technique

Ridge regression (α = 1.0, standardized inputs) serves as the baseline, and histogram gradient boosting (250 iterations, learning rate 0.08, 31 leaves, L2 = 1.0) as the candidate. Both predict the log target; predictions are back-transformed with `expm1` and clipped at zero.

### 4.2 Generate test design

The test design has two protocols. A random 80/20 split (158,818 / 39,705 rows) is reported for comparison. A chronological split, training on January–May (166,632 rows) and testing on June (31,891 rows), is primary, because the business use is predicting future trips. June was never used for tuning or interval calibration.

### 4.3 Build model

| Model | Split | RMSLE | MAE (s) | Median AE (s) |
|---|---|---:|---:|---:|
| Ridge | Random 80/20 | 0.5385 | 4,882.7 | 209.4 |
| Gradient boosting | Random 80/20 | 0.3419 | 187.9 | 119.9 |
| Ridge | Jan–May → June | 0.5412 | 397.1 | 219.6 |
| Gradient boosting | Jan–May → June | **0.3508** | **203.6** | **127.7** |

*Table 6. Model comparison (`artifacts/modeling/model_comparison.csv`).*

### 4.4 Assess model

Gradient boosting beats the baseline under both protocols. Its June RMSLE is higher than its random-split RMSLE (0.3508 against 0.3419), which reflects the optimism of random splits. The Ridge MAE of 4,883 s on the random split is caused by a few extreme back-transformed predictions; its median error of 209 s shows that most of its predictions are reasonable.

An ablation (`artifacts/modeling/ablation_june.csv`) refits the June model with groups of features removed.

| Variant | Features | June RMSLE | MAE (s) |
|---|---:|---:|---:|
| Full feature set | 15 | 0.3508 | 203.6 |
| Without haversine distance | 14 | 0.3887 | 222.4 |
| Without cyclic time encodings | 11 | 0.3521 | 204.7 |
| Pickup-only (no destination) | 12 | 0.6720 | 418.4 |

*Table 7. Feature ablation on the June holdout.*

Haversine distance carries a measurable share of the improvement. The cyclic encodings add almost nothing for a tree model. Without the destination, the model is worse than the Ridge baseline that has it. The model is therefore valid only where the destination is known at request time.

## 5. Evaluation

### 5.1 Evaluate results

**Segment errors.** Short trips (1–5 min) have the highest relative error (RMSLE 0.496). Trips of 40–120 min have RMSLE 0.461 and a mean signed error of −670 s: these passengers are told they will arrive about 11 minutes earlier than they do. Hourly MAE peaks at 16:00–17:00, at about 263 s and 258 s (Figure 4, `artifacts/evaluation/fig_04_evaluation_segments.png`).

**Prediction interval.** A split-conformal interval was built by training on January–April and calibrating log residuals on May. The resulting 80% interval spans 0.68× to 1.53× the point estimate. On June it contains 79.9% of trips overall, but only 57.1% of 1–5 min trips and 72.3% of 40–120 min trips (`interval_coverage_june.csv`).

**Assessment against success criteria.**

| Criterion | Result | Met? |
|---|---|---|
| Beat the Ridge baseline on a later period | 0.3508 vs. 0.5412 | Yes |
| Random and chronological splits reported | 0.3419 vs. 0.3508 | Yes |
| No large hidden subgroup bias | 40–120 min trips underpredicted by ≈ 11 min | **No** |
| Uncertainty reported | 79.9% coverage overall; under-covers short and long trips | Partly |
| Validated input contract | Pydantic schema; HTTP 422 on invalid input (§6.1) | Yes |

*Table 8. Assessment of the model against the business and data-mining success criteria.*

### 5.2 Review process

The success criteria were fixed before modeling, June was isolated from tuning and calibration, the leakage rule is enforced in code, and every exclusion is traceable. Hyperparameters were set by judgement rather than by a validation search, only one holdout month exists, and the long-trip bias was found during evaluation rather than anticipated during Business Understanding. No external covariates, borough-level analysis, or cost-weighted loss was attempted.

### 5.3 Determine next steps

Production deployment is rejected because the long-trip bias violates a business criterion. Deployment as a documented prototype with an interval is accepted. The recommended next iteration adds traffic and route data, trains a quantile or asymmetric loss for long trips, and calibrates intervals per duration band. Any street-hail use requires a separate pickup-only model.

## 6. Deployment

### 6.1 Plan deployment

`deployment/train_model.py` (and §6 of the notebook) trains the selected model on January–May and saves `deployment/model.joblib`. The bundle contains the model, the feature allowlist, the target transform, the training period, and the scikit-learn version. `deployment/app.py` is a FastAPI service with `GET /health` and `POST /predict`. A Pydantic schema validates every field, and the service rebuilds the haversine and cyclic features with the training formulas. The service was tested over HTTP with FastAPI's `TestClient`. `/health` returned `model_loaded: true`. A Friday 17:00 trip from Midtown to JFK returned 4,169 s (69.5 min), and a short Midtown trip returned 605 s (10.1 min). A request with zero passengers and hour 25 was rejected with HTTP 422. Because of the long-trip bias, the airport estimate should be read as a likely lower bound.

### 6.2 Plan monitoring and maintenance

| Monitor | Trigger | Action |
|---|---|---|
| Weekly RMSLE on completed trips | > 0.40 | Investigate; retrain on the latest five months |
| Mean signed error, trips > 40 min | < −900 s | Escalate; consider quantile loss |
| Population stability index on `haversine_km`, `pickup_hour` | > 0.2 | Check upstream data; retrain if confirmed |
| Weekly 80% interval coverage | < 0.75 | Recalibrate on the latest month |
| HTTP 422 rate | > 1% | Review client contract |

*Table 9. Monitoring plan.*

Maintenance consists of monthly retraining on a rolling five-month window, keeping the previous `model.joblib` for rollback. Load testing, authentication, and security review are still required before production use.

### 6.3 Produce final report

The final deliverables are this report, the executable notebook, the artifacts under `artifacts/`, the model card (`deployment/model_card.md`), a Medium article (`articles/crisp-dm-nyc-taxi.md` in the repository root), and a video walkthrough.

### 6.4 Review project

The chronological split, the leakage rule, and the segment evaluation all followed from statements made in Business Understanding. The most important finding was a weakness, the long-trip bias, and it appeared only when evaluation was organized around stakeholders. The ablation showed that an unstated product assumption, a known destination, is essential to the model's accuracy. Finally, a serialized model depends on its library version, so version pinning belongs to deployment rather than being an afterthought.
