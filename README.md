# SaaS Revenue Intelligence & Churn Analysis

An end-to-end SaaS analytics project focused on revenue intelligence, customer churn analysis, retention strategy, and customer health monitoring using **SQL** and **Power BI**.

This project analyzes SaaS customer behavior to uncover the key drivers behind churn, evaluate revenue growth trends, identify high-risk customer segments, and provide strategic recommendations to improve long-term retention and MRR growth.

---

# Project Overview

The objective of this project was to simulate a real-world SaaS business intelligence workflow by combining:

- SQL-based data cleaning and analysis
- SaaS KPI tracking
- Churn diagnostics
- Customer segmentation
- Revenue intelligence
- Retention strategy analytics
- Executive-level Power BI dashboarding

The project was designed to replicate how a modern SaaS company would monitor:
- Monthly Recurring Revenue (MRR)
- Customer churn
- Product adoption
- Acquisition channel quality
- Customer health
- Retention performance

---

# Business Problem

SaaS businesses rely heavily on:
- recurring revenue
- customer retention
- long-term customer lifetime value

However, increasing churn, low customer engagement, and inefficient acquisition strategies can significantly impact growth and profitability.

This project aims to answer critical business questions such as:

- Which customer segments generate the highest revenue?
- What factors contribute most to churn?
- How does feature adoption impact retention?
- Which acquisition channels bring the healthiest customers?
- How can customer retention be improved strategically?

---

# Key Business Questions

## Revenue Intelligence
- How is Monthly Recurring Revenue (MRR) trending over time?
- Which subscription plans contribute the highest revenue?
- Which regions drive the largest share of revenue?

## Churn Analysis
- What are the top reasons customers churn?
- Which industries experience the highest churn rates?
- How does customer sentiment affect churn?

## Customer Health
- Do low product adoption customers churn more frequently?
- How does support dependency correlate with churn?
- Which customer groups are considered high-risk?

## Retention Strategy
- Which acquisition channels drive healthier customers?
- How does customer engagement impact revenue?
- What strategic initiatives could improve long-term retention?

---

# Tools & Technologies

| Tool | Purpose |
|---|---|
| MySQL | Data cleaning and analysis |
| SQL | Business analysis queries |
| Power BI | Dashboard development |
| GitHub | Project version control |
| CSV Files | Source datasets |

---

# Datasets

## 1. subscriptions.csv

Customer-level SaaS subscription dataset containing:
- customer information
- plan details
- churn indicators
- acquisition channels
- customer health metrics
- support ticket data
- NPS scores
- feature adoption metrics

---

## 2. monthly_revenue.csv

Monthly SaaS KPI dataset containing:
- total MRR
- active customers
- churned customers
- acquisition metrics
- revenue trends
- customer acquisition cost

---

# SQL Analysis Workflow

The project includes multiple SQL scripts covering:

## tables_setup.sql
- database creation
- table schema setup
- raw data structure initialization

## data_cleaning.sql
- null handling
- date conversion
- churn flag cleanup
- SaaS metric preparation

## exploratory_analysis.sql
- customer distribution analysis
- revenue exploration
- churn exploration

## revenue_analysis.sql
- MRR analysis
- ARPC analysis
- revenue contribution by segment
- regional revenue performance

## churn_analysis.sql
- churn rate analysis
- churn reason diagnostics
- churn segmentation

## behavior_analysis.sql
- feature usage analysis
- support dependency analysis
- engagement trends

## customer_health.sql
- customer health scoring
- churn-risk categorization
- customer segmentation logic

## monthly_kpi_analysis.sql
- monthly SaaS KPI trends
- customer growth analysis
- churn trend analysis

---

# Dashboard Pages

## 1. Executive Overview

Executive-level SaaS KPI monitoring dashboard covering:
- Total MRR
- Total Customers
- Churn Rate
- ARPC
- Avg NPS
- MRR Growth Trend
- Customer Acquisition vs Churn
- Active Customer Growth

