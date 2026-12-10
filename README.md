# Customer Segmentation: RFM Scoring vs. K-Means Clustering

Do 8 behavioural features find more useful customer groups than a summed RFM score? Tested on 1,468 e-commerce customers and ~53,000 purchase lines from 2019.

**In short**

- **Three segments with very different value.** "Champions" are 48.5% of customers but 74.9% of revenue, and they repurchase about every 66 days.
- **The two methods disagree on half the customers.** RFM scoring and K-Means put customers in the same group only 49.2% of the time. 335 customers that RFM scored as low value are repeat buyers under K-Means ($879,941 in revenue, under one reasonable RFM cutoff).
- **The structure is real, and features mattered more than the algorithm.** A second algorithm (Agglomerative, Ward) found nearly the same clusters (ARI 0.876).

![PCA 2D projection of customer segments](images/pca_scatter_relabeled.png)

---

## Results

| Segment | Customers | % of total | Revenue share | Avg Recency | Avg Frequency | Avg Monetary |
|---|---|---|---|---|---|---|
| Champions | 712 | 48.5% | 74.9% | 112 days | 3.3 days | $4,654 |
| One-Time Buyers | 590 | 40.2% | 24.7% | 173 days | 1.0 days | $1,849 |
| At-Risk | 166 | 11.3% | 0.4% | 188 days | 1.1 days | $107 |

Frequency is the number of distinct purchase days. Model fit: silhouette 0.336, Davies-Bouldin 1.231 (K-Means).

![Cluster behavioral profiles](images/radar_profiles_relabeled.png)

## What each segment means for marketing

- **Champions** generate 75% of revenue, a classic Pareto pattern. Their ~66-day average repurchase interval is a concrete number to act on: re-engagement timed around day 60 matches their natural buying rhythm.
- **One-Time Buyers** spent a meaningful amount in a single visit (avg $1,849) but never returned. The priority is understanding why the first purchase did not lead to a second one, not a win-back campaign.
- **At-Risk** customers are 11% of the base but only 0.4% of revenue. Heavy win-back spending here is unlikely to pay off.

## Conclusion

On this dataset, K-Means on 8 behavioural features is the better fit than summed RFM scoring. It separates customers that a single summed score puts in the same bucket. The main driver was **feature engineering, not the algorithm**: K-Means and Agglomerative gave essentially the same answer on the same 8 features.

---

<details>
<summary><b>Methodology</b></summary>

**1. Outliers: judgement, not deletion.** Quantity max = 900, total_amount max = $10,512. 1,345 transactions (2.5%) were above the 99th percentile, spread across 553 customers and concentrated in the Office category (low unit price, high quantity: genuine bulk buying, not errors). Decision: winsorise and log-transform at the customer level rather than drop transactions.

**2. Feature definitions, explained, not assumed.**
- **Frequency** = count of unique purchase *days*, not raw transaction count, because many customers place several line-item orders on the same day.
- **Monetary** = sum of `quantity × unit_price` per customer.
- Frequency and Monetary winsorised at the 99th percentile, then log1p transformed. Recency left as is (already bounded 1–365 days).
- 8 features in total: `log_recency`, `log_frequency`, `log_monetary`, `avg_order_value`, `category_diversity`, `coupon_use_rate`, `avg_interpurchase_days`, `is_single_day_buyer`.

**3. Choosing K across three metrics.** After StandardScaler, K=2 to K=10 were compared on inertia (elbow), silhouette and Davies-Bouldin. Silhouette peaked at K=2 (0.352), with K=3 close behind (0.336). K=3 was chosen as a stated trade-off: K=2 is statistically cleanest but only splits customers in two, while K=3 is next best on all three metrics and gives segments a team can act on.

**4. Checking the clusters with a second algorithm.** The K-Means result was compared with Agglomerative Clustering (Ward linkage) on the same features. ARI = 0.876, so the structure comes from the data, not from K-Means' assumption of spherical clusters.

**5. Comparison with traditional RFM scoring.** A quintile RFM score (R + F + M, 1–5 each; 12+ = Champions, 8+ = Dormant, below = At-Risk) agreed with the K-Means segments for only 49.2% of customers. The largest difference: 335 customers scored as low value by RFM were classified by K-Means as high-value repeat buyers, together worth $879,941 in revenue.

*Caveat: the RFM cutoffs (12/8) are a choice, so the dollar figure depends on where they are drawn. Read it as "K-Means groups this revenue differently from one reasonable RFM scheme", not as a general measure of RFM's flaws.*

</details>

<details>
<summary><b>Data</b></summary>

Five CSVs in `data/`, originally with Korean column names, renamed to English when loading.

| File | Rows | Description |
|---|---|---|
| `Customer_info.csv` | 1,468 | customer_id, gender, region, tenure_months |
| `Onlinesales_info.csv` | 52,924 | line-item transaction log (25,061 unique transaction IDs) |
| `Discount_info.csv` | 204 | monthly coupon codes and discount rates by category |
| `Marketing_info.csv` | 365 | daily offline/online marketing spend |
| `Tax_info.csv` | 20 | GST rate by category |

All 5 tables have no missing values or duplicates, and all 1,468 customer IDs match between the transaction log and the customer table.

</details>

<details>
<summary><b>Limitations and next steps</b></summary>

- **The 2D picture is a simplification.** The PCA projection explains 63% of variance, and a silhouette of 0.336 is weak to moderate. The clusters hold up across two algorithms, but their boundaries in 8 dimensions are less sharp than the scatter plot suggests.
- **No check against future behaviour.** Without ground truth, the next step would be testing whether these segments predict next-quarter repeat purchase, churn or lifetime value.
- **K=4 and K=5 were not explored** beyond the elbow plot. They might split Champions into narrower groups.

**Note on naming.** The notebook labels the second segment "Dormant Spenders", which implies customers who used to return and stopped. In fact 98.8% of them bought on a single day only, so this README calls them **One-Time Buyers**. The marketing response differs: first-repeat conversion instead of win-back. The charts in `images/` use the corrected label.

</details>

## Repo structure

```
customer-segmentation/
├── README.md
├── notebook/
│   └── Customer_Clustering_Project.ipynb   # full analysis
├── data/                                    # source CSVs
└── images/                                  # charts (relabelled segment)
```

**Tech stack:** Python, pandas, NumPy, scikit-learn (KMeans, AgglomerativeClustering, PCA), SciPy, Matplotlib, Seaborn
