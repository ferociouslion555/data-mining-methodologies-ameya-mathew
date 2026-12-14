# Video 2 — SEMMA: Student Performance (target length 8–9 min)

**YouTube title:** SEMMA Walkthrough: Sample, Explore, Modify, Model, Assess on Student Performance Data | Ameya Mathew
**Visibility:** Unlisted (or Public)

**Before recording, have these open in tabs:**
1. GitHub → `semma-student-performance/`
2. Colab → `notebooks/SEMMA_Complete.ipynb` (already run)
3. VS Code → `semma-student-performance/analysis/`

---

### 0:00–0:45 · Introduction
**Screen:** GitHub, `semma-student-performance/` folder.

> This is the second walkthrough. Here I use SEMMA, the methodology SAS created for Enterprise Miner: Sample, Explore, Modify, Model and Assess. The dataset is the UCI Student Performance data, and the question is whether we can identify students at risk of failing math early enough to help them.

> I implemented it in Python, but I kept each SEMMA stage as its own script and its own artifact folder, the same way Enterprise Miner keeps each stage as its own node.

**Action:** Show `analysis/` with the five scripts, then `artifacts/` with five matching folders.

### 0:45–2:00 · Sample
**Screen:** VS Code, `semma_sample.py`; highlight the `G3 >= 10` line and `train_test_split(... stratify=...)`.

> 395 students and 33 variables. I defined the target *before* doing anything else: pass means a final grade of at least 10 out of 20. That gives 265 passes and 130 non-passes.

**Screen:** `artifacts/sample/split_balance.csv`

> The split is a stratified 80/20, so both the 316 training students and the 79 test students have exactly the same pass rate, 67.1%. With only 79 test students, an unstratified split could easily shift that.

### 2:00–3:45 · Explore
**Screen:** `fig_01_explore_classes.png`

> No missing values. The non-pass group averages 5.4 out of 20 against 12.9 for the pass group, and there's a block of students with exactly zero, 38 of them. Those are probably students who didn't sit the exam rather than students who scored zero, so the non-pass class actually contains two different outcomes.

> Absences are a little higher for non-passing students, but the distributions overlap heavily.

**Screen:** `fig_02_correlation_matrix.png`, then `correlations_with_target.csv`

> This is the key finding of the Explore stage. The strongest predictors are G1, G2 and G3, all grades from the same course. G3 *is* the target. G1 and G2 are only available halfway through the term. An early-warning model can't use them.

> Among the variables we *can* use, past class failures has the strongest relationship, at minus 0.34. These are correlations, not causes.

### 3:45–5:00 · Modify
**Screen:** `artifacts/modify/modify_schema.json`

> In Modify, that finding becomes a written contract. G1, G2, G3 and the target are excluded, which leaves 30 predictors, 13 numeric and 17 categorical.

**Screen:** VS Code, `semma_modify.py`, highlight the `ColumnTransformer` and `pipeline.fit(X_train, ...)`.

> Numeric columns are standardized and categorical columns are one-hot encoded, inside a pipeline that's fitted on the training rows only. That turns 30 predictors into 56 columns. Because the scaler never sees the test students, no test information leaks into training. In Enterprise Miner terms, the Transform node comes *after* the Data Partition node.

### 5:00–6:30 · Model
**Screen:** VS Code, `semma_model.py`, show the three models.

> Three models, same split and same pipeline: a majority-class baseline that always predicts pass, a balanced logistic regression, and a balanced random forest.

**Screen:** `artifacts/model/model_comparison.csv`

> Look at the baseline first. It has learned nothing, yet it gets 67% accuracy and the highest F1 in the table. Accuracy rewards agreeing with the majority. On balanced accuracy and ROC-AUC, which don't, the baseline is at 0.5, which is chance.

> The random forest is best on balanced accuracy, 0.60, and on ROC-AUC, 0.65. It's better than the baseline, but only modestly.

### 6:30–8:15 · Assess
**Screen:** `fig_03_confusion_matrix.png`

> Now the class that actually matters for early warning: students who won't pass. There are 26 of them in the test set. The random forest catches 9 and misses 17, so its recall on that class is 0.35.

**Screen:** `classification_report.txt`

> Most of the 68% accuracy comes from predicting students who were going to pass anyway. Interestingly, logistic regression catches 12 of the 26, so on this criterion the "weaker" model is the more useful one.

> Choosing between them is a policy decision. Missing a struggling student costs that student support; flagging a student who's fine costs tutor time. I report the trade-off rather than choosing a threshold for the school.

> Limitations: the test set is only 79 students, and rerunning under a newer scikit-learn changed the forest's result noticeably. There's also no external validation and no fairness check across sex or address. This model should never be used to label students automatically.

### 8:15–8:45 · Close
**Screen:** Medium article.

> SEMMA's stage boundaries are what kept G2 out of the model and the target fixed before exploration. What SEMMA lacks is a business-understanding step, and on this data that's the step that decided which variables were legitimate. The article is linked below. Thanks for watching.

---

**YouTube description (paste):**
```
SEMMA (Sample, Explore, Modify, Model, Assess) applied to the UCI Student Performance dataset: leakage-aware target definition, stratified sampling, pipeline-based preprocessing, baseline vs. logistic regression vs. random forest, and class-imbalance-aware assessment.

GitHub: https://github.com/ferociouslion555/data-mining-methodologies-ameya-mathew/tree/main/semma-student-performance
Medium article: <paste link>

0:00 Introduction
0:45 Sample
2:00 Explore
3:45 Modify
5:00 Model
6:30 Assess
8:15 Summary
```
