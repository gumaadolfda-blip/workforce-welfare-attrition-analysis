# Workforce Welfare & Attrition Prediction — Project 2 (`NG Advisory Co.`)

An end-to-end workforce analytics and classification project identifying statistically significant attrition drivers and tuning decision thresholds to catch at-risk employees before they resign.

---

## Executive Summary
- **Champion Model:** Baseline `LogisticRegression` pipeline (`clf`), outperforming tree-based models (`RandomForest`, `HistGradientBoosting`) with:
  - **Holdout ROC-AUC:** `0.8102`
  - **Holdout PR-AUC:** `0.5927`
  - **5-Fold Stratified CV ROC-AUC:** `0.8311 ± 0.0219`
- **Threshold Optimization (`t = 0.50` → `t = 0.25`):**
  - Default `t = 0.50` showed **86% accuracy** but only **0.340 recall** (catching just **16 of 47** leavers, missing **31**).
  - Optimized **`t = 0.25`** maximizes **F1-score (`0.550`)**, raises **recall to `0.638`** (catching **30 of 47** leavers), and maintains **`0.484` precision** (62 flagged out of 294 holdout employees — ~21%).

---

## Visual Highlights

### Threshold Optimization (Step 32)
![Leave (1) Metrics vs. Decision Threshold](threshold.png)

### Operational Safety Context (OSHA Severe Injuries)
![Top 8 OSHA Severe Injury Event Types (2015–2025)](output3.png)

---

## Key Statistically Significant Drivers (`p < 0.05`)
*Derived from unpenalized `statsmodels.Logit` on the preprocessed training set (directional evidence; penalized `scikit-learn` pipeline used for prediction).*

### Risk Multipliers (`Odds Ratio > 1`)
| Feature | Odds Ratio | p-value |
| :--- | :---: | :---: |
| `JobRole_Sales Representative` | **15.26x** | 0.0283 |
| `JobRole_Laboratory Technician` | **8.03x** | 0.0003 |
| `BusinessTravel_Travel_Frequently` | **7.75x** | < 0.0001 |
| `OverTime_Yes` | **7.08x** | < 0.0001 |
| `YearsSinceLastPromotion` | **1.73x** | 0.0004 |
| `NumCompaniesWorked` | **1.65x** | < 0.0001 |
| `DistanceFromHome` | **1.50x** | < 0.0001 |

### Protective Factors (`Odds Ratio < 1`)
| Feature | Odds Ratio | p-value |
| :--- | :---: | :---: |
| `TotalWorkingYears` | **0.55x** | 0.0254 |
| `EnvironmentSatisfaction` | **0.61x** | < 0.0001 |
| `JobSatisfaction` | **0.65x** | < 0.0001 |
| `Age` | **0.66x** | 0.0059 |
| `JobInvolvement` | **0.69x** | 0.0002 |
| `WorkLifeBalance` | **0.73x** | 0.0019 |
| `RelationshipSatisfaction` | **0.74x** | 0.0034 |

---

## 3-Point Workforce Welfare Action Plan
1. **Cap & Monitor Chronic Overtime:** Flag repeated overtime paired with low `WorkLifeBalance` or `EnvironmentSatisfaction` for workload rebalancing, shift rotation, or compensatory rest before burnout sets in.
2. **Targeted Check-Ins for High-Risk Roles & Frequent Travelers:** Run quarterly stay-interviews and fatigue reviews for **Sales Representatives**, **Laboratory Technicians**, and frequent travelers flagged above `t = 0.25`.
3. **Break Promotion Stagnation:** Establish clear progression milestones and internal mobility reviews for employees with rising `YearsSinceLastPromotion`—converting tenure into growth rather than exit risk.

---

## Repository Files
- `01_p2_workforce_welfare_plan_analyze.ipynb` — Full EDA, modeling, threshold tuning (Steps 31–32), statistical significance (Step 33), and executive summary (Step 34).
- `threshold.png` — Precision, Recall, and F1-score vs. Decision Threshold plot on the holdout set.
- `output3.png` — Supporting operational safety visual (`Top 8 OSHA Severe Injury Event Types, 2015–2025`).

---

## Author & Contact
**Guma Adolf** — Founder & Lead Data Architect, **NG Advisory Co.** | UAE  
- **LinkedIn:** [linkedin.com/in/gumadolf](https://www.linkedin.com/in/gumadolf)  
- **Portfolio App:** [ng-advisory-co.streamlit.app](https://ng-advisory-co.streamlit.app)  
- **Email:** guma.adolf.da@gmail.com  
- **Phone:** +971 56 123 397 8
