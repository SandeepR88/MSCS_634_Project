# MSCS 634 – Deliverable 4: Final Insights, Recommendations, and Presentation

## Project overview
This repository presents the completed MSCS 634 Online Retail data-mining project. It consolidates the executed analysis from Deliverables 1–3 and summarizes the final results, practical recommendations, limitations, and ethical considerations.

## Dataset
- **Source:** Chen, D. (2015), UCI Machine Learning Repository, Online Retail.
- **Period:** 1 December 2010 to 9 December 2011.
- **Original size:** 541,909 transaction-line rows and 8 attributes.
- **Attributes:** InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country.
- **License/source citation:** https://doi.org/10.24432/C5BW33

The dataset was chosen because it provides transaction-level information about products, quantities, prices, dates, customer identifiers, and countries. It supports invoice revenue estimation, high-value invoice classification, RFM customer segmentation, and market-basket association analysis.

## Data preparation and EDA
The executed notebook reports:
- 5,268 exact duplicate rows removed.
- 536,641 cleaned rows retained after duplicate and required-field filtering.
- 524,878 positive-sales transaction lines.
- 19,960 positive-sales invoices.
- 3,922 products, 4,338 customers with known IDs, and 38 countries.
- Positive-sales revenue: **£10,642,110.80**.
- Missing CustomerID values were retained for transaction-level analysis and excluded from customer-level RFM calculations.
- Cancellation invoices, negative quantities/returns, and non-positive unit prices were not treated as ordinary positive sales.

Monthly revenue peaked in November 2011 at **£1,503,866.78**. The United Kingdom accounted for **£9,001,744.09** of positive-sales revenue, substantially more than any other country. Quantity and revenue were strongly related in the cleaned transaction data; extreme values were reviewed as potential legitimate bulk orders rather than automatically deleted.

## Modeling results

### Regression
Invoice-level modeling used 19,960 invoices and a 20% held-out test set (3,992 invoices). Three-fold shuffled cross-validation was conducted on the training data.

| Model | CV mean R² | Test R² | Test RMSE | Test MAE |
|---|---:|---:|---:|---:|
| Ridge Regression | 0.637 | 0.791 | £392.54 | £172.88 |
| Random Forest | **0.766** | **0.921** | **£240.47** | **£79.27** |

Random Forest was the best regression model. Its leading feature importances were TotalQuantity (0.405), LogTotalQuantity (0.390), MedianUnitPrice (0.056), and QuantityPerLine (0.042).

### Classification
High-value invoices were defined as invoices with revenue greater than or equal to the median invoice revenue, **£303.30**. The classes were approximately balanced. The held-out test set contained 3,992 invoices.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Tuned Decision Tree | **0.8968** | 0.883 | 0.915 | **0.8987** | **0.9603** |
| k-NN (k=7) | 0.7660 | 0.785 | 0.733 | 0.7580 | 0.8457 |

The tuned Decision Tree used Gini criterion, max depth 8, min samples leaf 10, and min samples split 25. Its confusion matrix had TN=1,753, FP=242, FN=170, TP=1,827.

### Clustering
K-Means was applied to customer RFM features (Recency, Frequency, Monetary), after log transformation and standardization. K=2 had the highest silhouette score among K=2–6: **0.4328**.

| Segment | Customers | Share | Median recency | Median frequency | Median monetary |
|---|---:|---:|---:|---:|---:|
| Less-active / lower-spend | 2,672 | 61.6% | 96 days | 1 invoice | £363.08 |
| Active / higher-spend | 1,666 | 38.4% | 16 days | 6 invoices | £2,061.08 |

These are historical behavioral profiles, not permanent customer labels.

### Association rule mining
Apriori analyzed **13,569 retained non-empty invoice baskets** using the **40 most frequent stock codes**. Minimum support was 0.015 (at least 204 baskets); rules were filtered to confidence ≥0.20 and lift >1.0. **765 rules** met the filters.

A high-lift rule was: Roses Regency Teacup and Saucer + Jam Making Set with Jars → Green Regency Teacup and Saucer (support 0.0154, confidence 0.8327, lift 11.1535). Support is calculated over the filtered 13,569 baskets, not all invoices.

## Main recommendations
1. Use Random Forest as an invoice-value estimation aid only after basket composition is available; validate on a chronological holdout before operational use.
2. Pilot win-back campaigns for the less-active/lower-spend segment and loyalty or relevant complementary-product offers for the active/higher-spend segment.
3. Test Regency-themed bundles and recommendations. Measure incremental conversion, margin, and revenue with controlled experiments.
4. Re-run the analysis on recent transaction data and assess stability by season, country, and customer cohort.

## Important interpretation and limitations
The regression and classification models use attributes derived from the completed invoice basket. They estimate/classify value after basket information is observed; they are not pre-purchase demand forecasts. Random train/test splits do not establish future-period generalization. The dataset represents one retailer and one historical year. The classification threshold is dataset-specific. Clustering depends on RFM definitions, transformations, scaling, and K-Means settings. Association rules describe co-occurrence, not causation, and the analysis is restricted to 40 stock codes and 13,569 filtered baskets.

## Ethical considerations
CustomerID is a pseudonymous identifier and can still create privacy risks when linked with other data. It was used to aggregate customer-level RFM behavior, not as a direct predictor in the supervised models. Public outputs should not expose individual identifiers. A deployment should apply data minimization, access controls, encryption, retention limits, and purpose limitation. Country and purchasing behavior can act as proxies for geographic or socioeconomic differences; assess subgroup errors and campaign outcomes before deployment. Do not use segments or model outputs to deny service or make consequential decisions.

## References
Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33

Chen, D., Sain, S. L., & Guo, K. (2012). Data mining for the online retail industry: A case study of RFM model-based customer segmentation using data mining. *Journal of Database Marketing & Customer Strategy Management, 19*, 197–208. https://doi.org/10.1057/dbm.2012.17

Han, J., Kamber, M., & Pei, J. (2012). *Data mining: Concepts and techniques* (3rd ed.). Morgan Kaufmann.
