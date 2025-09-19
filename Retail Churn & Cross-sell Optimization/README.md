# Retail Churn & Cross‑sell Optimization

**Role:** Data Analyst · **Domain:** Retail · **Status:** Completed

## 60‑second summary
I mapped retention and built cross‑sell bundles that make sense to customers. The dashboard mixes **cohort retention**, simple **RFM**, and **association rules** to drive action without guesswork.

---

## 1) Problem
Growth asked: where are we losing repeat customers, and which product pairs should we promote that won’t hurt margin?

## 2) Data and schema
```
DimCustomer(customer_id, segment, cohort_month, state)
DimProduct(product_id, category, subcategory)
DimDate(date_key, date, month, year)

FactOrders(order_id, customer_id, product_id, order_dt, qty, price, revenue, returned_flag, date_key)
```
Why this shape: order line grain supports both margin math and bundle mining.

## 3) KPIs
Churn rate (no order in 90 days), Repeat rate, AOV, Attach rate for bundle offers.

## 4) Techniques I learned (and would reuse)
- **Cohort heatmap:** activity by months‑since‑first‑purchase. Easy to explain patterns.
- **RFM scoring:** quick lift in prioritization with minimal engineering.  
- **Association rules:** used **lift** and **conviction** to filter noisy pairs; matched with margin to avoid bad promos.
- **Guardrails:** flagged pairs with high return rate; filtered out cannibal pairs.
- **Storytelling:** added a simple “**next best bundle**” card driven by a parameter, not a black box.

## 5) Decisions & tradeoffs
- **Kept:** human‑checkable bundles only.  
- **Cut:** complex sequence models until data volume grows.

## 6) Results snapshot
- Month 3 and 6 are the big drop‑offs. Targeted two email plays that recovered a small but steady cohort.  
- Two bundles with high lift and margin showed clear attach‑rate gains in tests.

## 7) Reproduce
1. Build cohort and RFM views from `sql/examples.sql`.  
2. Run association rules in the notebook and import the top pairs.  
3. Refresh the BI dashboard and screenshot the cohort + bundles panel.

## 8) Snippets
**Monthly cohort retention**
```sql
WITH first_buy AS (
  SELECT customer_id, MIN(DATE_TRUNC('month', order_dt)) AS cohort_month
  FROM FactOrders GROUP BY 1
),
months AS (
  SELECT customer_id, DATE_TRUNC('month', order_dt) AS order_month
  FROM FactOrders
)
SELECT fb.cohort_month, m.order_month, COUNT(DISTINCT m.customer_id) AS active_customers
FROM first_buy fb
JOIN months m USING(customer_id)
GROUP BY 1,2
ORDER BY 1,2;
```

## 9) What I’d do next
- Add **CLV** and funnel to rank plays by revenue not clicks.