# Video 3 — KDD: Online Retail (target length 9–10 min)

**YouTube title:** KDD Process Walkthrough: Customer Segmentation and Market Basket Analysis on Online Retail Data | Ameya Mathew
**Visibility:** Unlisted (or Public)

**Before recording, have these open in tabs:**
1. GitHub → `kdd-online-retail/`
2. Colab → `notebooks/KDD_Complete.ipynb` (already run)
3. VS Code → `kdd-online-retail/analysis/`
4. A Python cell or terminal ready to show customer 12346 (snippet at the 7:15 mark)

---

### 0:00–0:45 · Introduction
**Screen:** GitHub, `kdd-online-retail/`.

> This is the third walkthrough, on the KDD process: Knowledge Discovery in Databases, as defined by Fayyad and colleagues in 1996. KDD has five stages: Selection, Preprocessing, Transformation, Data Mining, and Interpretation and Evaluation. The idea is that data mining is only one step; the goal is knowledge.

> The data is a year of transactions from a UK online gift retailer. There's no target to predict. I wanted to find customer segments and products that are bought together.

### 0:45–2:00 · Selection
**Screen:** `artifacts/selection/selection_summary.csv`

> 541,909 transaction lines, 25,900 invoices, about 4,000 products and 4,372 customers, December 2010 to December 2011.

> Both of my goals need purchases tied to a customer. A quarter of the lines, about 135,000, have no customer ID, and that's the biggest limit on what this project can discover. There are also about 9,300 cancellation lines. At this stage I only count these problems; I don't delete anything yet.

### 2:00–3:15 · Preprocessing
**Screen:** VS Code, `kdd_preprocess.py`, show the four rules in order.

> Preprocessing applies four rules in a fixed order: drop cancellations, drop missing customers, drop non-positive quantity or price, drop invalid dates. Each removed line is labelled with the first rule that caught it.

**Screen:** `artifacts/preprocessing_summary.csv`

> 397,884 lines remain, 73%. The audit reconciles back to the selection counts. For example, of the 10,600 negative quantities, 9,288 were cancellations and the rest had no customer ID.

> Keep the cancellation rule in mind. It comes back later.

### 3:15–4:30 · Transformation
**Screen:** `kdd_transform.py`, then `fig_01_rfm_distributions.png`

> Transformation builds two representations. The first is RFM per customer: recency, which is days since the last purchase; frequency, the number of orders; and monetary, total spend. All three are heavily skewed. The median customer placed two orders, but one placed 209. So I log-transform and standardize before clustering.

> The second is a basket matrix: one row per invoice and one column for each of the 100 most frequent products, with a 1 if the invoice contains it. Limiting it to 100 products keeps the mining tractable, but it means rules for rarer products can't be found.

### 4:30–6:15 · Data Mining
**Screen:** `kdd_mining.py`, then `cluster_selection.csv`

> For segmentation I ran k-means for k from 2 to 6 and compared silhouette scores. k equals 2 is clearly best at 0.43.

**Screen:** `fig_02_customer_clusters.png`, then `cluster_summary.csv`

> Two segments. Cluster 1 is active customers: about 1,700 of them, buying around 8 times a year and last seen about 26 days ago. Cluster 0 is lapsed or occasional customers: about 2,700, one or two orders, last seen four months ago. Cluster 1 is 38% of customers but 85% of revenue.

**Screen:** `association_rules_interpreted.csv`, top rows

> For product associations I computed support, confidence and lift for every pair of products appearing together in at least 20 invoices, which gives 4,771 rules. The top rule: a customer who buys the green Regency teacup is 18 times more likely than average to buy the pink one in the same order.

### 6:15–7:15 · Interpretation: the rules
> Look at the whole top of the list: teacups in different colours, Spaceboy and Dolly Girl lunch boxes, alarm clocks in green, red and pink. Almost every strong rule links variants of the same product line.

> That's valid, but by Fayyad's standard it isn't novel. A merchandiser already expects people to buy matching teacups. The useful reading is practical: these lines sell as collections, so show all the variants together and plan their stock together. Lift is co-occurrence, not causation, and many of these buyers are wholesalers restocking a range.

### 7:15–8:45 · Interpretation: the loop back
> The most important result of the project came from looking at individual customers.

**Screen:** Run this in Colab or a terminal from the `kdd-online-retail` folder:
```python
import pandas as pd
raw = pd.read_excel('data/Online_Retail.xlsx')
raw[raw.CustomerID == 12346][['InvoiceNo','InvoiceDate','Description','Quantity','UnitPrice']]
```
> Customer 12346 is in the high-value cluster with £77,000 of spending. But here's the raw data: he ordered 74,215 storage jars at 10:01 and cancelled the whole order at 10:17. My preprocessing removed the cancellation line but kept the original order. His real spend is zero.

> Across the dataset, cancelled orders worth about £611,000, from roughly 1,600 customers, are still counted in monetary value. That's almost 7% of revenue.

> This is the loop KDD is built around. Interpretation found an error in preprocessing. The fix is to net cancellations against each customer's spend and then rerun transformation and mining. Until that's done, the segments are provisional. The basket rules aren't affected, because a cancelled line was never a real co-purchase.

### 8:45–9:30 · Close
**Screen:** Medium article, evaluation table.

> Compared with CRISP-DM and SEMMA, KDD puts the weight on the gap between a pattern and real knowledge. The algorithms ran without any errors. Interpretation is where I found that the top rules weren't novel and that a high-value customer had actually spent nothing. The write-up is on Medium, linked below. Thanks for watching.

---

**YouTube description (paste):**
```
The five-stage KDD process (Selection, Preprocessing, Transformation, Data Mining, Interpretation/Evaluation) on the UCI Online Retail dataset: auditable cleaning, RFM customer segmentation with k-means, pairwise association rules, and an interpretation-stage discovery that loops back to preprocessing.

GitHub: https://github.com/ferociouslion555/data-mining-methodologies-ameya-mathew/tree/main/kdd-online-retail
Medium article: <paste link>

0:00 Introduction
0:45 Selection
2:00 Preprocessing
3:15 Transformation
4:30 Data Mining
6:15 Interpretation: association rules
7:15 Interpretation: the cancellation loop
8:45 Summary
```
