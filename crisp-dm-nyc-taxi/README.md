# CRISP-DM: NYC Taxi Trip Duration

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ferociouslion555/data-mining-methodologies-ameya-mathew/blob/main/crisp-dm-nyc-taxi/notebooks/CRISP_DM_NYC_Taxi.ipynb)

**Objective.** Estimate taxi trip duration at request time, for passengers and dispatchers. **Data.** 200,000-trip sample of the Kaggle *NYC Taxi Trip Duration* training set, January–June 2016 ([`data/README.md`](data/README.md)).

## Phases and outputs

| Phase | What was done | Key evidence |
|---|---|---|
| 1. Business Understanding | Objectives, stakeholders, resources, assumptions, risks, terminology, success criteria, plan | Notebook §1; report §1 |
| 2. Data Understanding | Collection, description, exploration (Figures 1–3), quality report | `artifacts/data_understanding/` |
| 3. Data Preparation | Population rules with a per-row audit; haversine and cyclic features; enforced leakage check | `artifacts/data_preparation/` |
| 4. Modeling | Ridge vs. histogram gradient boosting; random and chronological splits; ablation | `artifacts/modeling/` |
| 5. Evaluation | Segment errors (Figure 4), split-conformal 80% interval, criteria check, process review | `artifacts/evaluation/` |
| 6. Deployment | Model bundle, FastAPI service tested over HTTP, monitoring plan, project review | `deployment/` |

## Results

| Model | June-holdout RMSLE | MAE (s) |
|---|---:|---:|
| Ridge baseline | 0.5412 | 397.1 |
| Histogram gradient boosting | **0.3508** | **203.6** |

Trips of 40–120 minutes are underpredicted by about 670 s on average. Without destination features, RMSLE rises to 0.672, so the model is valid only for trips with a known destination (app bookings). The 80% prediction interval covers 79.9% of June trips overall, but fewer of the shortest and longest trips. The service is a documented prototype and is not production-ready.

## Files

| Path | Content |
|---|---|
| `notebooks/CRISP_DM_NYC_Taxi.ipynb` | Complete executed notebook (all six phases) |
| `reports/CRISP_DM_Report.md` | Detailed report, organized by CRISP-DM generic task |
| `reports/critique_log.md` | AI critique, two rounds per phase, and the revisions made |
| `reports/hostile_review.md` | Adversarial review of the claims |
| `analysis/*.py` | Phase scripts (same steps as the notebook) |
| `deployment/` | `train_model.py`, `app.py`, `model.joblib`, `model_card.md` |
