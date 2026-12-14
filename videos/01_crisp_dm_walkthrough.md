# Video 1 — CRISP-DM: NYC Taxi Trip Duration (target length 9–10 min)

**YouTube title:** CRISP-DM End-to-End: NYC Taxi Trip Duration, from Business Question to FastAPI | Ameya Mathew
**Visibility:** Unlisted (or Public)

**Before recording, have these open in tabs:**
1. GitHub repo → `crisp-dm-nyc-taxi/`
2. Colab → `notebooks/CRISP_DM_Complete.ipynb` (already run, outputs visible)
3. VS Code → `crisp-dm-nyc-taxi/` folder
4. Terminal in `crisp-dm-nyc-taxi/deployment` with the model trained (`python train_model.py`)
5. Browser tab ready for `http://127.0.0.1:8000/docs`

Narration is written to be spoken. Read it naturally and do not memorize it word for word.

---

### 0:00–0:40 · Introduction
**Screen:** GitHub repo root, README visible.

> Hi, I'm Ameya Mathew, a data science master's student at San José State. This is the first of three walkthroughs for my data mining methodologies project. In this one I apply CRISP-DM, all six phases, to predicting New York taxi trip duration, and I finish with a working prediction API. I'll show the code, the artifacts each phase produces, and the places where the model falls short.

**Action:** Click into `crisp-dm-nyc-taxi/`. Briefly show the folder layout: `analysis/`, `artifacts/`, `reports/`, `deployment/`, `notebooks/`.

> Each CRISP-DM phase has its own script in `analysis` and writes its evidence into a matching folder in `artifacts`, so every number I mention can be traced to a file.

### 0:40–2:00 · Phase 1: Business Understanding
**Screen:** `reports/CRISP_DM_Report.md`, scroll to the stakeholder table and success-criteria table.

> I started with the business question rather than the data. A passenger wants an ETA; a dispatcher wants comparable estimates; a model owner has to decide whether to deploy. The prediction has to use only what's known *when the estimate is requested*. That one sentence drives most of the decisions later.

> I fixed the success criteria before training anything. The primary metric is RMSLE, because a five-minute error on a ten-minute trip is worse than on an hour-long trip. The model has to beat a linear baseline on a *future* month, not just on a random split.

**Point at:** the risks list (no traffic/weather data; destination known only for booked trips).

### 2:00–3:30 · Phase 2: Data Understanding
**Screen:** Colab, Data Understanding section. Scroll to the quality summary output.

> Two hundred thousand trips, January to June 2016. Structurally it's clean: no missing values, no duplicates. But the domain checks show problems: 256 trips of around 24 hours, which are almost certainly meters left running, ten trips with zero passengers, and 26 pickups outside New York.

**Screen:** `fig_01_duration_distribution.png`

> The mean is 15.9 minutes but the median is 11. On a raw scale everything sits in one bar; on a log scale it's roughly bell-shaped. That's why I model log duration and score with RMSLE.

**Screen:** `fig_02_hourly_patterns.png`, then `fig_03_spatial_density.png`

> Trip volume and median duration follow the day. And the coordinates show Manhattan plus a separate cluster out at JFK, which tells me distance between pickup and drop-off is going to matter.

> At this stage I only recorded the problems. Nothing has been deleted yet.

### 3:30–5:00 · Phase 3: Data Preparation
**Screen:** VS Code, `analysis/data_preparation.py`. Highlight the filter rules.

> Here are the population rules: durations from one minute to two hours, one to eight passengers, valid timestamps and coordinates. That keeps 198,523 rows, which is 99.3%.

**Screen:** `artifacts/data_preparation/exclusion_audit.csv` in GitHub.

> Every row is listed here with the reason it was kept or excluded, so anyone can check exactly what I removed.

**Screen:** Back to code, show the haversine and sine/cosine feature lines.

> The main engineered feature is haversine distance. The hour and weekday are cyclic-encoded so that 11 p.m. and midnight end up next to each other.

