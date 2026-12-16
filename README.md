# Data Mining Methodologies: CRISP-DM, SEMMA, and KDD

**Student:** Ameya Mathew
**SJSU ID:** 019110936
**Course:** CMPE 255 Data Mining, Fall 2026

This repository carries out one complete data-mining project with each of three methodologies, on three different data sets. Each project has its own folder containing the data, an executable Colab notebook, the analysis scripts, all generated artifacts, a detailed report, and a critique-and-revision log.

## Projects

| Methodology | Project folder | Data set | Task | Notebook |
|---|---|---|---|---|
| CRISP-DM | [`crisp-dm-nyc-taxi/`](crisp-dm-nyc-taxi/) | NYC Taxi Trip Duration (Kaggle) | Trip-duration regression + FastAPI deployment | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ferociouslion555/data-mining-methodologies-ameya-mathew/blob/main/crisp-dm-nyc-taxi/notebooks/CRISP_DM_NYC_Taxi.ipynb) |
| SEMMA | [`semma-student-performance/`](semma-student-performance/) | UCI Student Performance | At-risk student classification | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ferociouslion555/data-mining-methodologies-ameya-mathew/blob/main/semma-student-performance/notebooks/SEMMA_Student_Performance.ipynb) |
| KDD | [`kdd-online-retail/`](kdd-online-retail/) | UCI Online Retail | Customer segmentation + association rules | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ferociouslion555/data-mining-methodologies-ameya-mathew/blob/main/kdd-online-retail/notebooks/KDD_Online_Retail.ipynb) |

Each project folder has the same layout:

```text
<project>/
├── data/         raw data set + README with source and citation
├── notebooks/    complete, executed Colab notebook (every phase, with outputs)
├── analysis/     the same steps as standalone Python scripts
├── artifacts/    tables and figures written by each phase
├── reports/      detailed methodology report + critique_log.md
└── deployment/   (CRISP-DM only) model, FastAPI service, model card
```

## Key results

| Project | Headline result | Most important finding |
|---|---|---|
| CRISP-DM | June-holdout RMSLE 0.351 vs. 0.541 for the Ridge baseline | Trips over 40 min are underpredicted by about 11 min; without the destination, the model is worse than the baseline |
| SEMMA | Best cross-validated balanced accuracy 0.662 (logistic regression) without in-course grades | At-risk female students are flagged far less often than male students |
| KDD | Two segments: 38% of customers produce about 85% of revenue; product-line rules with lift 10–18 | Cancelled orders had been counted as spend; the second iteration corrected customer values, and the segments proved robust |

## Medium articles and video walkthroughs

| Methodology | Medium article | Video walkthrough |
|---|---|---|
| CRISP-DM | [Medium](https://medium.com/@ameya.mathew/from-business-question-to-deployed-prototype-a-crisp-dm-walkthrough-on-nyc-taxi-trip-duration-3a08ab696c95) · [source](articles/crisp-dm-nyc-taxi.md) | [YouTube](https://www.youtube.com/watch?v=P8jLDNBdcq8) |
| SEMMA | [Medium](https://medium.com/@ameya.mathew/sample-explore-modify-model-assess-predicting-student-outcomes-with-semma-484bf19cad54) · [source](articles/semma-student-performance.md) | [YouTube](https://www.youtube.com/watch?v=i13D2LYZAeI) |
| KDD | [Medium](https://medium.com/@ameya.mathew/from-541-909-transactions-to-actionable-knowledge-a-kdd-process-case-study-in-online-retail-3f9f4b89df99) · [source](articles/kdd-online-retail.md) | [YouTube](https://www.youtube.com/watch?v=qcxt4CgJ60o) |

The methodology comparison is in [`comparison/README.md`](comparison/README.md).

## Running the notebooks

**Colab:** click a badge above, then *Runtime → Run all*. The first cell clones this repository (the data sets are included) and installs the pinned scikit-learn version.

**Locally:**

```bash
git clone https://github.com/ferociouslion555/data-mining-methodologies-ameya-mathew.git
cd data-mining-methodologies-ameya-mathew
python -m venv .venv
.venv\Scripts\activate          # Windows;  on macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

`requirements.txt` pins `scikit-learn<1.8`, the range that reproduces the reported numbers exactly.

## AI-assisted development and verification

The brief required generative AI to be used as a critic. Each project's `reports/critique_log.md` records the critic prompt (with the persona specified in the brief), two rounds of findings per phase, and what was changed in response. Every finding that led to a change was implemented in the notebook and re-executed. Generative AI was also used for drafting code and text. All code was run and checked, and all reported numbers come from the executed notebooks.

## Submission website

The landing page is [`index.html`](index.html), served by GitHub Pages at https://ferociouslion555.github.io/data-mining-methodologies-ameya-mathew/.
