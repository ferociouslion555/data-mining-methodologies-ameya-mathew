# SEMMA Report: Early Identification of Students at Risk in Mathematics

Student: Ameya Mathew
SJSU ID: 019110936
Course: CMPE 255 Data Mining, Fall 2026

Executable version: [`notebooks/SEMMA_Student_Performance.ipynb`](../notebooks/SEMMA_Student_Performance.ipynb) · Critique and revision history: [`critique_log.md`](critique_log.md)

## Summary

This report applies SEMMA (Sample, Explore, Modify, Model, Assess), the methodology SAS Institute defined for SAS Enterprise Miner, to the UCI Student Performance data (Mathematics course, 395 students). The aim is to flag students at risk of not passing early in the course. The period grades `G1` and `G2` are therefore excluded, even though they are the strongest predictors. A random forest had the best balanced accuracy on the 79-student test set (0.598). Cross-validation on the training set favoured logistic regression (0.662 ± 0.059 against 0.590 ± 0.017), and bootstrap intervals show that neither model is reliably better than the other on the test set. A cut-off chosen on training data by a pre-specified rule selects logistic regression at P(pass) < 0.55. On the test set, that operating point catches 12 of 26 at-risk students while flagging 34 of 79. Both operating points miss at-risk female students more often than male students. The model is suitable only as a prompt for advisor follow-up, and only after this disparity has been examined on more data.

## Methodology and tooling

SEMMA organizes the analytical core of a project and has no business-understanding or deployment stage. The use case (early warning) is stated above because it determines which variables are legitimate. The brief suggested a SAS trial. The project was instead implemented in Python (pandas, scikit-learn), with each SEMMA stage kept as a separate section of the notebook and a separate artifact folder. Table 1 maps each stage to the Enterprise Miner nodes it replaces.

| SEMMA stage | Enterprise Miner nodes | Implementation | Artifacts |
|---|---|---|---|
| Sample | Input Data, Sample, Data Partition | Target definition; stratified 80/20 split, seed 42 | `artifacts/sample/` |
| Explore | StatExplore, MultiPlot, Graph Explore | Data dictionary, class profile, correlations, categorical pass rates | `artifacts/explore/` |
| Modify | Drop, Transform Variables, Impute | Leakage exclusions; `ColumnTransformer` fitted on training rows | `artifacts/modify/` |
| Model | Regression, Decision Tree, Ensemble | Majority baseline, logistic regression, random forest; 5-fold CV | `artifacts/model/` |
| Assess | Model Comparison, Cutoff, Score | Confusion matrix, ROC, cut-off selection, bootstrap, subgroup errors | `artifacts/assess/` |

*Table 1. SEMMA stages, equivalent Enterprise Miner nodes, and this project's implementation.*

## 1. Sample

**Data.** The Mathematics table from Cortez and Silva (2008), obtained from the UCI Machine Learning Repository, contains 395 students and 33 variables. These cover demographics, family background, study habits, social behaviour, absences, and three period grades `G1`, `G2`, `G3` on a 0–20 scale. There are no duplicate rows.

**Target.** Following the Portuguese grading convention, `pass = 1` when `G3 ≥ 10`. The threshold was fixed before exploration. The data contains 265 passes (67.1%) and 130 non-passes (32.9%).

**Partition.** With 395 rows, sub-sampling would only discard information, so the Sample stage is a partition. A stratified 80/20 split with seed 42 gives 316 training and 79 test students, both with a pass rate of 0.6709. The test set is not used for any choice; model and cut-off selection rely on 5-fold cross-validation inside the training set.

## 2. Explore

There are no missing values. The variables are 17 numeric (including the grades) and 17 categorical.

| Class | Students | Mean G3 | Mean study time | Mean absences | Mean past failures |
|---|---:|---:|---:|---:|---:|
| Not pass | 130 | 5.38 | 1.95 | 6.76 | 0.69 |
| Pass | 265 | 12.88 | 2.08 | 5.19 | 0.16 |

*Table 2. Class profile (`artifacts/explore/class_summary.csv`).*

Of the 130 not-pass students, 38 have `G3 = 0`. These probably record students who did not sit the exam, so the not-pass class mixes non-attendance with failure (Figure 1, `fig_01_explore_classes.png`).

Figure 2 (`fig_02_correlation_matrix.png`) and Table 3 give the correlations with the target. The three strongest are grades from the same course. Among variables available at the start of term, the strongest is past class failures (−0.338).

| Variable | Correlation with `pass` | Available early? |
|---|---:|---|
| G3 / G2 / G1 | 0.770 / 0.725 / 0.665 | No |
| Mother's / father's education | 0.115 / 0.108 | Yes |
| Absences | −0.092 | Yes |
| Age | −0.180 | Yes |
| Going out with friends | −0.183 | Yes |
| Past failures | −0.338 | Yes |

*Table 3. Selected correlations with the target.*

Among the categorical variables (`categorical_pass_rates.csv`), plans for higher education show the largest gap: 35% of the 20 students without such plans passed, against 69% of those with them. Students receiving extra school support pass less often (55% against 69%). Support is most likely given to students already struggling, so this association must not be read as an effect of support.

## 3. Modify

