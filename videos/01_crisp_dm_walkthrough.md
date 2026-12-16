# Video 1 — CRISP-DM: NYC Taxi Trip Duration (target length 10–11 min)

**YouTube title:** CRISP-DM End-to-End: NYC Taxi Trip Duration, from Business Question to FastAPI | Ameya Mathew
**Visibility:** Unlisted (or Public)

**Before recording, have these open:**
1. Colab: `crisp-dm-nyc-taxi/notebooks/CRISP_DM_NYC_Taxi.ipynb` (click the badge in the repo README → *Runtime → Run all*, and wait until it finishes, about 2 min)
2. GitHub repo, `crisp-dm-nyc-taxi/` folder
3. *(Optional, for the live API demo)* a terminal in `crisp-dm-nyc-taxi\deployment` with `python train_model.py` already run

The narration is written to be spoken. Read it naturally rather than word for word.

---

### 0:00–0:45 · Introduction
**Screen:** GitHub, repo README (the project table with three Colab badges).

> Hi, I'm Ameya Mathew, a data science master's student at San José State. This is the first of three walkthroughs for my data mining methodologies project. Here I take one project through all six phases of CRISP-DM, predicting New York taxi trip duration, and I finish with a tested prediction API.

**Action:** Open `crisp-dm-nyc-taxi/` and point at the folders: `data`, `notebooks`, `analysis`, `artifacts`, `reports`, `deployment`.

> Everything for this project lives in this folder: the data, the notebook, every artifact each phase writes, the report, and a critique log. I'll work through the notebook in Colab.

### 0:45–2:15 · Phase 1: Business Understanding
**Screen:** Colab. Show the contents table at the top, then scroll through §1.

> The notebook is organized by CRISP-DM's generic tasks; each phase opens with a table of them. Business Understanding has four: business objectives, situation assessment, data-mining goals, and a project plan.

> The objective is an ETA that passengers and dispatchers can plan around, using only what's known *when the estimate is requested*. In the situation assessment, I list resources, assumptions, and risks, and each risk has a contingency. One assumption matters a lot later: that the destination is known at request time.

**Point at:** the data-mining success criteria table.

> I fixed the success criteria before training anything: RMSLE on a *future* month, segment errors, and a prediction interval.

### 2:15–3:45 · Phase 2: Data Understanding
**Screen:** §2.1–2.2: run output with 200,000 rows; the schema table with the `role` column.

> Two hundred thousand trips, January to June 2016. In the schema I've marked drop-off time as target-derived: drop-off minus pickup *is* the target, so it can never be a predictor.

**Screen:** Figure 1, then Figure 2, then Figure 3.

> Duration has a long right tail; on a log scale it's close to symmetric, which is why I use RMSLE. Volume and duration follow the day. And the map shows Manhattan plus a cluster at JFK, which points to distance as the key feature.

**Screen:** §2.4 quality tables.

> The structural checks are clean. The domain checks find 256 trips of about 24 hours, which look like meters left running. At this stage I only record them.

### 3:45–5:00 · Phase 3: Data Preparation
**Screen:** §3.1–3.2 output (`retained 198,523 of 200,000`).

> Population rules: one minute to two hours, one to eight passengers. That keeps 99.3% of rows, and every row's reason is saved in an audit file.

**Screen:** §3.3 (Spearman 0.793), then §3.5 the `assert` line.

> Distance correlates 0.79 with duration. And this is the leakage check. It's an `assert`, so if a target column ever gets into the feature list, the notebook stops.

### 5:00–6:45 · Phase 4: Modeling
**Screen:** §4.3 comparison table.

> Ridge as the baseline and gradient boosting as the candidate, each tested two ways. Boosting wins both. On June it reaches RMSLE 0.351 against 0.541. It's a bit worse on June than on a random split, which is the optimism random splits give you.

**Screen:** §4.5 ablation table.

> My AI critic asked which features actually matter, so I ran an ablation. Distance is worth about 0.04. The cyclic time features add almost nothing. But look at the last row: without the destination, RMSLE is 0.67, *worse than the baseline*. So the model only works for booked trips. The assumption from Phase 1 decides whether it's usable at all.

### 6:45–8:30 · Phase 5: Evaluation
**Screen:** §5.1 duration-band table; point at the `40-120 min` row. Then Figure 4.

> The average error hides the important failure. For trips over 40 minutes, the model underpredicts by about 11 minutes on average. Error also peaks at 4 and 5 p.m.

**Screen:** §5.1 interval coverage table.

> I added an 80% prediction interval, calibrated on May so June stays untouched. Overall it covers 79.9%, which is right on target, but only 57% for very short trips and 72% for long ones.

**Screen:** the criteria table with Met / Partly / No.

> Here's the check against my Phase 1 criteria. It beats the baseline, yes. No hidden subgroup bias, no. So the decision in §5.3 is to deploy as a prototype only, not to production.

### 8:30–10:15 · Phase 6: Deployment
**Screen:** §6.1 save cell, then the HTTP test output.

> The model is saved together with its feature list and the scikit-learn version. Then I test the FastAPI service with real HTTP requests. Health is OK. Midtown to JFK on a Friday at 5 p.m. comes back as about 69 minutes, which given the long-trip bias is a lower bound. And invalid input, zero passengers or hour 25, gets rejected with a 422.

**Optional live demo:** in the terminal run `uvicorn app:app --reload`, open `http://127.0.0.1:8000/docs`, and execute `/predict` with the JFK example.

**Screen:** §6.2 monitoring table.

> Deployment also means a monitoring plan: what to watch, the trigger, and the action. Weekly RMSLE, long-trip bias, input drift, interval coverage.

### 10:15–11:00 · Close
**Screen:** `reports/critique_log.md` on GitHub, briefly; then the Medium article.

> Every phase went through two rounds of AI critique, and the log records what changed. CRISP-DM made me write down who the prediction is for, and that decided the validation split, the leakage rule, the ablation, and the most important finding. The full write-up is on Medium, linked below. Thanks for watching.

---

**YouTube description (paste):**
```
CRISP-DM end to end on 200,000 NYC taxi trips: business understanding, data understanding, auditable data preparation, leakage-safe modeling (Ridge vs. histogram gradient boosting), feature ablation, segment-level evaluation with prediction intervals, and a FastAPI deployment tested over HTTP.

Colab notebook: https://colab.research.google.com/github/ferociouslion555/data-mining-methodologies-ameya-mathew/blob/main/crisp-dm-nyc-taxi/notebooks/CRISP_DM_NYC_Taxi.ipynb
GitHub: https://github.com/ferociouslion555/data-mining-methodologies-ameya-mathew/tree/main/crisp-dm-nyc-taxi
Medium article: (link coming soon)

0:00 Introduction
0:45 Business Understanding
2:15 Data Understanding
3:45 Data Preparation
5:00 Modeling and ablation
6:45 Evaluation
8:30 Deployment
10:15 Summary
```