### Key Insight
MRR growth accelerated steadily through 2024 as customer acquisition consistently outpaced churn, though elevated churn volatility in later periods suggests increasing retention pressure.

---

## 2. Customer Segmentation Analysis

Customer segmentation and revenue intelligence dashboard covering:
- Revenue contribution by plan
- Revenue distribution by region
- Churn rate by industry
- Billing cycle distribution
- Acquisition channel mix

### Key Insight
Enterprise and annual-plan customers contribute disproportionately higher revenue while demonstrating healthier retention characteristics.

---

## 3. Customer Churn Risk Analysis

Behavioral churn diagnostics dashboard covering:
- Top churn reasons
- Customer health segmentation
- Feature adoption vs churn
- Customer sentiment vs churn
- Support burden vs churn

### Key Insight
Low product adoption, weak customer sentiment, and elevated support dependency emerged as the strongest behavioral indicators of churn risk.

---

## 4. Retention & Growth Strategy

Strategic SaaS retention dashboard covering:
- Customer retention trend
- Acquisition channel quality
- Product usage vs revenue
- Strategic retention recommendations

### Key Insight
Retention performance remained relatively stable over time, though acquisition quality and engagement levels significantly influenced long-term customer health outcomes.

---

# Dashboard Preview

## Executive Overview
![Executive Overview](images/executive_overview.png)

---

## Customer Segmentation Analysis
![Customer Segmentation](images/customer_segmentation.png)

---

## Customer Churn Risk Analysis
![Churn Deep Dive](images/churn_deep_dive.png)

---

## Retention & Growth Strategy
![Retention Strategy](images/retention_strategy.png)

---

# Key Insights

- Low feature adoption strongly correlated with elevated customer churn.
- Customers with high support-ticket volume demonstrated significantly higher churn exposure.
- Annual-plan customers exhibited healthier long-term retention behavior.
- Enterprise customers contributed the highest revenue concentration.
- Certain acquisition channels generated high customer volume but lower retention quality.
- Customer health scoring effectively identified high-risk customer groups.

---

# Strategic Recommendations

## Improve Customer Onboarding
Target low-usage customers with onboarding and activation campaigns to improve product adoption.

## Promote Annual Subscription Plans
Encourage migration toward annual billing cycles to improve retention stability and revenue predictability.

## Implement Proactive Churn Monitoring
Monitor low-NPS and high-support customers proactively before churn occurs.

## Optimize Acquisition Investment
Shift marketing investment toward high-retention acquisition channels with healthier customer profiles.

---

# Repository Structure

```bash
saas-revenue-intelligence-analysis/
│
├── data/
│   ├── subscriptions.csv
│   ├── monthly_revenue.csv
│
├── sql/
│   ├── tables_setup.sql
│   ├── data_cleaning.sql
│   ├── exploratory_analysis.sql
│   ├── revenue_analysis.sql
│   ├── churn_analysis.sql
│   ├── behavior_analysis.sql
│   ├── customer_health.sql
│   ├── monthly_kpi_analysis.sql
│
├── dashboard/
│   ├── Saas executive dashboard.pbix
│
├── images/
│   ├── executive_overview.png
│   ├── customer_segmentation.png
│   ├── churn_deep_dive.png
│   ├── retention_strategy.png
│
├── insights/
│   ├── executive_dashboard.pdf
│
└── README.md
```

# Future Improvements

- Build churn prediction machine learning models
- Add customer lifetime value forecasting
- Create automated retention monitoring pipelines
- Integrate real-time SaaS KPI refresh workflows
- Develop predictive customer health scoring

---

# Project Outcome

This project demonstrates:
- end-to-end analytics workflow execution
- business-focused SQL analysis
- SaaS KPI intelligence
- customer churn diagnostics
- executive dashboard design
- strategic business storytelling

The project simulates how modern SaaS organizations leverage analytics to improve:
- customer retention
- revenue growth
- acquisition efficiency
- customer health monitoring

---

End-to-end analysis of customer retention, revenue performance, churn behavior, and growth efficiency for a B2B SaaS business using SQL and Power BI.
