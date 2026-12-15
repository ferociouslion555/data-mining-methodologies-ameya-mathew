# KDD: Customer Segments and Product Associations in Online Retail

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ferociouslion555/data-mining-methodologies-ameya-mathew/blob/main/kdd-online-retail/notebooks/KDD_Online_Retail.ipynb)

**Goals.** Discover customer segments that justify different retention strategies, and products bought together often enough to inform merchandising. **Data.** UCI Online Retail: 541,909 transaction lines, December 2010 to December 2011 ([`data/README.md`](data/README.md)).

## Stages and outputs

| KDD stage (Fayyad et al. steps) | What was done | Evidence |
|---|---|---|
| Selection (1–2) | Goals and criteria; inventory, country and monthly profile | `artifacts/selection/` |
| Preprocessing (3) | Four ordered rules with a per-line audit | `artifacts/preprocessing_summary.csv` |
| Transformation (4) | Customer RFM table; invoice × top-100-product basket matrix | `artifacts/transformation/` |
| Data Mining (5–7) | k-means for k = 2…6; pairwise support, confidence, and lift | `artifacts/mining/` |
| Interpretation / Evaluation (8–9) | Validity, novelty, and usefulness checks; loop back to preprocessing; rule stability over time; actions | `artifacts/iteration_2/` |

## Results

- **Segments:** 38% of customers produce about 85% of revenue (active / high-value vs. lapsed / occasional; silhouette 0.43 at k = 2).
- **Rules:** the strongest rules link variants of the same product line (Regency teacups, lift 18.2). All top-15 rules hold in both halves of the year.
- **Second iteration:** cancelled orders had been counted as spend (−£611,342 across 1,589 customers). After netting, only 12 of 4,338 customers change segment. The structure was robust, but customer-level values are now correct.

## Files

| Path | Content |
|---|---|
| `notebooks/KDD_Online_Retail.ipynb` | Complete executed notebook, including the second iteration |
| `reports/KDD_Report.md` | Detailed report |
| `reports/critique_log.md` | AI critique, two rounds per stage, and the revisions made |
| `analysis/*.py` | First-iteration stage scripts |
