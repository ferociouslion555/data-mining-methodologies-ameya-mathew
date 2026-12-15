# KDD Report: Customer Segments and Product Associations in Online Retail

Student: Ameya Mathew
SJSU ID: 019110936
Course: CMPE 255 Data Mining, Fall 2026

Executable version: [`notebooks/KDD_Online_Retail.ipynb`](../notebooks/KDD_Online_Retail.ipynb) · Critique and revision history: [`critique_log.md`](critique_log.md)

## Summary

This report applies the Knowledge Discovery in Databases (KDD) process of Fayyad, Piatetsky-Shapiro, and Smyth (1996) to the UCI Online Retail data: 541,909 transaction lines from a UK online gift retailer, December 2010 to December 2011. Two kinds of pattern were sought: customer segments and product co-occurrence rules. K-means on log-standardized recency, frequency, and monetary (RFM) features found two segments. 38% of customers produce about 85% of revenue. The strongest association rules link colour or design variants of the same product line, with lift between 10 and 18. While interpreting the results, an error was found in preprocessing: dropping cancellation lines left the cancelled purchases counted as spend (about £611,000 across 1,589 customers). In line with KDD's iterative design, preprocessing was revised and the later steps re-run. The segment structure proved robust: only 12 of 4,338 customers changed segment. Individual customer values, however, were corrected. A temporal check showed that all 15 top rules hold in both halves of the year.

## Process mapping

| Fayyad et al. step | Stage | Section |
|---|---|---|
| 1. Understand the domain and goals | Prior knowledge | §0 |
| 2. Create a target data set | Selection | §1 |
| 3. Clean and preprocess | Preprocessing | §2; revised in §6 |
| 4. Reduce and project | Transformation | §3 |
| 5–7. Choose the method, algorithm, and parameters; mine | Data Mining | §4 |
| 8. Interpret; return to earlier steps if needed | Interpretation/Evaluation | §5–6 |
| 9. Act on the knowledge | Interpretation/Evaluation | §7 |

*Table 1. Fayyad et al.'s nine steps and the five-stage condensation used here.*

## 0. Domain and discovery goals

The retailer is UK-based, sells mainly all-occasion gifts, and has many wholesale customers. The goals were exploratory: (1) find behavioural customer groups that justify different retention strategies; and (2) find products bought together often enough to inform merchandising. Patterns are judged on Fayyad et al.'s criteria: valid, novel, potentially useful, and understandable.

## 1. Selection

| Property | Value |
|---|---:|
| Transaction lines / columns | 541,909 / 8 |
| Date range | 2010-12-01 to 2011-12-09 |
| Distinct invoices / stock codes / customer IDs | 25,900 / 4,070 / 4,372 |
| Lines without customer ID | 135,080 (24.9%) |
| Cancellation lines (`InvoiceNo` starts with "C") | 9,288 |
| Non-positive quantity / price | 10,624 / 2,517 |

*Table 2. Selection inventory (`artifacts/selection/selection_summary.csv`).*

The United Kingdom accounts for 91.4% of lines. Monthly invoice counts rise from September to November 2011, consistent with seasonal gift buying (`fig_00_monthly_invoices.png`). Both goals require purchases attributable to a customer, so lines without a customer ID are excluded in the next stage. All countries and the full date range are retained, because foreign wholesale customers are part of the business.

## 2. Preprocessing

Four rules are applied in order, and the first rule that removes a line is recorded (`artifacts/preprocessing_summary.csv`). 9,288 cancellation lines and 134,697 lines without a customer ID were removed, plus 40 lines with zero price. 397,884 lines (73.4%), 18,532 invoices, and 4,338 customers remain. Of the 10,624 non-positive quantities, 9,288 are cancellations and 1,336 lack a customer ID, so the quantity rule removes nothing further. This stage is revised in §6.

## 3. Transformation

**RFM table.** For each customer, recency is the number of days since the last purchase, measured from 10 December 2011; frequency is the number of distinct invoices; and monetary is total revenue. All three are strongly right-skewed (`fig_01_rfm_distributions.png`). The median customer placed 2 orders and spent £674, while the maximum customer placed 209 orders and spent £280,206. The features are therefore log-transformed and standardized before clustering.

**Basket matrix.** Each invoice containing at least one of the 100 most frequent products becomes a binary row: 15,219 invoices × 100 products, with a mean of 5.2 products per invoice. Restricting to the top 100 products keeps mining to 4,950 pairs, but it means rules for rarer products cannot be found.

## 4. Data Mining

**Segmentation.** K-means (20 initializations, seed 42) was run for k = 2 to 6.

| k | 2 | 3 | 4 | 5 | 6 |
|---|---:|---:|---:|---:|---:|
| Silhouette | **0.433** | 0.337 | 0.337 | 0.316 | 0.313 |

*Table 3. Cluster-count selection (`artifacts/mining/cluster_selection.csv`).*

| Segment | Customers | Mean recency (days) | Mean frequency | Mean monetary (£) | Revenue share |
|---|---:|---:|---:|---:|---:|
| Active / high-value | 1,667 (38.4%) | 25.9 | 8.44 | 4,548 | 85.1% |
| Lapsed / occasional | 2,671 (61.6%) | 134.1 | 1.67 | 498 | 14.9% |

