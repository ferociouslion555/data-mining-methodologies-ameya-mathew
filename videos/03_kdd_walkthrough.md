# Video 3 — KDD: Online Retail (target length 10 min)

**YouTube title:** KDD Process Walkthrough: Customer Segmentation and Market Basket Analysis on Online Retail Data | Ameya Mathew
**Visibility:** Unlisted (or Public)

**Before recording, have these open:**
1. Colab: `kdd-online-retail/notebooks/KDD_Online_Retail.ipynb` (*Runtime → Run all*, about 3 min)
2. GitHub, `kdd-online-retail/` folder

---

### 0:00–1:00 · Introduction
**Screen:** Colab, notebook header with the nine-step mapping table.

> This is the third walkthrough, on KDD, Knowledge Discovery in Databases, from Fayyad and colleagues in 1996. They describe nine steps, from understanding the domain to acting on the knowledge, usually condensed into five stages. Data mining is just one of them. The goal is knowledge.

**Screen:** §0 discovery goals.

> The data is a year of transactions from a UK online gift retailer. There's no target. I want customer segments, and products bought together. Every pattern gets judged on Fayyad's criteria: valid, novel, useful, understandable.

### 1:00–2:15 · Selection
**Screen:** the selection summary table, then the country table and Figure 1.

> 541,909 lines, about 26,000 invoices, 4,372 customers. A quarter of the lines have no customer ID, which is the biggest limit on what this project can discover. The UK is 91% of lines, and activity climbs toward Christmas. At this stage I only count problems.

### 2:15–3:15 · Preprocessing
**Screen:** preprocessing table and the reconciliation line.

> Four rules in a fixed order, and each line is labelled with the first rule that removes it. 73% of lines remain. The audit reconciles: of the 10,624 negative quantities, 9,288 are cancellations and the rest have no customer ID. Remember the cancellation rule. It comes back later.

### 3:15–4:15 · Transformation
**Screen:** RFM describe table, then Figure 2.

> Two representations. The first is RFM per customer: recency, frequency, monetary. All three are very skewed. The median customer has two orders, and the top one has 209. So I log-transform and standardize. The second is a basket matrix, invoices by the 100 most frequent products.

### 4:15–5:45 · Data Mining
**Screen:** silhouette table, then the segment table with revenue shares.

> K-means for k from 2 to 6. Silhouette picks 2. Active customers: 38% of customers but 85% of revenue. Lapsed customers: one or two orders, gone for four months.

**Screen:** top rules table.

> For associations, I compute support, confidence and lift for every product pair bought together at least 20 times. Top rule: a customer who buys the green Regency teacup is 18 times more likely than average to buy the pink one.

### 5:45–6:30 · Interpretation
**Screen:** Figure 3, then scroll the rules again.

> Almost every strong rule is colour variants of the same line: teacups, lunch boxes, alarm clocks. That's valid, but it isn't novel. The practical value is to show and stock those lines as collections.

### 6:30–8:30 · The loop back
**Screen:** §5.1 output: top-5 customers, then customer 12346's two raw rows, then the £611,342 line.

> Then I checked the top customers one by one. Customer 12346 has £77,000 of spend. But look at the raw data: he ordered 74,215 storage jars at 10:01 and cancelled at 10:17. My preprocessing dropped the cancellation but kept the order. Across the data, £611,000 of cancelled orders were still counted as spend.

> That fails the validity test, and KDD says to go back. So I did.

**Screen:** §6 output (16 customers excluded; 12346 net spend £0.00), then the new segment table and the cross-tab.

> Second iteration: cancellations are netted against each customer's spend. Sixteen customers end up at zero or below and drop out. Then I re-cluster. And the result: still two segments, the same shares, and only 12 of 4,338 customers change segment. The structure was robust, but the individual customer values were wrong. Without running the loop, I'd only be assuming that.

**Screen:** rule stability table.

> I also checked whether the rules hold over time. All 15 top rules hold in both halves of the year. The Christmas paper chains are the most seasonal: they're bought together four times more often in autumn, but their lift drops from 28 to 5, because by then they're in so many baskets.

### 8:30–9:15 · Acting on the knowledge
**Screen:** §7 evaluation table and action list.

> Fayyad's last step is acting on the knowledge: use the net-spend segments, manage high-value customers as accounts, and merchandise product lines as sets.

### 9:15–10:00 · Close
**Screen:** `reports/critique_log.md`, then the Medium article.

> The algorithms ran without any errors. Interpretation is what found a high-value customer who had actually spent nothing. That's the difference between a pattern and knowledge. The article is linked below. Thanks for watching.

---

**YouTube description (paste):**
```
The KDD process (Fayyad et al., 1996) on the UCI Online Retail data: selection, auditable preprocessing, RFM and basket transformations, k-means segmentation, pairwise association rules, and an interpretation stage that finds a preprocessing error, loops back, and re-mines, plus a temporal stability check of the rules.

Colab notebook: https://colab.research.google.com/github/ferociouslion555/data-mining-methodologies-ameya-mathew/blob/main/kdd-online-retail/notebooks/KDD_Online_Retail.ipynb
GitHub: https://github.com/ferociouslion555/data-mining-methodologies-ameya-mathew/tree/main/kdd-online-retail
Medium article: (link coming soon)

0:00 Introduction
1:00 Selection
2:15 Preprocessing
3:15 Transformation
4:15 Data Mining
5:45 Interpretation
6:30 The loop back (second iteration)
8:30 Acting on the knowledge
9:15 Summary
```
