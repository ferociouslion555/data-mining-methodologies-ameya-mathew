# Sample, Explore, Modify, Model, Assess: Predicting Student Outcomes with SEMMA

*Ameya Mathew · MS Software Engineering (Data Science), San José State University*

*Code, notebooks, and artifacts: [github.com/ferociouslion555/data-mining-methodologies-ameya-mathew](https://github.com/ferociouslion555/data-mining-methodologies-ameya-mathew/tree/main/semma-student-performance)*

*▶ Video walkthrough (YouTube): [https://www.youtube.com/watch?v=i13D2LYZAeI](https://www.youtube.com/watch?v=i13D2LYZAeI) · Run it yourself: [Open in Colab](https://colab.research.google.com/github/ferociouslion555/data-mining-methodologies-ameya-mathew/blob/main/semma-student-performance/notebooks/SEMMA_Student_Performance.ipynb)*

---

SAS Institute introduced SEMMA as the logical organization of its Enterprise Miner toolset. The acronym names five stages — **S**ample, **E**xplore, **M**odify, **M**odel, and **A**ssess — and each corresponds to a group of nodes in the Enterprise Miner interface. Unlike CRISP-DM, SEMMA has no business-understanding or deployment phase. It starts from data that has already been chosen and ends once a model has been assessed.

That narrow scope is both its strength and its risk. SEMMA keeps attention on analytical discipline. It also makes it easy to build an accurate-looking model that answers the wrong question. This article applies SEMMA to the UCI Student Performance dataset and shows how a model that looks reasonable on accuracy can fail the group it is meant to help.

The implementation uses Python and scikit-learn rather than SAS Enterprise Miner. Each SEMMA stage maps to its own script (`semma_sample.py`, `semma_explore.py`, and so on) and to a section of the Colab notebook, so the stage boundaries remain as explicit as they would be in a node-based workflow.

## The Question

Can we identify, early in a course, which students are at risk of not passing mathematics, so that support can be offered before the final exam?

The phrase "early in a course" matters. It determines which variables may be used, and it is the reason the most predictive columns in the dataset are excluded below.

## Stage 1 — Sample

The Mathematics table from the UCI Student Performance dataset contains 395 students from two Portuguese secondary schools, described by 33 variables. These include demographic attributes, family background, study habits, social behaviour, absences, and three period grades: `G1`, `G2`, and the final grade `G3` (0–20 scale).

**Target definition.** Following the Portuguese grading convention, a student passes when `G3 ≥ 10`. The binary target `pass` was defined *before* any exploration or modeling, which prevents the threshold from being tuned to flatter a result.

| Property | Value |
|---|---|
| Students | 395 |
| Pass (`G3 ≥ 10`) | 265 (67.1%) |
| Not pass | 130 (32.9%) |
| Train / test | 316 / 79 |
| Split | Stratified 80/20, seed 42 |
| Pass rate, train / test | 0.6709 / 0.6709 |

*Table 1. Sample stage summary.*

The dataset is small enough that sub-sampling would only discard information. In this project, therefore, the Sample stage was about *partitioning* correctly. Stratification keeps the pass rate identical in both partitions. With only 79 test students, an unstratified split could easily shift the class balance by several points and distort every metric that follows.

## Stage 2 — Explore

Exploration ran on the full table to understand the data, but every modeling decision it informed was later applied only through the training partition.

The data had no missing cells. Figure 1 summarizes the class structure. The not-pass group has a mean final grade of 5.38 compared with 12.88 for the pass group, and the not-pass group includes 38 students with a final grade of exactly 0. These zeros probably record students who did not sit the final exam rather than students who scored zero. The data does not say which, so the not-pass class mixes two different outcomes, and that limits how the target should be interpreted.

![Figure 1](https://raw.githubusercontent.com/ferociouslion555/data-mining-methodologies-ameya-mathew/main/semma-student-performance/artifacts/explore/fig_01_explore_classes.png)
*Figure 1. Class balance (left), final grade by class (centre), and absences by class (right).*

Students who did not pass had a higher mean absence count (6.76 versus 5.19), but the two distributions overlap heavily and both contain extreme values. Absence is a weak separator on its own.

Figure 2 shows the numeric correlation matrix, and Table 2 lists the correlations with the target.

![Figure 2](https://raw.githubusercontent.com/ferociouslion555/data-mining-methodologies-ameya-mathew/main/semma-student-performance/artifacts/explore/fig_02_correlation_matrix.png)
*Figure 2. Pearson correlation matrix of numeric variables, including period grades and the pass target.*

| Variable | Correlation with `pass` | Usable for early warning? |
|---|---:|---|
| `G3` (final grade) | 0.770 | No — defines the target |
| `G2` (second-period grade) | 0.725 | No — not available early |
| `G1` (first-period grade) | 0.665 | No — not available early |
| `Medu` (mother's education) | 0.115 | Yes |
| `Fedu` (father's education) | 0.108 | Yes |
| `studytime` | 0.075 | Yes |
| `absences` | −0.092 | Yes |
| `age` | −0.180 | Yes |
| `goout` (going out with friends) | −0.183 | Yes |
| `failures` (past class failures) | **−0.338** | Yes |

*Table 2. Correlation of selected numeric variables with the pass target.*

Table 2 shows the central tension of the project. The three most predictive variables are grades from the same course. A model using `G2` would be highly accurate and nearly useless for early intervention, because by the time `G2` exists most of the term is over. Among the variables known at the start of term, past `failures` has the strongest relationship, at −0.338. All of these are correlations on a small sample; they guide exploration and do not establish cause.

## Stage 3 — Modify

The Modify stage turns exploration findings into a fixed predictor set and a reproducible transformation.

**Exclusions.** `G1`, `G2`, `G3`, the derived target `pass`, and an unnamed index column were removed. This leaves 30 predictors: 13 numeric and 17 categorical. The exclusion list and predictor list are written to `modify_schema.json`, so the contract is machine-readable rather than buried in a notebook cell.

**Transformations.** Numeric predictors are standardized and categorical predictors are one-hot encoded. Both steps live inside a scikit-learn `ColumnTransformer` that is part of the model `Pipeline`. The transformer is fitted only on the 316 training rows and expands the 30 predictors into 56 columns.

Placing preprocessing inside the pipeline is the Python equivalent of connecting a Transform node *after* a Data Partition node in Enterprise Miner. Means, standard deviations, and the category vocabulary are learned from training data only. If the scaler had been fitted on all 395 rows, test-set statistics would have leaked into training. With 79 test rows, a leak of that kind could shift results noticeably.

## Stage 4 — Model

I trained three models on the same split and the same 56 transformed features:

1. **Majority-class baseline** — always predicts "pass";
2. **Logistic regression** with balanced class weights;
3. **Random forest** with balanced class weights.

| Model | Accuracy | Balanced acc. | Precision | Recall (pass) | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|
| Majority baseline | 0.671 | 0.500 | 0.671 | 1.000 | 0.803 | 0.500 |
| Logistic regression | 0.595 | 0.561 | 0.714 | 0.660 | 0.686 | 0.595 |
| Random forest | **0.684** | **0.598** | **0.726** | 0.849 | 0.783 | **0.652** |

*Table 3. Test-set performance (n = 79). Precision, recall, and F1 are for the pass class.*

The baseline row in Table 3 is the most instructive. A model that has learned nothing reaches 67.1% accuracy and an F1 of 0.803, higher than the F1 of either trained model. Accuracy and pass-class F1 reward a model for agreeing with the majority. Balanced accuracy and ROC-AUC do not, and on those metrics the baseline sits at chance (0.500).

On the test set, the random forest leads on balanced accuracy (0.598) and ROC-AUC (0.652). Logistic regression has *lower* plain accuracy than the baseline, yet it identifies 12 of the 26 not-pass students, while the random forest identifies 9.

A 79-student test set is a noisy referee, so I also ran stratified 5-fold cross-validation inside the 316 training students.

| Model | CV balanced accuracy | CV ROC-AUC |
|---|---:|---:|
| Logistic regression | **0.662 ± 0.059** | 0.689 ± 0.052 |
| Random forest | 0.590 ± 0.017 | 0.682 ± 0.058 |

*Table 4. Five-fold cross-validation on the training set (mean ± SD).*

Cross-validation reverses the ranking on balanced accuracy and puts the two models level on ROC-AUC. The random forest's test-set lead is within the noise of 79 students. Among the logistic-regression coefficients, past failures has by far the largest effect, consistent with Stage 2.

## Stage 5 — Assess

For an early-warning system, the class that matters is "not pass". Figure 3 shows the random-forest confusion matrix.

![Figure 3](https://raw.githubusercontent.com/ferociouslion555/data-mining-methodologies-ameya-mathew/main/semma-student-performance/artifacts/assess/fig_03_confusion_matrix.png)
*Figure 3. Random-forest confusion matrix on the 79-student test set.*

Of the 26 students who did not pass, the model flagged 9 and missed 17. Its recall on the class it exists to find is 0.35. The headline accuracy of 68.4% comes almost entirely from correctly predicting students who were going to pass anyway.

Whether this is acceptable depends on a cost judgment that SEMMA does not make:

- A **false negative** (an at-risk student who is not flagged) means a student does not receive support they needed.
- A **false positive** (a student flagged unnecessarily) costs tutor time and may stigmatize the student.

SAS Enterprise Miner handles this trade-off with a Cutoff node. Reading the best cut-off off the test set would leak test information into the choice. I therefore fixed a rule in advance: catch at least 60% of at-risk students in out-of-fold predictions on the *training* set, then maximize precision. The rule selected **logistic regression with a cut-off of P(pass) < 0.55**. On the untouched test set, it flags 34 of 79 students and catches 12 of the 26 at-risk students (recall 0.46, precision 0.35). This is below the 0.63 recall seen in cross-validation, which again shows how far results move on a small test set. The rule itself is a policy choice. An educator who weighs missed students more heavily could pick a higher cut-off from the same table.

### How certain is any of this?

I resampled the 79 test students 2,000 times. The 95% bootstrap interval for balanced accuracy is 0.45–0.67 for logistic regression and 0.49–0.70 for the random forest. Both include 0.5, and the interval for their difference (−0.05 to 0.12) includes zero. On the test set alone, neither model is reliably better than chance or than the other. Cross-validation, with four times as many evaluation cases, gives the clearer signal in favour of logistic regression.

### Who does the model miss?

The predictors include sex and home-address type, so I compared recall on at-risk students across groups.

| Operating point | At-risk girls flagged | At-risk boys flagged |
|---|---:|---:|
| Random forest, cut-off 0.50 | 4 of 17 (0.24) | 5 of 9 (0.56) |
| Logistic regression, cut-off 0.55 | 6 of 17 (0.35) | 6 of 9 (0.67) |

*Table 5. Recall on at-risk students by sex (test set).*

Both models miss at-risk girls far more often than at-risk boys. The chosen model actually flags girls *more* often overall (49% against 34%), so the disparity is in *which* students get flagged, not how many. A similar gap appears between urban and rural students. The groups are small, but the direction is consistent, and it is the finding I would most want checked on the larger Portuguese-course table before anyone used this model.

### Limitations

- **Small test set.** With 79 students, one additional correct prediction moves accuracy by 1.3 points. Even the library version matters: under scikit-learn 1.9, the identical random-forest code detects 12 rather than 9 at-risk students. The project pins `scikit-learn<1.8` so that the numbers here reproduce exactly.
- **No external validation.** The data comes from two schools in one country in one period; there is no evidence the model transfers elsewhere.
- **Subgroups are small.** The disparity in Table 5 rests on 26 at-risk test students and needs confirmation on more data.
- **Appropriate use.** This model must not be used for admissions, discipline, or automatic labeling of students. At most it could prompt a human advisor to start a conversation.

## SEMMA in Retrospect

SEMMA's stage boundaries prevented two errors in this project, and its Assess stage caught a third. The Sample stage fixed the target and split before exploration, so the pass threshold could not be adjusted after seeing results. The Modify stage turned "don't use G2" from a good intention into a written schema enforced by a pipeline. The Assess stage, with its cut-off and model-comparison steps, showed that "random forest is best" did not survive cross-validation, a confidence interval, or a look at who the model misses. The original version of this analysis stopped before those checks; an AI critic (`reports/critique_log.md`) asked for them.

SEMMA's gap was just as clear. It has no stage that asks *what the prediction will be used for*. The exclusion of `G1` and `G2` and the focus on not-pass recall both came from a use-case argument that the methodology does not formally require. On this dataset, a strict SEMMA run with no use-case framing would most likely have kept `G2` and reported high accuracy. Compared with the CRISP-DM project in this series, the lesson is that SEMMA is a strong analytical core, and it needs business framing added around it.

## Reproduce It

```bash
git clone https://github.com/ferociouslion555/data-mining-methodologies-ameya-mathew.git
cd data-mining-methodologies-ameya-mathew
pip install -r requirements.txt
cd semma-student-performance/analysis
python semma_sample.py && python semma_explore.py && python semma_modify.py && python semma_model.py && python semma_assess.py
```

The complete analysis, including cross-validation, cut-off selection, bootstrap intervals, and subgroup checks, is in one notebook: [open it in Colab](https://colab.research.google.com/github/ferociouslion555/data-mining-methodologies-ameya-mathew/blob/main/semma-student-performance/notebooks/SEMMA_Student_Performance.ipynb) and choose *Runtime → Run all*.

*Video walkthrough: [watch on YouTube](https://www.youtube.com/watch?v=i13D2LYZAeI)*

*Companion articles: [CRISP-DM on NYC taxi trip duration](https://medium.com/@ameya.mathew/from-business-question-to-deployed-prototype-a-crisp-dm-walkthrough-on-nyc-taxi-trip-duration-3a08ab696c95) · [KDD on online retail transactions](https://medium.com/@ameya.mathew/from-541-909-transactions-to-actionable-knowledge-a-kdd-process-case-study-in-online-retail-3f9f4b89df99)*

**Tags:** Data Science · SEMMA · Machine Learning · Education Data Mining · Python
