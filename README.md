# Churn-Retention-Analysis

**Author:** Kuldeep Vishwakarma  
**LinkedIn:** [linkedin.com/in/kuldeep-vishwakarma-](https://www.linkedin.com/in/kuldeep-vishwakarma-/)  
**Tech Stack:** SQLite, Python (Pandas, NumPy), Matplotlib, Seaborn

---

## Project Overview
In the competitive OTT streaming landscape, retaining existing subscribers is critical to protecting recurring revenue. This project analyzes multi-table subscriber, billing, and customer support data to identify high-risk user segments, quantify revenue and Customer Lifetime Value (CLTV) erosion, and recommend targeted retention interventions.

> **Dataset Note:** This analysis uses a simulated relational OTT dataset (`customer_churn.db`) structured across three tables (`db_customer`, `db_subscription`, `db_support`) to mirror real-world subscription and support workflows.

---

## Relational Database Schema
Data was extracted from SQLite into Python using parameterized SQL joins while resolving one-to-many ticket duplication and enforcing ordinal priority encoding (`Basic < Standard < Premium`) to prevent correlation distortion:

* **`db_customer`**: `customerid`, `name`, `country`, `State`, `gender`, `dob`, `interests`, `pincode`
* **`db_subscription`**: `customerid`, `subscription_start_date`, `subscription_type`, `renewal_date`, `plan_type`, `contract_type`, `cancellation_date`, `cancellation_reason`, `monthly_charges`, `cltv`, `churn_score`
* **`db_support`**: `customerid`, `complaint_date`, `Escalations`, `csat_score`, `comment`

---

## Methodology & Workflow
1. **Relational Data Extraction:** Queried and joined 3 normalized SQLite tables into Pandas DataFrames via `sqlite3`.
2. **Data Cleaning & Quality Checks:** Standardized data types, handled missing values, removed unused columns (`col_1`), and deduplicated multi-ticket customer joins.
3. **Feature Engineering:** Calculated customer tenure, churn flags, risk tiers (`High` / `Medium` / `Low` via `churn_score`), and ordinal plan encodings.
4. **Exploratory Data Analysis (EDA):** Computed 20+ retention, revenue, and support KPIs using Pandas aggregations, `groupby`, and pivot tables.
5. **Statistical Visualization:** Built correlation heatmaps and cohort breakdown charts using Matplotlib and Seaborn.

---

## Key Metrics & Findings

| Metric | Result | Business Context |
| :--- | :--- | :--- |
| **Overall Churn Rate** | **28.6%** | 71.4% overall subscriber retention rate |
| **Monthly vs. Annual Churn** | **55.6% vs. 8.3%** | Monthly subscribers churned at **6.7x** the rate of annual subscribers |
| **Revenue & CLTV Erosion** | **$73.94/mo (18% loss)** | **$2,047** in total CLTV lost across churned accounts (Total Revenue: $395) |
| **Average Tenure & ARPU** | **1,451 Days / ₹18.8** | Strong long-term retention among non-monthly cohorts |
| **Support Escalation Signal** | **$r = 0.77$** | Strong positive correlation between support escalations and cancellations |
| **Geographic & Temporal Spike** | **Karnataka (Sep 2024)** | Highest concentration of churn occurred in Karnataka during September 2024 |

### Core Analytical Takeaways
* **Contract Structure Drives Retention:** Most churn volume came from Basic monthly subscribers; migrating monthly users to annual plans represents the single largest retention lever.
* **Support Friction Accelerates Cancellations:** Ticket logs showed that escalations frequently originated from basic billing and renewal requests, directly correlating ($r = 0.77$) with subscriber churn.

---

## Actionable Recommendations
1. **Contract Migration Incentives:** Target high-tenure Basic and Standard monthly subscribers with discounted annual upgrade offers to reduce the 55.6% monthly churn rate.
2. **Self-Serve Plan & Billing Flows:** Introduce self-serve plan downgrade, pause, and renewal options in user account settings to prevent routine billing questions from turning into support escalations.
3. **Proactive High-Risk Outreach:** Prioritize retention outreach (email/SMS/calls) for accounts flagged with `High` and `Medium` churn risk scores (`churn_score > 70`) weighted by CLTV.
4. **Regional Root-Cause Audit:** Investigate September 2024 service logs, pricing changes, and competitor activity in Karnataka to address the localized churn spike.

---
## Key Visualizations

### Support Escalations vs. Churn Correlation ($r = 0.77$)
![Correlation Heatmap](visuals/correlation_heatmap.png)

### Monthly vs. Annual Contract Churn ($55.6\%$ vs. $8.3\%$)
![Monthly vs Annual Churn](visuals/monthly_vs_annual_churn.png)

### Churn Rate by Subscription Plan Tier
![Churn by Plan Tier](visuals/churn_by_plan_tier.png)

### Churn Rate by State & Monthly Trend
![Churn by State](visuals/churn_by_state.png)
![Monthly Churn Trend](visuals/monthly_churn_trend.png)
---
## Repository Structure
```text
ott-subscriber-churn-analysis/
├── README.md
├── data/
│   ├── customer_churn.db
│   └── cleaned_churn_data.csv
├── notebooks/
│   └── ott_churn_analysis.ipynb
└── visuals/
    ├── correlation_heatmap.png
    ├── monthly_vs_annual_churn.png
    ├── churn_by_plan_tier.png
    ├── churn_by_state.png
    └── monthly_churn_trend.png
