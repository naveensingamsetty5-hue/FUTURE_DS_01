# Future Interns – Data Science & Analytics Task 2
## Customer Retention & Churn Analysis

**Tools:** Power BI, Python, Pandas, NumPy  
**Dataset:** Simulated Customer Subscription Dataset  
**Observation Date:** 30 June 2026

## 📌 Project Overview

Customer retention is one of the most important factors for subscription-based businesses. This project analyzes customer subscription data to understand churn patterns, customer behavior, retention trends, and possible reasons why customers leave a service.

The main objective is to identify high-churn customer segments and provide actionable recommendations to improve customer retention.

**Note:** This project uses simulated data created for educational and portfolio purposes. It does not represent actual company or customer records.

## 🎯 Project Objectives

- Calculate overall customer churn and retention rates.
- Identify customer segments with higher churn.
- Analyze churn based on subscription plans and contract types.
- Understand customer lifetime and tenure patterns.
- Analyze customer satisfaction and churn reasons.
- Perform customer cohort retention analysis.
- Develop business recommendations to reduce churn.

## 🛠️ Tools & Technologies

- **Power BI:** Interactive dashboard and data visualization.
- **Python:** Data generation and analysis.
- **Pandas:** Data cleaning and manipulation.
- **NumPy:** Numerical operations.
- **CSV:** Dataset storage and data import.
- **DAX:** Power BI measures and KPI calculations.

## 📂 Dataset Description

The project contains two datasets:

### 1. Customer Subscription Data
Contains 3,000 customer records with the following fields:

- Customer ID
- Signup Date
- Customer Status
- Churn Date
- Plan Type
- Contract Type
- Region
- Payment Method
- Auto Pay
- Monthly Charges
- Total Charges
- Tenure
- Usage Hours
- Monthly Logins
- Support Tickets
- Satisfaction Score
- Churn Reason

### 2. Customer Monthly Activity

Contains monthly customer activity information, including:

- Customer ID
- Activity Month
- Active Status
- Monthly Usage Hours
- Monthly Logins

This dataset supports customer cohort and retention analysis.

## 📊 Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Customers | 3,000 |
| Active Customers | 2,498 |
| Churned Customers | 502 |
| Churn Rate | 16.7% |
| Retention Rate | 83.3% |
| Average Observed Tenure | 14.6 Months |
| Average Satisfaction Score | 7.02 / 10 |
| Active Monthly Recurring Revenue | ₹2,058,576.49 |

## 🔍 Key Insights

1. The overall customer churn rate is approximately **16.7%**.
2. Approximately **83.3% of customers remain active**.
3. Monthly contract customers have the highest churn rate at approximately **20.0%**.
4. Basic plan customers show a churn rate of approximately **17.9%**.
5. Customers without auto-pay have higher churn (19.5%) than customers using auto-pay (14.5%).
6. Poor support experience is the most frequently recorded churn reason.

These findings are based on the simulated dataset. They indicate patterns for investigation, not proven causes of churn.

## 📈 Power BI Dashboard

The dashboard is organized into three report pages:

### Page 1 – Executive Overview
- Total Customers
- Active Customers
- Churned Customers
- Churn Rate
- Retention Rate
- Average Customer Tenure
- Active vs. Churned Customer Distribution

### Page 2 – Churn Drivers
- Churn by Contract Type
- Churn by Plan Type
- Churn by Region
- Churn by Payment Method
- Churn by Auto-Pay Status
- Customer Churn Reasons

### Page 3 – Cohort Retention
- Customer Signup Cohorts
- Monthly Retention Trends
- Cohort Retention Matrix
- Customer Activity Analysis

**Power BI Dashboard Link:** Add your published Power BI report URL here after publishing.

## 💡 Business Recommendations

1. Improve the onboarding experience for newly registered customers.
2. Review monthly subscription pricing and plan benefits.
3. Improve customer support and issue resolution.
4. Encourage convenient and reliable payment options.
5. Monitor customers with low usage and satisfaction scores.
6. Conduct customer feedback surveys to understand churn reasons.
7. Test retention campaigns and measure their impact.

## 📁 Project Structure

```text
Future-Interns-Task-2-Customer-Retention-Churn/
│
├── data/
│   ├── customer_subscription_data.csv
│   └── customer_monthly_activity.csv
│
├── analysis/
│   ├── run_analysis.py
│   ├── build_cohort_analysis.py
│   ├── overall_kpis.csv
│   ├── kpi_summary.json
│   ├── churn_by_plan.csv
│   ├── churn_by_contract.csv
│   ├── churn_by_region.csv
│   ├── churn_by_payment_method.csv
│   ├── churn_by_autopay.csv
│   ├── churn_by_reason.csv
│   ├── signup_monthly_summary.csv
│   ├── cohort_retained_customers.csv
│   ├── cohort_retention_rates.csv
│   └── key_insights.txt
│
├── powerbi/
│   └── POWER_BI_DASHBOARD_GUIDE.md
│
├── images/
│   └── powerbi_dashboard_layout_preview.png
│
├── requirements.txt
└── README.md
```

