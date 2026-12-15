# Critique and Revision Log: CRISP-DM Project

This log records the AI-assisted critique required by the assignment brief. Each section of the project was reviewed by an AI critic over two rounds, and every revision was implemented in the notebook and re-executed before the next round. The critic's claims were checked against the executed results; critic suggestions that could not be verified were not adopted.

**Critic model:** Claude (Anthropic). **Date of revision:** December 2026.

**Critic prompt (persona as specified in the brief):**

> You are a world-renowned speaker and authority on CRISP-DM who has written many award-winning books on the methodology. Review the following section of a student's CRISP-DM project. Check it against every generic task and output in the CRISP-DM 1.0 reference model for this phase. Identify missing tasks, unsupported claims, methodological errors, and places where the evidence does not support the conclusion. Be specific and cite the line or number you object to. Do not rewrite the work; list the problems in order of severity.

Status key: **Fixed** = implemented and re-executed · **Accepted** = acknowledged as a limitation and documented · **Rejected** = not adopted, with reason.

---

## Phase 1 — Business Understanding

**Round 1 findings**

| # | Finding | Status | Revision |
|---|---|---|---|
| 1.1 | The *Assess situation* task is incomplete: there is no inventory of resources, no terminology, and no cost–benefit discussion. | Fixed | Added resource inventory, terminology table, and qualitative cost–benefit statement (Report §1.2; notebook §1.2) |
| 1.2 | Risks are listed without contingencies. CRISP-DM asks for both. | Fixed | Risk table now pairs each risk with a contingency and the section that implements it |
| 1.3 | "Destination known at request time" is mentioned as a risk but never tested, even though the whole feature set depends on it. | Fixed | Recorded as an explicit assumption and tested by ablation in Modeling (§4.4) |
| 1.4 | Business success criteria and data-mining success criteria are mixed in one table. | Fixed | Separated: business criteria in §1.1, data-mining criteria in §1.3 |
| 1.5 | No uncertainty criterion, although the original constraints list says a point prediction alone is incomplete. | Fixed | Added "empirical prediction interval with measured June coverage" as a data-mining success criterion |

**Round 2 findings**

| # | Finding | Status |
|---|---|---|
| 1.6 | The cost–benefit analysis is qualitative only. | Accepted — the data contains no cost information; stated explicitly |

## Phase 2 — Data Understanding

**Round 1 findings**

| # | Finding | Status | Revision |
|---|---|---|---|
| 2.1 | The four generic tasks (collect, describe, explore, verify) are merged into one narrative, so it is unclear that each was done. | Fixed | Notebook §2.1–2.4 now produces one output per task |
| 2.2 | The report gives "14 columns" for the raw data; the source has 11. The extra three are derived. | Fixed | Quality summary now reports the 11 source columns |
| 2.3 | Trips under 60 s (later excluded) are not counted in the quality report. | Fixed | Added to the domain checks (1,162 trips) |
| 2.4 | The figures are not tied to decisions. | Fixed | Each figure caption now states the decision it motivated |

**Round 2 findings:** none.

## Phase 3 — Data Preparation

**Round 1 findings**

| # | Finding | Status | Revision |
|---|---|---|---|
| 3.1 | *Integrate data* is not addressed. | Fixed | Documented as not required (single source), with future integration listed in next steps |
| 3.2 | The leakage check is a printed message, not an enforced rule. | Fixed | Replaced with an `assert` that stops execution on overlap |
| 3.3 | No evidence that the engineered distance relates to the target. | Fixed | Spearman correlation (0.793) reported |

**Round 2 findings**

| # | Finding | Status |
|---|---|---|
| 3.4 | The 60 s and 7,200 s bounds are not justified by a sensitivity analysis. | Accepted — documented as population definitions, not claims of impossibility |

## Phase 4 — Modeling

**Round 1 findings**

| # | Finding | Status | Revision |
|---|---|---|---|
| 4.1 | No ablation: the report cannot say which features carry the improvement. | Fixed | Ablation added (Table 7): without haversine 0.3887; without cyclic time 0.3521; pickup-only 0.6720 |
| 4.2 | The parameter settings are not reported or justified. | Fixed | Listed in §4.1 and §4.3, with the statement that June was never used for tuning |
| 4.3 | The Ridge MAE of 4,883 s is reported without explanation and looks like a bug. | Fixed | Explained as a few extreme back-transformed predictions; median error shown for contrast |

**Round 2 findings**

| # | Finding | Status |
|---|---|---|
| 4.4 | Hyperparameters were chosen by judgement, not by a validation search. | Accepted — listed in Review of process (§5.2) |
| 4.5 | The pickup-only result (0.672) changes the conclusion and must appear in the summary. | Fixed — added to the report summary and the article |

## Phase 5 — Evaluation

**Round 1 findings**

| # | Finding | Status | Revision |
|---|---|---|---|
| 5.1 | No uncertainty estimate. | Fixed | Split-conformal 80% interval: trained Jan–Apr, calibrated May, tested June; coverage 79.9% |
| 5.2 | There is no explicit check against the business success criteria, so the reader cannot see which were met. | Fixed | Criteria table (Table 8) with Met / Partly / No |
| 5.3 | The *Review process* and *Determine next steps* tasks are missing. | Fixed | Added §5.2 and §5.3 |

**Round 2 findings**

| # | Finding | Status | Revision |
|---|---|---|---|
| 5.4 | Overall interval coverage is good, but per-band coverage is not, and the report should say so. | Fixed | Per-band coverage reported (57% for 1–5 min; 72% for 40–120 min); criterion marked "Partly" |
| 5.5 | Only one holdout month. | Accepted — documented as a limitation |

## Phase 6 — Deployment

**Round 1 findings**

| # | Finding | Status | Revision |
|---|---|---|---|
| 6.1 | The report states that HTTP integration was not executed; the deployment claim is therefore untested. | Fixed | Service tested over HTTP with FastAPI `TestClient`: health, two valid requests, one invalid request (HTTP 422) |
| 6.2 | No monitoring or maintenance plan. | Fixed | Monitoring table with triggers and actions; maintenance and rollback policy (§6.2) |
| 6.3 | The committed `model.joblib` fails to load under a newer scikit-learn, so the artifact is not reproducible. | Fixed | Version pinned in `requirements.txt`; the bundle now records the scikit-learn version; the notebook regenerates the artifact |
| 6.4 | The report quotes a 1,046 s example prediction without the request that produced it. | Fixed | Replaced with fully specified requests and their outputs |
| 6.5 | The *Review project* task is missing. | Fixed | Added §6.4 |

**Round 2 findings**

| # | Finding | Status |
|---|---|---|
| 6.6 | No load test, authentication, or security review. | Accepted — stated as required before production |

---

## Effect of the revisions on the conclusions

The headline metric did not change (June RMSLE 0.3508). Two conclusions were added. The model depends on knowing the destination, and the 80% interval under-covers short and long trips. The repository README's earlier claim that "critique logs in each project record unsupported claims" was not true at the time; this log and its SEMMA and KDD counterparts now make it true.
