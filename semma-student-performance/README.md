# SEMMA: Early Identification of Students at Risk

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ferociouslion555/data-mining-methodologies-ameya-mathew/blob/main/semma-student-performance/notebooks/SEMMA_Student_Performance.ipynb)

**Objective.** Flag students at risk of not passing mathematics early in the course, without using in-course grades. **Data.** UCI Student Performance, Mathematics table: 395 students, 33 variables ([`data/README.md`](data/README.md)).

## Stages and outputs

| SEMMA stage | Enterprise Miner equivalent | What was done | Evidence |
|---|---|---|---|
| Sample | Data Partition | Target `pass = G3 ≥ 10` fixed first; stratified 80/20 split | `artifacts/sample/` |
| Explore | StatExplore, MultiPlot | Data dictionary, class profile, correlations, categorical pass rates | `artifacts/explore/` |
| Modify | Drop, Transform Variables | G1/G2/G3 excluded; scaling and one-hot encoding fitted on training rows only | `artifacts/modify/` |
| Model | Regression, Decision Tree | Majority baseline, logistic regression, random forest; 5-fold CV | `artifacts/model/` |
| Assess | Model Comparison, Cutoff | Confusion matrix, ROC, cut-off chosen on training data, bootstrap intervals, subgroup errors | `artifacts/assess/` |

## Results

| Model | Test balanced acc. | CV balanced acc. | Test ROC-AUC |
|---|---:|---:|---:|
| Majority baseline | 0.500 | 0.500 | 0.500 |
| Logistic regression | 0.561 | **0.662 ± 0.059** | 0.595 |
| Random forest | **0.598** | 0.590 ± 0.017 | **0.652** |

The two trained models cannot be distinguished on the 79-student test set (the bootstrap interval for the difference includes zero). The preferred configuration, chosen on training data, is logistic regression at cut-off P(pass) < 0.55. On the test set it catches 12 of 26 at-risk students. Both models miss at-risk girls more often than at-risk boys, which must be examined before any use.

## Files

| Path | Content |
|---|---|
| `notebooks/SEMMA_Student_Performance.ipynb` | Complete executed notebook |
| `reports/SEMMA_Report.md` | Detailed report |
| `reports/critique_log.md` | AI critique, two rounds per stage, and the revisions made |
| `analysis/*.py` | Stage scripts |