## ▶️ How to Run the Python Analysis

**Step 1:** Install Python.

**Step 2:** Install the required libraries.

```bash
pip install -r requirements.txt
```

**Step 3:** Run the analysis script.

```bash
python analysis/run_analysis.py
```

**Step 4:** Generate cohort analysis outputs.

```bash
python analysis/build_cohort_analysis.py
```

## ⚠️ Project Limitations

- The dataset is simulated and not based on real business records.
- Churn reasons are generated for demonstration.
- Customer behavior patterns do not prove causal relationships.
- Recent customer cohorts have fewer months of observation.
- Average tenure represents observed tenure, not a predicted customer lifetime.

## 🏁 Conclusion

This project demonstrates how customer subscription data can be used to understand churn, identify customer segments at risk, analyze retention patterns, and develop business-focused recommendations.

Using Power BI, Python, and data analytics techniques, the project transforms customer data into meaningful insights that can support better customer retention strategies.

## 👨‍💻 Author

**Naveen Singamsetty**  
Data Science & Analytics Intern  
Future Interns – 2026

---

**#FutureInterns #DataAnalytics #PowerBI #CustomerChurn #CustomerRetention #Python #DataScience #DataVisualization #BusinessIntelligence**# 📊 Marketing Funnel & Conversion Performance Analysis

### Future Interns – Data Science & Analytics Internship | Task 3 (2026)

## 📌 Project Overview

This project focuses on analyzing marketing funnel performance to understand how visitors move through different stages of the customer journey:

**Visitors → Leads → Customers**

The main objective is to identify conversion rates, analyze customer drop-off points, compare marketing channel performance, and provide actionable recommendations to improve business conversions.

This project uses a realistic simulated marketing dataset and Tableau for data visualization and business intelligence.

> **Note:** The dataset is synthetically generated for educational and portfolio purposes. It does not represent actual business or customer data.

## 🎯 Project Objectives

- Analyze website traffic and lead generation.
- Calculate traffic-to-lead conversion rates.
- Calculate lead-to-customer conversion rates.
- Identify funnel drop-off points.
- Compare marketing channel performance.
- Analyze campaign performance.
- Track important business KPIs.
- Provide data-driven recommendations to improve conversions.

## 🛠️ Tools & Technologies

- **Tableau:** Interactive dashboard and data visualization.
- **Python:** Data analysis and preprocessing.
- **Pandas:** Data cleaning and manipulation.
- **NumPy:** Numerical operations and simulated data generation.
- **CSV:** Dataset storage.
- **GitHub:** Project documentation and version control.

## 📂 Dataset Description

The project uses a simulated marketing funnel dataset containing **3,000 visitor records** covering January to June 2026.

### Dataset Columns

| Column | Description |
|---|---|
| visitor_id | Unique visitor identification |
| visit_date | Date of website visit |
| channel | Marketing acquisition channel |
| campaign | Marketing campaign name |
| visitors | Number of visitors |
| leads | Number of generated leads |
| customers | Number of converted customers |
| marketing_cost_usd | Marketing expenditure |
| revenue_usd | Revenue generated |
| pages_viewed | Number of pages viewed |
| session_duration_seconds | Website session duration |

## 📊 Key Performance Indicators (KPIs)

The following KPIs were calculated:

1. Total Visitors
2. Total Leads
3. Total Customers
4. Traffic-to-Lead Conversion Rate
5. Lead-to-Customer Conversion Rate
6. Visitor-to-Customer Conversion Rate
7. Lead Drop-off Rate
8. Cost per Lead
9. Return on Marketing Spend (ROAS)

### Conversion Formulas

**Traffic-to-Lead Rate**

Leads / Visitors × 100

**Lead-to-Customer Rate**

Customers / Leads × 100

**Visitor-to-Customer Rate**

Customers / Visitors × 100

**Lead Drop-off Rate**

(Leads − Customers) / Leads × 100

**Cost per Lead**

Total Marketing Cost / Total Leads

**ROAS**

Total Revenue / Total Marketing Cost

## 📈 Overall Analysis Results

| KPI | Result |
|---|---:|
| Total Visitors | 3,000 |
| Total Leads | 287 |
| Total Customers | 71 |
| Traffic-to-Lead Rate | 9.6% |
| Lead-to-Customer Rate | 24.7% |
| Visitor-to-Customer Rate | 2.4% |
