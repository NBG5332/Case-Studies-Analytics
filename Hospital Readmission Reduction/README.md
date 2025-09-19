# Hospital Readmission Reduction

**Role:** Data Analyst · **Domain:** Healthcare · **Status:** Completed

## 60‑second summary
I quantified 30‑day readmissions and made the risk actionable for care teams. The key was pairing a clean cohort with **survival curves** and a **simple, fair comparison** across discharge plans.

---

## 1) Problem
Clinical leadership asked: which discharge plans are linked to higher 30‑day readmissions, after adjusting for patient mix?

## 2) Data and schema
- EHR encounters with admit/discharge, DRG, payer, demographics, and discharge plan.

```
DimPatient(patient_id, age_band, sex, payer, zip3)
DimDate(date_key, date, month, year)
DimDiagnosis(drg, category)
DimDischarge(plan_code, plan_desc)

FactEncounters(enc_id, patient_id, admit_dt, discharge_dt, los_days,
               drg, readmit_30d_flag, plan_code, date_key)
```
Why this shape: encounter is the grain; dimensions support stratified views.

## 3) KPIs
Readmission rate (30‑day), Median LOS, Discharge Plan adherence %, High‑risk cohort size.

## 4) Techniques I learned (and would reuse)
- **Cohort hygiene:** first index admission per patient, exclude transfers, align follow‑up windows. Garbage‑in is the biggest risk here.
- **Survival analysis:** **Kaplan‑Meier** curves to show time‑to‑readmission by discharge plan. More honest than single rates.
- **Fair comparisons:** **propensity score matching** to balance age, payer, DRG before comparing plans.
- **Fast sanity checks:** partial dependence style plots made in BI with **bins** for age and LOS; enough to guide clinicians.
- **Clear communication:** tooltips that translate stats into actions: “This plan fits older COPD patients with home oxygen.”

## 5) Decisions & tradeoffs
- **Kept:** simple visual grammar in the dashboard, clinical labels over model jargon.  
- **Cut:** complex uplift models until we had consistent documentation.

## 6) Results snapshot
- Two discharge plans had **statistically higher** readmission risk after matching.  
- The cohort page reduced back‑and‑forth by showing the **index admission** alongside the readmission in one table.

## 7) Reproduce
1. Build cohort views from `sql/examples.sql`.  
2. In the BI file, add survival‑like step lines using month‑since‑discharge bins.  
3. Share the device‑specific layout for nurse managers.

## 8) Snippets
**Index admission per patient**
```sql
WITH first_stay AS (
  SELECT patient_id, MIN(discharge_dt) AS index_disch
  FROM FactEncounters GROUP BY 1
)
SELECT e.*
FROM FactEncounters e
JOIN first_stay f USING(patient_id)
WHERE e.discharge_dt >= f.index_disch;
```

## 9) What I’d do next
- Add **readmission reason** free‑text mining.  
- Build a small **bed‑day avoidance** calculator for finance.