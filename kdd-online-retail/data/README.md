# Data: UCI Online Retail

| Item | Detail |
|---|---|
| File | `Online_Retail.xlsx` (22.6 MB, committed) |
| Source | UCI Machine Learning Repository, *Online Retail*, dataset 352: https://archive.ics.uci.edu/dataset/352/online+retail |
| Content | 541,909 transaction lines, 01/12/2010–09/12/2011, from a UK-based non-store online retailer of all-occasion gifts; many customers are wholesalers |
| Columns | `InvoiceNo` (prefix "C" = cancellation), `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice` (GBP), `CustomerID`, `Country` |
| Also distributed on | Kaggle (several mirrors of the same UCI file) |

**Citation.** D. Chen, S. L. Sain, and K. Guo, "Data mining for the online retail industry: A case study of RFM model-based customer segmentation using data mining," *J. Database Marketing & Customer Strategy Management*, vol. 19, no. 3, pp. 197–208, 2012.

Large intermediate files produced by the notebook (`artifacts/clean_transactions.csv`, `artifacts/preprocessing_audit.csv`) are excluded from Git by `.gitignore` and regenerate in about a minute.