| Decision | Reason |
|---|---|
| Drop `G1`, `G2` | Not available early in the course; keeping them would turn the model into a mid-term grade lookup |
| Drop `G3`, `pass` | They define the target |
| No imputation | No missing values |
| Standardize 13 numeric predictors | Puts logistic-regression coefficients on comparable scales |
| One-hot encode 17 categorical predictors | Assumes no ordering |
| Fit transformers on the 316 training rows only, inside the model pipeline | Prevents test-set statistics from leaking into training |

*Table 4. Modify-stage decisions (`artifacts/modify/modify_schema.json`).*

The 30 predictors expand to 56 columns after encoding. In Enterprise Miner terms, the Transform Variables node is placed after the Data Partition node.

## 4. Model

Three models were trained on identical inputs: a majority-class baseline, logistic regression with balanced class weights, and a random forest (300 trees, minimum leaf size 3, balanced class weights).

| Model | Accuracy | Balanced acc. | Precision (pass) | Recall (pass) | F1 (pass) | ROC-AUC | Not-pass recall |
|---|---:|---:|---:|---:|---:|---:|---:|
| Majority baseline | 0.671 | 0.500 | 0.671 | 1.000 | 0.803 | 0.500 | 0.000 |
| Logistic regression | 0.595 | 0.561 | 0.714 | 0.660 | 0.686 | 0.595 | 0.462 |
| Random forest | 0.684 | 0.598 | 0.726 | 0.849 | 0.783 | 0.652 | 0.346 |

*Table 5. Test-set performance, n = 79 (`artifacts/model/model_comparison_with_not_pass_recall.csv`).*

| Model | CV balanced accuracy (mean ± SD) | CV ROC-AUC (mean ± SD) |
|---|---:|---:|
| Majority baseline | 0.500 ± 0.000 | 0.500 ± 0.000 |
| Logistic regression | **0.662 ± 0.059** | 0.689 ± 0.052 |
| Random forest | 0.590 ± 0.017 | 0.682 ± 0.058 |

*Table 6. Stratified 5-fold cross-validation on the training set (`cross_validation.csv`).*

The baseline reaches the highest F1 and 67% accuracy without learning anything, so neither metric is used to choose a model. On the test set the random forest leads on balanced accuracy and ROC-AUC. Cross-validation, which evaluates on four times as many students, reverses the balanced-accuracy ranking. Its ROC-AUC values are nearly equal. Among the logistic-regression coefficients, past failures has the largest effect (−1.04 log-odds per standard deviation). With correlated predictors and 316 rows, individual coefficients are unstable, and some have no clear explanation (`logistic_top_coefficients.csv`).

## 5. Assess

**Confusion matrix.** At its default cut-off, the random forest catches 9 of the 26 at-risk test students (not-pass recall 0.35; Figure 3, `fig_03_confusion_matrix.png`). **ROC.** The trained models' curves lie modestly above the diagonal and cross each other (Figure 4, `fig_04_roc_curves.png`).

**Cut-off selection.** A cut-off was chosen without using the test set, by a rule fixed in advance: catch at least 60% of at-risk students in out-of-fold training predictions, then maximize precision (`cutoff_selection_oof.csv`). The rule selects logistic regression with P(pass) < 0.55 (out-of-fold recall 0.625, precision 0.500). On the test set, this operating point flags 34 of 79 students and catches 12 of the 26 at-risk students (recall 0.46, precision 0.35).

**Uncertainty.** 2,000 bootstrap resamples of the test set give 95% intervals for balanced accuracy of 0.449–0.671 for logistic regression and 0.492–0.702 for the random forest. The interval for their difference is −0.047 to 0.116. Neither interval excludes 0.5, and the difference is not distinguishable from zero.

**Subgroup errors.**

| Operating point | Group | At-risk students | Flagged | Not-pass recall |
|---|---|---:|---:|---:|
| Random forest, 0.50 | Female / male | 17 / 9 | 4 / 5 | 0.24 / 0.56 |
| Random forest, 0.50 | Urban / rural | 21 / 5 | 6 / 3 | 0.29 / 0.60 |
| Logistic regression, 0.55 (chosen) | Female / male | 17 / 9 | 6 / 6 | 0.35 / 0.67 |
| Logistic regression, 0.55 (chosen) | Urban / rural | 21 / 5 | 8 / 4 | 0.38 / 0.80 |

*Table 7. Subgroup recall on the test set (`subgroup_errors.csv`).*

Both operating points miss at-risk female and urban students more often than at-risk male and rural students. The groups are small, but the direction is the same for both models.

**Conclusion.** Some signal exists without in-course grades, and past failures carry the most of it. The evidence does not support automated decisions. The preferred configuration, logistic regression at cut-off 0.55, should at most prompt an advisor conversation. The cut-off is a policy choice for educators, and the gender disparity must be investigated before any use.

## Limitations

The test set has 79 students, so one prediction moves accuracy by 1.3 points. The data comes from two schools in one country and one period, with no external validation. The not-pass class mixes non-attendance with failure. Subgroups are too small for definitive fairness conclusions. Results were produced with scikit-learn 1.7; the random forest's output differs slightly under 1.8 and later, so `requirements.txt` pins `scikit-learn<1.8`.

## Reference

P. Cortez and A. Silva, "Using data mining to predict secondary school student performance," in *Proc. 5th Future Business Technology Conf. (FUBUTEC)*, Porto, Portugal, 2008, pp. 5–12.