**Screen:** `predictor_allowlist.csv` and `preparation_summary.csv` showing `predictor_target_overlap,none`.

> This is the leakage check. Drop-off time minus pickup time *is* the target, so drop-off time can never be a predictor. The script writes an explicit allowlist and verifies there's no overlap with the target.

### 5:00–6:15 · Phase 4: Modeling
**Screen:** `analysis/modeling.py`, show the two models and the two split definitions.

> I compared Ridge regression as a transparent baseline with histogram gradient boosting. Both predict log duration with the same features and the same seed. I evaluated each two ways: a random 80/20 split, and training on January through May and testing on June.

**Screen:** `artifacts/modeling/model_comparison.csv`

> Gradient boosting wins under both protocols. On June it reaches RMSLE 0.351 and a median error of about two minutes. It's worse on June than on the random split, 0.351 against 0.342. That gap is the optimism you get from random splits, and it's why I report June.

### 6:15–7:45 · Phase 5: Evaluation
**Screen:** `fig_04_evaluation_segments.png`

> The average error hides things, so I broke it down. Error peaks around 4 and 5 p.m., which is consistent with rush hour, though the data has no traffic information to confirm that.

**Screen:** `segment_metrics.csv`, highlight the `40-120 min` row.

> This row matters most. For trips over 40 minutes, the model underpredicts by about eleven minutes on average. Someone going to the airport gets an ETA that's too optimistic.

**Screen:** `reports/hostile_review.md`

> I also had the work critiqued adversarially. The main objections were: one holdout month, no prediction intervals, no ablation, and destination features that only work for booked trips. So the conclusion is that the model beats the baseline and is fine for a prototype, but it isn't ready for real dispatch.

### 7:45–9:30 · Phase 6: Deployment (live demo)
**Screen:** VS Code, `deployment/app.py`. Show the Pydantic schema, then the `/predict` function.

> For deployment, the trained model is saved together with its feature list. The FastAPI app validates the input and rebuilds the features with the same formulas used in training.

**Screen:** Terminal. Run:
```bash
uvicorn app:app --reload
```
**Screen:** Browser → `http://127.0.0.1:8000/docs`. Expand `GET /health` → Execute.

> Health check: the model is loaded.

**Action:** Expand `POST /predict` → Try it out → paste:
```json
{"pickup_latitude": 40.7614, "pickup_longitude": -73.9776,
 "dropoff_latitude": 40.6413, "dropoff_longitude": -73.7781,
 "passenger_count": 1, "pickup_hour": 17, "pickup_weekday": 4, "pickup_month": 6}
```
> This is Midtown to JFK on a Friday at 5 p.m. The model says about 68 minutes. Since we know it underpredicts long trips, I'd treat this as a lower bound.

**Action:** Change `passenger_count` to `0` and `pickup_hour` to `25` → Execute → show the 422 response.

> Invalid input gets rejected before it ever reaches the model.

**Screen:** `deployment/model_card.md`

> The model card lists the intended use and the limitations. Load testing, monitoring and rollback would all still be needed before production.

### 9:30–10:00 · Close
**Screen:** Medium article (or repo README).

> So: CRISP-DM made me write down who the prediction is for, and that decided the validation split, the leakage rule and the most important finding. The full write-up is on Medium, linked below, and all the code is on GitHub. Thanks for watching.

---

**YouTube description (paste):**
```
End-to-end CRISP-DM project on 200,000 NYC taxi trips: business understanding, data understanding, auditable data preparation, leakage-safe modeling (Ridge vs. histogram gradient boosting), segment-level evaluation, and a FastAPI deployment prototype.

GitHub: https://github.com/ferociouslion555/data-mining-methodologies-ameya-mathew/tree/main/crisp-dm-nyc-taxi
Medium article: <paste link>

0:00 Introduction
0:40 Business Understanding
2:00 Data Understanding
3:30 Data Preparation
5:00 Modeling
6:15 Evaluation
7:45 Deployment demo
9:30 Summary
```
