# Critique and Revision Log: SEMMA Project

This log records the AI-assisted critique required by the assignment brief. Each SEMMA stage was reviewed over two rounds. Revisions were implemented in the notebook and re-executed before the next round, and the critic's claims were checked against the executed output.

**Critic model:** Claude (Anthropic). **Date of revision:** December 2026.

**Critic prompt (persona as specified in the brief):**

> You are a world-renowned speaker and authority on data-mining methodology, including SAS's SEMMA process, and have written many award-winning books on the topic. Review the following stage of a student's SEMMA project. Check it against what this stage should accomplish in SEMMA and in SAS Enterprise Miner practice. Identify missing tasks, unsupported claims, methodological errors, and conclusions the evidence does not support. Be specific and cite the number you object to. List problems in order of severity.

Status key: **Fixed** · **Accepted** (documented limitation) · **Rejected** (with reason).

---

## Methodology framing

| # | Finding | Status | Revision |
|---|---|---|---|
| 0.1 | The brief asks for SAS; the project uses Python without explaining the correspondence. | Fixed | Added a stage → Enterprise Miner node → implementation table (Report Table 1; notebook header) |
| 0.2 | SEMMA has no business-understanding stage, yet the exclusion of G1/G2 depends on a use case that is never stated. | Fixed | Use case (early warning) stated before the Sample stage |

## Sample

**Round 1**

| # | Finding | Status | Revision |
|---|---|---|---|
| S.1 | A single 79-row test set is the only evaluation; model choice will rest on noise. | Fixed | 5-fold stratified CV inside the training set added (Model stage) |
| S.2 | No duplicate check. | Fixed | Duplicate count reported (0) |

**Round 2:** none.

## Explore

**Round 1**

| # | Finding | Status | Revision |
|---|---|---|---|
| E.1 | Only numeric correlations are explored; 17 categorical variables are ignored. | Fixed | Categorical pass-rate table added (`categorical_pass_rates.csv`) |
| E.2 | The 38 students with G3 = 0 are not discussed, though they distort the target. | Fixed | Reported and interpreted as probable non-attendance |
| E.3 | The school-support association could be misread as harmful. | Fixed | Reverse-causation caveat added |

**Round 2:** none.

## Modify

**Round 1**

| # | Finding | Status | Revision |
|---|---|---|---|
| M.1 | The exclusion list contains `Unnamed: 0`, a column that does not exist in this file. | Fixed | Removed from the exclusion list and the schema artifact |
| M.2 | Imputation is not mentioned. | Fixed | Stated as not required (no missing values) |

**Round 2:** none.

## Model

**Round 1**

| # | Finding | Status | Revision |
|---|---|---|---|
| Mo.1 | Precision, recall and F1 refer to the pass class, but the early-warning use case is about the not-pass class. | Fixed | Not-pass recall added to the comparison table |
| Mo.2 | "Random forest is best" rests on one small test set. | Fixed | CV added: logistic regression 0.662 ± 0.059 vs. random forest 0.590 ± 0.017 balanced accuracy — the ranking reverses |
| Mo.3 | No interpretation of what the model uses. | Fixed | Logistic-regression coefficients reported, with an instability caveat |

**Round 2**

| # | Finding | Status |
|---|---|---|
| Mo.4 | Hyperparameters are not tuned. | Accepted — with 316 training rows, tuning would mostly fit noise; documented |

## Assess

**Round 1**

| # | Finding | Status | Revision |
|---|---|---|---|
| A.1 | No cut-off analysis, although Enterprise Miner's Cutoff node is standard in Assess. | Fixed | Test-set cut-off table added |
| A.2 | No ROC curve. | Fixed | Figure 4 (ROC curves) |
| A.3 | No uncertainty on the headline metric. | Fixed | Bootstrap 95% intervals; both include 0.5, and the model difference includes 0 |
| A.4 | Sex and address are predictors, but subgroup errors are not checked. | Fixed | Subgroup recall table added |

**Round 2**

| # | Finding | Status | Revision |
|---|---|---|---|
| A.5 | The new cut-off table is read from the **test set**, so choosing a cut-off from it is leakage. | Fixed | Cut-off now selected on out-of-fold training predictions with a rule fixed in advance (recall ≥ 0.60, then max precision): logistic regression at 0.55; test result reported once |
| A.6 | The subgroup table covers only the random forest, not the chosen configuration. | Fixed | Table extended to the chosen operating point; the disparity persists (girls 6/17 vs. boys 6/9) |
| A.7 | Subgroups are small (9–17 at-risk students). | Accepted — stated as a limitation; recommends checking on the Portuguese-course table |

---

## Effect of the revisions on the conclusions

The original report presented the random forest as the best model. After revision, the evidence shows the two models cannot be distinguished on the test set. Cross-validation favours logistic regression, and the preferred configuration is logistic regression at cut-off 0.55, chosen without using the test set. The revision also surfaced a gender disparity in which at-risk students are flagged. The original analysis did not examine this.