*Table 4. First-iteration segments.*

**Association rules.** For each product pair, support, confidence, and lift were computed, keeping pairs that co-occur in at least 20 invoices. This gives 4,771 rules (`association_rules_interpreted.csv`).

| Antecedent | Consequent | Support | Confidence | Lift |
|---|---|---:|---:|---:|
| Green Regency teacup and saucer | Pink Regency teacup and saucer | 0.030 | 0.67 | 18.2 |
| Pink Regency teacup and saucer | Roses Regency teacup and saucer | 0.029 | 0.78 | 15.2 |
| Spaceboy lunch box | Dolly Girl lunch box | 0.028 | 0.60 | 14.9 |
| Gardeners kneeling pad "Cup of Tea" | Gardeners kneeling pad "Keep Calm" | 0.030 | 0.73 | 14.7 |
| Alarm clock Bakelike, green | Alarm clock Bakelike, red | 0.035 | 0.67 | 11.7 |

*Table 5. Selected top rules by lift.*

## 5. Interpretation and evaluation (first pass)

The segments reflect a familiar concentration of revenue, now quantified for this retailer. They suggest account management for the active group and low-cost win-back campaigns for the lapsed group (Figure 3, `fig_02_customer_clusters.png`). The rules link colour and design variants of the same line. They are valid but not novel. Their practical value is operational: display variants together and stock them as a set. Lift measures co-occurrence, not causation. Many buyers are wholesalers restocking ranges, and with 4,771 pairs tested, some high-lift pairs will arise by chance.

**Validity failure.** The highest-spending customers were inspected individually. Customer 12346 is in the high-value segment with £77,184 from one invoice: 74,215 storage jars ordered at 10:01 on 18 January 2011 and cancelled at 10:17. Rule 1 removed the cancellation line but kept the purchase it reversed. Across the data, 8,905 cancellation lines from 1,589 customers total −£611,342, equal to 6.9% of the revenue counted in the RFM table. The segmentation fails the validity criterion, and KDD prescribes returning to an earlier step.

## 6. Second iteration

**Revised preprocessing for RFM.** Cancellation lines that carry a customer ID are kept as negative revenue. Monetary becomes net spend, while frequency and recency count only purchase invoices. The basket matrix is unchanged, because a cancelled line is not a co-purchase. 16 customers with zero or negative net spend are excluded, leaving 4,322. Customer 12346's spend becomes £0.

| Segment | Customers | Mean recency | Mean frequency | Mean net monetary (£) | Revenue share |
|---|---:|---:|---:|---:|---:|
| Active / high-value | 1,658 (38.4%) | 25.6 | 8.47 | 4,232 | 84.4% |
| Lapsed / occasional | 2,664 (61.6%) | 133.7 | 1.68 | 487 | 15.6% |

*Table 6. Second-iteration segments on net spend (`artifacts/iteration_2/cluster_summary_net.csv`).*

Silhouette again selects k = 2 (0.432). Only 12 of 4,338 customers change segment (`segment_changes_v1_to_v2.csv`). The first-iteration structure was therefore robust, but its customer-level values were wrong: net revenue across segmented customers is £8.31 million rather than £8.91 million.

**Rule stability.** The top 15 rules were re-measured on December 2010–August 2011 (9,334 invoices) and September–December 2011 (5,885 invoices) (`rule_stability.csv`). All keep a lift of at least 5.0 in both periods. The Christmas paper-chain kits are the most seasonal: their co-occurrence rises from 85 to 366 invoices while their lift falls from 28.2 to 5.0. The design-variant rules are the most stable.

## 7. Evaluation of knowledge and action

| Criterion | Segments (net spend) | Association rules |
|---|---|---|
| Valid | Yes, after §6 | Yes, among the top 100 products; stable across periods |
| Novel | Low | Low |
| Potentially useful | Yes: retention vs. win-back | Yes: collection merchandising, joint stocking |
| Understandable | Yes | Yes |

*Table 7. Evaluation against Fayyad et al.'s criteria.*

The recommended actions are: use the net-spend segments for any campaign list; manage high-value customers as accounts and contact them when their purchase gap exceeds their usual interval; display and stock design variants together; and re-run the analysis quarterly.

**Limitations.** The data covers one year from one retailer, and 25% of lines lack a customer ID. Rules are limited to the 100 most frequent products. K-means assumes compact clusters. Silhouette favours coarse partitions, and k = 4 (silhouette 0.337) may suit finer marketing.

## Reference

U. Fayyad, G. Piatetsky-Shapiro, and P. Smyth, "From data mining to knowledge discovery in databases," *AI Magazine*, vol. 17, no. 3, pp. 37–54, 1996.

D. Chen, S. L. Sain, and K. Guo, "Data mining for the online retail industry: A case study of RFM model-based customer segmentation using data mining," *J. Database Marketing & Customer Strategy Management*, vol. 19, no. 3, pp. 197–208, 2012.
