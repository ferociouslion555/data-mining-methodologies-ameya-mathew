# Comparison of CRISP-DM, SEMMA, and KDD

The three projects in this repository apply a different methodology to a different data set. This page compares the methodologies on their structure and on what each one changed in its project.

## Structure

| Aspect | CRISP-DM | SEMMA | KDD |
|---|---|---|---|
| Origin | Industry consortium (1996–2000), CRISP-DM 1.0 reference model | SAS Institute, organization of the Enterprise Miner toolset | Fayyad, Piatetsky-Shapiro & Smyth (1996) |
| Stages | 6: Business Understanding, Data Understanding, Data Preparation, Modeling, Evaluation, Deployment | 5: Sample, Explore, Modify, Model, Assess | 5 (from 9 steps): Selection, Preprocessing, Transformation, Data Mining, Interpretation/Evaluation |
| Business framing | Explicit first phase with objectives, situation assessment, and success criteria | None; assumes the problem is defined | Step 1 (domain understanding and goals), informal |
| Deployment | Explicit phase with monitoring and maintenance | None | Step 9 (act on knowledge), informal |
| Iteration | Cycle between phases; Evaluation can return to Business Understanding | Stages can be repeated, but the model is linear in practice | Explicit loops back from any later step |
| Typical task | Any, especially predictive projects tied to a business process | Predictive modeling | Exploratory pattern discovery |
| Unit of output | A deployed model plus a project record | A selected, assessed model | Validated, interpreted knowledge |

*Table 1. Structural comparison.*

## What each methodology changed in its project

| Project | Decision the methodology forced | Consequence |
|---|---|---|
| CRISP-DM, NYC taxi | Business Understanding said the model predicts *future* trips at *request time* | Chronological holdout (exposed random-split optimism); `dropoff_datetime` excluded before modeling; ablation showed the model depends on a known destination |
| CRISP-DM, NYC taxi | Evaluation is judged against stakeholder criteria | Found the 11-minute underprediction of long trips, hidden by the aggregate MAE |
| SEMMA, student performance | The Sample stage fixes the target and partition before exploration | The pass threshold could not be tuned after seeing results |
| SEMMA, student performance | The Assess stage compares models on more than accuracy (Cutoff, Model Comparison) | The baseline's 67% accuracy was exposed as meaningless; the cut-off was chosen without the test set |
| SEMMA, student performance | *Gap:* no business stage | The exclusion of G1/G2 had to be justified by a use case the methodology does not ask for |
| KDD, online retail | Interpretation tests patterns for validity, not just fit | Found that cancelled orders were counted as spend; the loop back showed the segments were robust but customer values were wrong |
| KDD, online retail | Novelty is an explicit criterion | Showed that high-lift rules were mostly product-line variants: valid, useful, but not new |

*Table 2. Effects of each methodology on its project.*

## When to use which

- **CRISP-DM** fits work that ends in a system other people depend on. Its first and last phases have no equivalent in the other two methodologies.
- **SEMMA** fits a modeling task whose purpose is already settled. In this repository, its analytical discipline needed a business framing added from outside the methodology.
- **KDD** fits open-ended exploration where the output is knowledge rather than a model. Its emphasis on interpretation and iteration found the most consequential data error in the repository.

The three are compatible. A practical workflow uses CRISP-DM as the project frame, SEMMA's stage discipline inside Modeling, and KDD's validity and novelty tests inside Evaluation.
