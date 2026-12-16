# Video 2 — SEMMA: Student Performance (target length 9–10 min)

**YouTube title:** SEMMA Walkthrough: Sample, Explore, Modify, Model, Assess on Student Performance Data | Ameya Mathew
**Visibility:** Unlisted (or Public)

**Before recording, have these open:**
1. Colab: `semma-student-performance/notebooks/SEMMA_Student_Performance.ipynb` (*Runtime → Run all*, under 1 min)
2. GitHub, `semma-student-performance/` folder

---

### 0:00–1:00 · Introduction
**Screen:** Colab, notebook header with the SEMMA → Enterprise Miner table.

> This is the second walkthrough. Here I use SEMMA, which SAS created for Enterprise Miner: Sample, Explore, Modify, Model, Assess. I implemented it in Python, and this table maps each stage to the Enterprise Miner nodes it replaces, like Data Partition, StatExplore, Transform Variables, and the Cutoff node.

> SEMMA has no business-understanding stage, so I state the use case up front: flag students at risk of failing math *early in the course*. That one sentence decides which variables are allowed.

### 1:00–2:00 · Sample
**Screen:** §1 output (395 rows; 265 / 130), then the split-balance table.

> 395 students. I define the target first: pass means a final grade of 10 or more. Then a stratified 80/20 split, so both the 316 training and the 79 test students have exactly 67.1% passing. The test set gets used once, at the end.

### 2:00–4:00 · Explore
**Screen:** class profile table, then Figure 1.

> Non-passing students average 5.4 out of 20. Thirty-eight of them have exactly zero, probably students who didn't sit the exam, so that class mixes two outcomes.

**Screen:** Figure 2 and the correlation table with the "available early" column.

> This is the key result from exploration. The strongest predictors are G1, G2 and G3, all grades from this course. An early-warning model can't use them. Among the variables we *can* use, past failures is strongest, at minus 0.34.

**Screen:** categorical pass-rate table.

> For categorical variables, plans for higher education show the biggest gap. Extra school support goes with *lower* pass rates, probably because support goes to students who are already struggling. So that's not evidence that support hurts.

### 4:00–5:00 · Modify
**Screen:** §3 output line, then the decision table.

> Modify turns that finding into rules. G1, G2 and G3 are dropped, leaving 30 predictors and 56 columns after encoding. Scaling and encoding are fitted on training rows only, inside the pipeline, the same as putting Transform Variables *after* Data Partition.

### 5:00–6:30 · Model
**Screen:** §4 comparison table.

> Three models: a baseline that always says pass, logistic regression, and a random forest. The baseline gets 67% accuracy and the best F1 without learning anything, so neither metric is used to pick a model. On the test set, the random forest looks best on balanced accuracy.

**Screen:** cross-validation table.

> But 79 students is a noisy test. Five-fold cross-validation on the training set *reverses* the ranking: logistic regression 0.66, random forest 0.59.

### 6:30–9:00 · Assess
**Screen:** Figure 3 (confusion matrix), then Figure 4 (ROC).

> At its default cut-off, the forest catches only 9 of the 26 at-risk students. The ROC curves are only modestly above the diagonal, and they cross.

**Screen:** the out-of-fold cut-off cell output ("Chosen: logistic_regression … 0.55").

> To pick a cut-off without peeking at the test set, I fixed a rule in advance: catch at least 60% of at-risk students in out-of-fold training predictions, then maximize precision. It picks logistic regression at 0.55. On the test set, that catches 12 of 26 at-risk students while flagging 34 of 79.

**Screen:** bootstrap table.

> The bootstrap shows how uncertain all of this is: both intervals include 0.5, and the difference between the models includes zero.

**Screen:** subgroup table.

> And this is the finding I'd most want to check before anyone used this. Both models miss at-risk girls far more often than at-risk boys. The chosen model catches 6 of 17 girls but 6 of 9 boys. The samples are small, but the direction is consistent.

### 9:00–9:45 · Close
**Screen:** `reports/critique_log.md`, then the Medium article.

> The first version of this project stopped at "random forest is best." Two rounds of AI critique asked for cross-validation, a proper cut-off, uncertainty, and subgroup checks, and the conclusion changed. SEMMA's stages kept the analysis disciplined, but the use case had to come from outside the methodology. The article is linked below. Thanks for watching.

---

**YouTube description (paste):**
```
SEMMA (Sample, Explore, Modify, Model, Assess) on the UCI Student Performance data: leakage-aware target definition, stratified partition, train-only preprocessing pipeline, baseline vs. logistic regression vs. random forest with cross-validation, cut-off selection without the test set, bootstrap intervals, and subgroup error analysis.

Colab notebook: https://colab.research.google.com/github/ferociouslion555/data-mining-methodologies-ameya-mathew/blob/main/semma-student-performance/notebooks/SEMMA_Student_Performance.ipynb
GitHub: https://github.com/ferociouslion555/data-mining-methodologies-ameya-mathew/tree/main/semma-student-performance
Medium article: (link coming soon)

0:00 Introduction
1:00 Sample
2:00 Explore
4:00 Modify
5:00 Model
6:30 Assess
9:00 Summary
```
