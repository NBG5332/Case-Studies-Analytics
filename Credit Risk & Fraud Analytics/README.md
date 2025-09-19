# Credit Risk & Fraud Analytics

**Role:** Data Analyst · **Domain:** Banking · **Status:** Completed

## 60‑second summary
I built a credit risk + fraud view that keeps precision high at low fraud rates. The dashboard combines **PD (probability of default) signals** with **transaction anomalies**, and explains them to non-technical users with simple **risk bands** and a geo heatmap.

---

## 1) Problem
Underwriting needed faster decisions with fewer false positives. Operations wanted a single place to review **high‑risk applications** and **suspicious transactions**, without jumping between tools.

## 2) Data and schema
- Applications, bureau features, transactions, and county-level risk scores.  
- I modeled two facts and shared dimensions.

```
DimCustomer(customer_id, age_band, segment)
DimGeo(geo_id, state, county, risk_index)
DimDate(date_key, date, month, year)

FactApplications(app_id, customer_id, score, dti, ltv, income, approved_flag, default_flag, date_key, geo_id)
FactTransactions(txn_id, customer_id, amount, channel, mcc, is_fraud_label, date_key, geo_id)
```
Why this shape: separate **application-level** risk from **transaction-level** anomalies but keep joins simple for the dashboard.

## 3) KPIs
- Approval rate, Default rate, Fraud precision/recall, Manual review rate, Geo risk uplift.

## 4) Techniques I learned (and would reuse)
- **Class imbalance tactics:** tuned **precision‑recall** rather than accuracy; used **PR‑AUC** as my north star.
- **Risk calibration:** post‑model **isotonic regression** to align predicted PD with observed default buckets. Easier for business to trust.
- **Anomaly detection comparison:** Isolation Forest vs simple **robust z‑score** on rolling spend. For speed, the z‑score wins as a first pass.
- **Drift monitoring:** **PSI** (Population Stability Index) on key features per month. Caught seasonality before it surprised us.
- **Explainability for ops:** grouped drivers into **risk bands** with plain language tooltips instead of raw SHAP plots.

## 5) Decisions & tradeoffs
- **Kept:** simple anomaly baseline for explainability.  
- **Cut:** complex graph features after tests showed small lift but big maintenance.  
- **Why:** ROI and support burden matter for analytics in production.

## 6) Results snapshot
- Precision at selected threshold > 0.90 with recall ~0.35 (good for low-prevalence fraud).  
- Applications with top decile PD + anomaly flags were **3.1x** more likely to be manual‑reviewed *and* approved safely.

## 7) Reproduce
1. Run the SQL views in `sql/examples.sql` to build aggregates.  
2. Open the BI file and refresh.  
3. Use the “Risk Band” slicer to see how thresholds change precision/recall.

## 8) Snippets
**Rolling 30‑day spend per customer**
```sql
SELECT customer_id,
       SUM(amount) OVER (
         PARTITION BY customer_id
         ORDER BY date
         RANGE BETWEEN INTERVAL '30' DAY PRECEDING AND CURRENT ROW
       ) AS spend_30d
FROM FactTransactions;
```

## 9) What I’d do next
- Add **account‑to‑account graphs** to catch synthetic identities.  
- Schedule PSI alerts and threshold checks in CI.