# From 541,909 Transactions to Actionable Knowledge: A KDD Process Case Study in Online Retail

*Ameya Mathew · MS Software Engineering (Data Science), San José State University*

*Code, notebooks, and artifacts: [github.com/ferociouslion555/data-mining-methodologies-ameya-mathew](https://github.com/ferociouslion555/data-mining-methodologies-ameya-mathew/tree/main/kdd-online-retail)*

*▶ Video walkthrough (YouTube): [https://www.youtube.com/watch?v=qcxt4CgJ60o](https://www.youtube.com/watch?v=qcxt4CgJ60o) · Run it yourself: [Open in Colab](https://colab.research.google.com/github/ferociouslion555/data-mining-methodologies-ameya-mathew/blob/main/kdd-online-retail/notebooks/KDD_Online_Retail.ipynb)*

---

Fayyad, Piatetsky-Shapiro, and Smyth described Knowledge Discovery in Databases (KDD) in 1996 as the non-trivial process of identifying valid, novel, potentially useful, and ultimately understandable patterns in data. Their framing contains a distinction that is easy to lose: *data mining* is one step inside KDD, not the whole of it. The full process has five stages — Selection, Preprocessing, Transformation, Data Mining, and Interpretation/Evaluation — and loops back whenever interpretation reveals a problem upstream.

This article follows those five stages on the UCI Online Retail dataset. It produces two kinds of knowledge: customer segments and product co-occurrence rules. It also shows the loop in action, because the interpretation stage found a preprocessing error that the earlier stages had missed.

## The Discovery Objective

The dataset records every transaction of a UK-based online retailer selling giftware, many of whose customers are wholesalers. The objective was exploratory, not predictive:

1. Are there distinct customer groups, defined by purchasing behaviour, that would justify different retention strategies?
2. Which products are bought together often enough to suggest bundling or cross-merchandising?

Unlike a supervised project, there is no target column and no accuracy score. The quality of the result depends on whether a pattern is valid, stable, and interpretable. That makes the Interpretation/Evaluation stage carry more weight than it does in a prediction task.

## Stage 1 — Selection

The raw table contains 541,909 transaction lines and 8 columns: `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, and `Country`. It covers December 1, 2010 to December 9, 2011.

| Property | Count |
|---|---:|
| Transaction lines | 541,909 |
| Distinct invoices | 25,900 |
| Distinct stock codes | 4,070 |
| Distinct customer IDs | 4,372 |
| Lines with missing `CustomerID` | 135,080 |
| Cancellation lines (`InvoiceNo` starting with "C") | 9,288 |
| Lines with non-positive quantity | 10,624 |
| Lines with non-positive price | 2,517 |

*Table 1. Selection-stage inventory of the raw data.*

Selection in KDD means deciding *which* data is relevant to the discovery goal. Both objectives require purchases that can be attributed to a customer. A quarter of all lines have no customer ID, which is the largest single constraint on what the project can discover. Table 1 records these counts as evidence only. The deletion decisions belong to the next stage, where they can be audited.

## Stage 2 — Preprocessing

The preprocessing script applies four rules in a fixed order and records the *first* rule that removes each line:

1. remove cancelled invoices;
2. remove lines without a customer ID;
3. remove non-positive quantities or prices;
4. remove invalid dates.

| Outcome | Lines | Share of raw |
|---|---:|---:|
| Retained | 397,884 | 73.4% |
| Missing customer ID | 134,697 | 24.9% |
| Cancelled invoice | 9,288 | 1.7% |
| Non-positive price | 40 | 0.01% |

*Table 2. Preprocessing audit (first applicable reason per line).*

The clean table holds 397,884 lines, 18,532 invoices, and 4,338 customers. The raw file is never modified, and the audit lets any count in Table 2 be reconciled back to Table 1. Rule order affects which reason each line is given. Table 1 found 10,624 non-positive quantities. Of these, 9,288 are cancellation lines, attributed to rule 1, and the remaining 1,336 have no customer ID, attributed to rule 2. Rule 3 therefore removes only 40 lines, all for price.

## Stage 3 — Transformation

Transformation converts clean transactions into representations a mining algorithm can use. This project built two.

**Customer-level RFM table.** Line revenue is `Quantity × UnitPrice`. For each customer:

- **Recency** — days since the last purchase, measured from December 10, 2011 (the day after the last transaction);
- **Frequency** — number of distinct invoices;
- **Monetary** — total revenue.

The result is a 4,338-row table. Figure 1 shows that all three features are heavily right-skewed. The median customer placed 2 orders and spent £674, but the maximum is 209 orders and £280,206. Distance-based clustering on these raw values would be dominated by a handful of extreme customers. The features were therefore log-transformed and then standardized before mining.

![Figure 1](https://raw.githubusercontent.com/ferociouslion555/data-mining-methodologies-ameya-mathew/main/kdd-online-retail/artifacts/transformation/fig_01_rfm_distributions.png)
*Figure 1. Distributions of recency, frequency, and monetary value across 4,338 customers.*

**Invoice-by-product basket matrix.** For association mining, each invoice becomes a binary row indicating which products it contains. The matrix was restricted to the 100 most frequent stock codes. The result has 15,219 invoices (those containing at least one top-100 product) and 100 columns. The restriction keeps pairwise mining tractable. It also means that rules involving rarer products cannot be discovered, and the project states this limitation rather than hiding it.

## Stage 4 — Data Mining

### Customer segmentation

K-means was run on the transformed RFM features for k = 2 through k = 6, with 20 initializations each, and compared using the silhouette coefficient.

| k | Silhouette | Inertia |
|---:|---:|---:|
| **2** | **0.433** | 6,481 |
| 3 | 0.337 | 4,868 |
| 4 | 0.337 | 3,938 |
| 5 | 0.316 | 3,296 |
| 6 | 0.313 | 2,855 |

*Table 3. Cluster-count selection.*

Silhouette clearly favoured k = 2, and inertia shows no sharp elbow. The two clusters are summarized in Table 4 and visualized in Figure 2.

| Cluster | Customers | Mean recency (days) | Mean frequency | Mean monetary (£) | Share of revenue |
|---|---:|---:|---:|---:|---:|
| 0 — Lapsed / occasional | 2,671 (61.6%) | 134.1 | 1.67 | 498 | 14.9% |
| 1 — Active / high-value | 1,667 (38.4%) | 25.9 | 8.44 | 4,548 | 85.1% |

*Table 4. Customer segments at k = 2.*

![Figure 2](https://raw.githubusercontent.com/ferociouslion555/data-mining-methodologies-ameya-mathew/main/kdd-online-retail/artifacts/mining/fig_02_customer_clusters.png)
*Figure 2. Customers in recency–monetary space, coloured by cluster and sized by frequency.*

### Product associations

For every pair of top-100 products, the script computed support (share of invoices containing both), confidence (share of invoices containing the first that also contain the second), and lift (how much more often the pair occurs than it would if the products were independent). Pairs appearing together in fewer than 20 invoices were discarded. This left 4,771 candidate rules, ranked by lift.

| Antecedent | Consequent | Support | Confidence | Lift |
|---|---|---:|---:|---:|
| Green Regency teacup and saucer | Pink Regency teacup and saucer | 0.030 | 0.67 | 18.2 |
| Pink Regency teacup and saucer | Roses Regency teacup and saucer | 0.029 | 0.78 | 15.2 |
| Green Regency teacup and saucer | Roses Regency teacup and saucer | 0.036 | 0.78 | 15.2 |
| Spaceboy lunch box | Dolly Girl lunch box | 0.028 | 0.60 | 14.9 |
| Gardeners kneeling pad "Cup of Tea" | Gardeners kneeling pad "Keep Calm" | 0.030 | 0.73 | 14.7 |
| Plasters in tin, Spaceboy | Plasters in tin, Woodland Animals | 0.019 | 0.50 | 13.1 |
| Alarm clock Bakelike, green | Alarm clock Bakelike, red | 0.035 | 0.67 | 11.7 |
| "Cook with Wine" metal sign | "Hand Over the Chocolate" sign | 0.017 | 0.44 | 11.2 |

*Table 5. Top association rules by lift (full list: `artifacts/mining/association_rules_interpreted.csv`).*

## Stage 5 — Interpretation and Evaluation

### What the rules say

Table 5 shows a consistent pattern: nearly every strong rule links **colour or design variants of the same product line**. Buyers of one Regency teacup are 15 to 18 times more likely than average to buy another colour in the same invoice. The same holds for lunch boxes, kneeling pads, plasters, and alarm clocks.

This is valid, but it is not novel in Fayyad's sense. A merchandiser would expect customers who buy a teacup set to buy matching colours. The useful reading is operational rather than surprising: product lines are bought as collections. That supports showing all variants together on a product page and checking stock levels across a line together, so that one colour does not sell out while others remain. The decorative-sign rule is the closest the top of the list comes to a cross-line relationship.

Three cautions apply to every rule. Lift measures co-occurrence, not causation; showing the pink teacup will not necessarily *cause* a sale. With 4,771 pairs tested, some high-lift pairs will arise by chance, which the minimum count of 20 reduces but does not eliminate. Many customers are wholesalers, so a basket may represent a shop restocking a range rather than one consumer's taste.

### What the segments say

The segment result is sharper than the rules. Cluster 1 contains 38% of customers and generates 85% of retained revenue. Its customers ordered about 8 times in the year and had purchased within the past month on average. Cluster 0 customers ordered once or twice and had not returned for over four months. This is a familiar Pareto-type concentration, now quantified for this retailer, and it supports two different strategies: retention and account management for cluster 1, and low-cost win-back campaigns for cluster 0.

The k = 2 solution is also coarse. Silhouette rewards well-separated clusters, and two groups are easier to separate than four. A marketing team might prefer k = 4 (silhouette 0.337, equal to k = 3) for more targeted campaigns. That is a legitimate trade of statistical separation for business granularity, but it was not the criterion fixed for this run.

### The loop back: a preprocessing error found during interpretation

While inspecting individual customers in the high-value cluster, one record stood out. Customer 12346 has a single invoice worth £77,183.60, which puts him in cluster 1. The raw data shows why:

| Invoice | Product | Quantity | Unit price |
|---|---|---:|---:|
| 541431 | Medium ceramic top storage jar | 74,215 | £1.04 |
| C541433 | Medium ceramic top storage jar | −74,215 | £1.04 |

The order was placed at 10:01 on January 18, 2011, and cancelled at 10:17 the same morning. Preprocessing rule 1 removed the cancellation line but kept the original purchase. The customer's net spend is £0, but the RFM table credits him with £77,184.

This is not an isolated case. Across the dataset, cancellation lines with a customer ID total **−£611,342** in value across **1,589 customers**. That amount is still counted in monetary value, equal to 6.9% of retained revenue. Dropping cancellations was a defensible rule for basket mining, where a cancelled line is not a co-purchase. For RFM, the correct treatment is to *net* each cancellation against the customer's spend.

This is exactly the iteration the KDD process is designed for, so I ran it.

### The second iteration

I revised preprocessing for the customer table. Cancellation lines that carry a customer ID are kept as negative revenue, monetary value becomes net spend, and frequency and recency count only purchase invoices. The basket matrix is unchanged, because a cancelled line is not a co-purchase. Sixteen customers with zero or negative net spend drop out, including customer 12346. I then re-ran Transformation and Mining.

| Segment | Customers | Mean net spend (£) | Revenue share |
|---|---:|---:|---:|
| Active / high-value | 1,658 (38.4%) | 4,232 | 84.4% |
| Lapsed / occasional | 2,664 (61.6%) | 487 | 15.6% |

*Table 6. Segments after netting cancellations.*

The result is reassuring and still instructive. Silhouette again picks k = 2 (0.432), the shares barely move, and only **12 of 4,338 customers change segment**. The segment structure was robust. The customer-level numbers were not: net revenue across segmented customers is £8.31 million, not £8.91 million, and a customer-value report built on the first iteration would have ranked a £0 customer among the top accounts. Without running the loop, the robustness of the segments would have been an assumption.

### Do the rules hold over time?

I re-measured the top 15 rules separately on December 2010–August 2011 and on September–December 2011. All 15 keep a lift of at least 5 in both periods. The design-variant rules (teacups, lunch boxes, alarm clocks) are the most stable. The Christmas paper-chain kits are the most seasonal: in the autumn they appear together in four times as many invoices, but their lift falls from 28 to 5, because before Christmas so many baskets contain them that their co-occurrence is no longer surprising.

### Evaluation against the discovery objective

| Criterion | Segments | Rules |
|---|---|---|
| Valid | Yes, after netting cancellations | Yes, for co-occurrence within the top 100 products |
| Novel | Low — confirms a known concentration pattern | Low — mostly same-line variants |
| Potentially useful | Yes — clear retention vs. win-back split | Yes — collection merchandising and joint stock planning |
| Understandable | Yes — four numbers per segment | Yes — named products with lift |
| Stable over time | Not tested across periods | Yes — all top-15 rules hold in both halves of the year |

*Table 7. Evaluation of discovered patterns against Fayyad et al.'s criteria.*

The remaining open question is whether segment membership is stable from quarter to quarter.

## What KDD Emphasizes

Compared with CRISP-DM and SEMMA, KDD places the most weight on the gap between a pattern and *knowledge*. A pattern is only knowledge once it has been interpreted against domain context and its validity checked. In this project, the mining algorithms ran without error and produced a clean silhouette score and high lift values. Interpretation was what exposed the cancellation problem, and it is also what showed that the top rules were less novel than their lift values suggest. Completing the loop showed something a single pass cannot: which conclusions survive a correction (the segments) and which do not (the customer values).

## Reproduce It

```bash
git clone https://github.com/ferociouslion555/data-mining-methodologies-ameya-mathew.git
cd data-mining-methodologies-ameya-mathew
pip install -r requirements.txt
cd kdd-online-retail/analysis
python kdd_selection.py && python kdd_preprocess.py && python kdd_transform.py && python kdd_mining.py && python kdd_interpret.py
```

The complete analysis, including the second iteration and the stability check, is in one notebook: [open it in Colab](https://colab.research.google.com/github/ferociouslion555/data-mining-methodologies-ameya-mathew/blob/main/kdd-online-retail/notebooks/KDD_Online_Retail.ipynb) and choose *Runtime → Run all*.

*Video walkthrough: [watch on YouTube](https://www.youtube.com/watch?v=qcxt4CgJ60o)*

*Companion articles: [CRISP-DM on NYC taxi trip duration](https://medium.com/@ameya.mathew/from-business-question-to-deployed-prototype-a-crisp-dm-walkthrough-on-nyc-taxi-trip-duration-3a08ab696c95) · [SEMMA on student performance](https://medium.com/@ameya.mathew/sample-explore-modify-model-assess-predicting-student-outcomes-with-semma-484bf19cad54)*

**Reference:** U. Fayyad, G. Piatetsky-Shapiro, and P. Smyth, "From data mining to knowledge discovery in databases," *AI Magazine*, vol. 17, no. 3, pp. 37–54, 1996.

**Tags:** Data Science · KDD · Customer Segmentation · Market Basket Analysis · Python
