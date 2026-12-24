import pandas as pd
import streamlit as st

st.header("Project 2 — Workforce Welfare & Attrition Prediction")
st.caption("NG Advisory Co. | Baseline Logistic Regression Pipeline | Holdout Set (n = 294, 47 Actual Leavers)")

col1, col2, col3, col4 = st.columns(4)
col1.metric("Holdout ROC-AUC", "0.810")
col2.metric("PR-AUC", "0.593")
col3.metric("5-Fold CV AUC", "0.831")
col4.metric("Optimal Threshold", "0.25")

st.subheader("Interactive Threshold Explorer (Step 32 Results)")
thresh_data = pd.DataFrame([
    {"Threshold": 0.10, "Precision": 0.313, "Recall": 0.766, "F1": 0.444, "Flagged": 115, "Caught": 36, "Missed": 11},
    {"Threshold": 0.15, "Precision": 0.367, "Recall": 0.702, "F1": 0.482, "Flagged": 90,  "Caught": 33, "Missed": 14},
    {"Threshold": 0.20, "Precision": 0.429, "Recall": 0.638, "F1": 0.513, "Flagged": 70,  "Caught": 30, "Missed": 17},
    {"Threshold": 0.25, "Precision": 0.484, "Recall": 0.638, "F1": 0.550, "Flagged": 62,  "Caught": 30, "Missed": 17},
    {"Threshold": 0.30, "Precision": 0.500, "Recall": 0.511, "F1": 0.505, "Flagged": 48,  "Caught": 24, "Missed": 23},
    {"Threshold": 0.35, "Precision": 0.537, "Recall": 0.468, "F1": 0.500, "Flagged": 41,  "Caught": 22, "Missed": 25},
    {"Threshold": 0.40, "Precision": 0.645, "Recall": 0.426, "F1": 0.513, "Flagged": 31,  "Caught": 20, "Missed": 27},
    {"Threshold": 0.45, "Precision": 0.655, "Recall": 0.404, "F1": 0.500, "Flagged": 29,  "Caught": 19, "Missed": 28},
    {"Threshold": 0.50, "Precision": 0.640, "Recall": 0.340, "F1": 0.444, "Flagged": 25,  "Caught": 16, "Missed": 31},
    {"Threshold": 0.55, "Precision": 0.682, "Recall": 0.319, "F1": 0.435, "Flagged": 22,  "Caught": 15, "Missed": 32},
    {"Threshold": 0.60, "Precision": 0.812, "Recall": 0.277, "F1": 0.413, "Flagged": 16,  "Caught": 13, "Missed": 34},
])

selected_t = st.select_slider(
    "Decision Threshold (Recommended: 0.25)",
    options=thresh_data["Threshold"].tolist(),
    value=0.25,
)
row = thresh_data[thresh_data["Threshold"] == selected_t].iloc[0]

m1, m2, m3, m4 = st.columns(4)
m1.metric("Recall (Leavers Caught)", f"{row['Recall']:.3f}", f"{int(row['Caught'])} / 47 caught")
m2.metric("Precision", f"{row['Precision']:.3f}")
m3.metric("F1-Score", f"{row['F1']:.3f}")
m4.metric("Missed Leavers", f"{int(row['Missed'])}", f"{int(row['Flagged'])} flagged")

st.subheader("Top Statistically Significant Attrition Drivers (p < 0.05)")
drivers = pd.DataFrame([
    {"Driver": "OverTime_Yes", "Odds Ratio": "7.08x", "p-value": "< 0.0001", "Effect": "Risk"},
    {"Driver": "BusinessTravel_Travel_Frequently", "Odds Ratio": "7.75x", "p-value": "< 0.0001", "Effect": "Risk"},
    {"Driver": "JobRole_Sales Representative", "Odds Ratio": "15.26x", "p-value": "0.0283", "Effect": "Risk"},
    {"Driver": "JobRole_Laboratory Technician", "Odds Ratio": "8.03x", "p-value": "0.0003", "Effect": "Risk"},
    {"Driver": "YearsSinceLastPromotion", "Odds Ratio": "1.73x", "p-value": "0.0004", "Effect": "Risk"},
    {"Driver": "EnvironmentSatisfaction", "Odds Ratio": "0.61x", "p-value": "< 0.0001", "Effect": "Protective"},
    {"Driver": "JobSatisfaction", "Odds Ratio": "0.65x", "p-value": "< 0.0001", "Effect": "Protective"},
    {"Driver": "WorkLifeBalance", "Odds Ratio": "0.73x", "p-value": "0.0019", "Effect": "Protective"},
])
st.dataframe(drivers, use_container_width=True, hide_index=True)

st.markdown("""
**3-Point Workforce Welfare Action Plan**
1. **Cap & Monitor Chronic Overtime:** Rebalance workloads for repeat overtime + low work-life balance.
2. **Targeted Check-Ins:** Quarterly stay-interviews for Sales Reps, Lab Techs, and frequent travelers flagged above `t = 0.25`.
3. **Break Promotion Stagnation:** Clear progression milestones for rising `YearsSinceLastPromotion`.
""")
