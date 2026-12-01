# 🛒 E-Commerce Customer Churn Analysis

End-to-end data analytics project using Python (Google Colab) and Power BI to understand customer behaviour, identify churn patterns and recommend retention strategies.

## 📑 Table of Contents
- [Project Overview](#-project-overview)
- [Objectives](#-objectives)
- [Dataset Information](#-dataset--information)
- [Tools & Technologies](#-tools--technologies)
- [Data Cleaning & Pre-Processing](#-data-cleaning--pre-processing)
- [Python EDA (Google Colab)](#-python-eda-google-colab)
- [Data Modelling & DAX (Power BI)](#-data-modelling--dax-power-bi)
- [Power BI Dashboard Overview](#-power-bi-dashboard-overview)
- [Key Insights](#-key-insights)
- [Business Recommendations](#-business-recommendations)
- [Limitations](#-limitations)
- [Conclusion](#-conclusion)
- [Author](#-author)
  
 ## 📊 Project Overview

This project cleans, transforms, analyses and visualises an e-commerce dataset made up of four related tables: Customers, Transactions, Products and Interactions.

Python (Pandas, NumPy, Matplotlib, Seaborn) is used for data preprocessing, feature engineering and exploratory data analysis (EDA).
Power BI is used for data modelling, DAX measures and an interactive two-page dashboard covering customer behaviour and churn.

Business domain: E-commerce – Customer Behaviour and Retention Analytics

## 🎯 Objectives
* Identify customer churn patterns, trends and the key factors influencing retention using EDA.
* Clean, transform and preprocess customer, transaction and product data for accuracy and consistency.
* Analyse purchasing behaviour, transaction frequency, product preferences and engagement patterns.
* Create visualisations that clearly communicate churn trends and business insights.
* Identify churn risks and customer segments that need retention strategies.
* Provide actionable, data-driven recommendations to reduce churn and improve retention.

## 🗂️ Dataset Information
* Domain	E-commerce – Customer Behaviour and Retention
* Format	CSV (Comma-Separated Values)
* Tables	4 (customers, transactions, products, interactions)
* Interactions size	250,000 rows
* Location	/Dataset folder in this repository

## customers.csv

* customer_id	- Unique ID of each customer
* signup_date -	Date the customer registered
* customer_segment -	Customer category by value/behaviour (Low, Medium, High)
* location	- City of the customer
* acquisition_channel -	How the customer was acquired (Ads, Organic, Referral)
* age	- Age of the customer
* gender - 	Gender of the customer
  
## transactions.csv
* transaction_id	- Unique ID of each transaction
* customer_id	- Customer who made the purchase
* product_id	- Product purchased
* transaction_date -	Date of purchase
* quantity	- Units purchased
* price -	Price of the product
* discount	- Discount applied to the transaction
  
## products.csv
* product_id -	Unique ID of each product
* category -	Product category
* price -	Selling price
* cost -	Cost to produce or purchase the product
* launch_date -	Date the product was introduced
  
## interactions.csv

* interaction_id -	Unique ID of each interaction
* customer_id -	Customer who performed the interaction
* interaction_type -	Activity type (browsing, clicking, purchasing)
* product_id -	Product linked to the interaction
* interaction_timestamp - Date and time of the interaction
* channel	- Medium used (website, mobile app, email)

## 🛠️ Tools & Technologies
🐍 Python in Google Colab – Pandas, NumPy (cleaning & transformation); Matplotlib, Seaborn (visualisation) <br>
 📊 Power BI – data modelling, DAX measures, interactive dashboard <br>
🐙 GitHub – storage of raw and cleaned datasets <br>
📁 CSV – data storage format <br>

## 🧹 Data Cleaning & Pre-Processing
| Task |Action taken |
| :--- | :--- |
| Initial checks |	head, tail, shape, info, describe, distinct values, null and duplicate counts on all four tables |
|Missing values|	Only product_id in interactions had gaps (74,945 of 250,000 rows, mostly non-product interactions such as clicks). Filled with "Unknown" instead of dropping|
|Duplicates|	None found in any table|
|Standardisation|	Column names converted to lowercase; text values converted to title case (e.g. medium → Medium)|
|Data types	|signup_date, transaction_date, launch_date, interaction_timestamp converted to datetime|
|Feature engineering|	revenue, recency, churn status, CLV, transaction counts, age groups (18-25, 26-35, 36-45, 46-60, 60+)|
|Outliers	|CLV is right-skewed; high-value customers were reviewed with a boxplot and retained as genuine buyers|
|Output	|Four cleaned CSV files saved for use in Power BI|

## Churn Definition

A customer who has purchased before but has not purchased in the last 90 days (measured from the analysis date) is classified as Churned; otherwise Active. Customers who never purchased are reported separately as No Purchase.

revenue = quantity × price × (1 − discount) <br>
CLV     = sum of revenue per customer <br>
recency = analysis_date − last_purchase_date  (in days) <br>

## 🔍 Python EDA (Google Colab)

The notebook is organised in stages:

- **Stage 1 – Problem definition & dataset selection:** load data, initial EDA
- **Stage 2 – Data cleaning & pre-processing**
- **Stage 3 – EDA & visualisations**

Visualisations created:

| Type | Charts |
|------|--------|
| **Univariate** | Churn countplot, recency histogram, CLV boxplot |
| **Bivariate** | Recency vs CLV scatter plot, churn rate by segment, correlation heatmap |
| **Multivariate** | Pairplot, churn by segment and gender, churn heatmap (segment × acquisition channel), transactions vs CLV scatter |

Analysis types covered: **Descriptive, Diagnostic, Predictive (indicative) and Prescriptive.**

<!-- ![Churn Distribution](Images/churn_countplot.png) -->

---

## 🧩 Data Modelling & DAX (Power BI)

**Data model:** star-schema style – `customers` and `products` act as dimension (lookup) tables; `transactions` and `interactions` act as fact tables, linked through `customer_id` and `product_id`.

<!-- ![Data Model](Images/data_model.png) -->

**DAX measures used**
```DAX
Total Revenue   = SUM(transactions_cleaned[revenue])
Total Orders    = DISTINCTCOUNT(transactions_cleaned[transaction_id])
Total Customers = DISTINCTCOUNT(customers_cleaned[customer_id])
Total CLV       = SUM(Customer_CLV[Customer_Lifetime_Value])
Average CLV     = AVERAGE(Customer_CLV[Customer_Lifetime_Value])
Churn Rate      = DIVIDE([Churned Customers], [Total Customers], 0)
```

---

## 📈 Power BI Dashboard Overview

The report has **two pages**.

###  Page 1 – E-Commerce Customer Behavior
- Year slicer
- KPI cards: **Total Revenue (436.81M)**, **Total Orders (24K)**, **Total Customers (8K)**
- Monthly Revenue Trend (area chart)
- Active vs Churned Customers (pie chart, with a *No Purchase* group)
- Total Customers by Gender (bar chart)
- Customer Distribution by Segment (donut chart)

<!-- ![Page 1](Images/dashboard_page1.png) -->

###  Page 2 – Customer Churn Analysis
- KPI cards: **Average CLV (435.93K)**, **Total Customers (8K)**, **Total CLV (436.81M)**, **Churned Customers (148)**, **Churn Rate (0.02)**
- Category and Location slicers
- Churn Rate by customer_segment (bar chart)
- Customer Value Across Churn Segments (column chart)
- Churn Rate by acquisition_channel (column chart)
- Customer Purchase Recency vs Lifetime Revenue (scatter plot)

<!-- ![Page 2](Images/dashboard_page2.png) -->

---

## 💡 Key Insights

### Overview
- **8,000** customers are registered, but only **1,002 (~12.5%)** have purchased; the other ~7K are *No Purchase*.
- Of the 1,002 buyers: **854 Active (85.23%)** and **148 Churned (14.77%)**. Against all 8,000 customers, the churn rate is **~1.85%** (shown as 0.02 on the dashboard).
- Total revenue is **436.81M** across **24,431 orders** (~17.9K per order). Average CLV is **435.93K** per buying customer.
- Revenue peaks in Q1 (~46M–48M), drops sharply in **April (~22M)**, then recovers to ~42M by December.
- Customer base: Male 3,878 · Female 3,801 · Other 321; segments: Medium 4,053 · Low 2,331 · High 1,616.

### Descriptive
- Recency is right-skewed with a long tail of customers inactive for up to ~800 days.
- CLV is right-skewed: median ~310K, middle 50% between ~125K and ~550K, top spenders up to ~2.8M.
- Transaction count and revenue are very strongly correlated (**0.96**).

### Diagnostic
- **Segment explains churn:** among buyers, churn is **87.84% (Low)**, **2.87% (Medium)** and **0.38% (High)**. 130 of the 148 churned customers are Low segment.
- **Acquisition channel matters little:** within Low segment, churn is 89.29% (Ads), 87.93% (Organic), 85.29% (Referral).
- **Recency separates the groups:** churned customers have low transaction counts and low lifetime revenue; top-value customers are recent buyers.
- Recency correlates at about **−0.37** with transactions and **−0.35** with CLV.
- ⚠️ Segment is defined by value/behaviour, so part of the Low segment's high churn may reflect how the segment is defined.

### Predictive (indicative – no formal model built)
- Low-segment buyers approaching 90 days without a purchase are the most likely to churn next.
- The April dip should be monitored for a repeat; Q1 is likely to be the strongest period again.
- **Next step:** a classification model (logistic regression / random forest) using recency, transaction count, CLV, segment and channel.

---

## 🚀 Business Recommendations

1. **Target the Low segment first** – re-engagement campaigns, personalised offers and win-back discounts for customers nearing 90 days.
2. **Protect High and Medium customers** – loyalty benefits for repeat buyers, who drive most revenue and rarely churn.
3. **Convert the No Purchase group** – welcome offers, first-purchase incentives and follow-up on browsing activity (~87% of registered customers have never bought).
4. **Increase purchase frequency** – bundles, reminders and replenishment offers, since frequency drives CLV.
5. **Investigate the April revenue drop** – review promotions, stock and campaigns for that month.
6. **Don't rely on acquisition channel alone** – focus retention on customer segment and recent activity.

---

## ⚠️ Limitations

- Churn is based on a single 90-day inactivity rule; a different threshold would change results.
- Only 1,002 of 8,000 customers have transactions, so churn statistics describe **buyers only**.
- No predictive model has been trained yet.

---

## 🏁 Conclusion

Python and Power BI worked well together for an end-to-end analysis, from raw CSV files to an interactive dashboard. Churn is concentrated in the **Low customer segment** and is driven by **low purchase frequency and long inactivity**, not by acquisition channel. Focusing retention effort on at-risk Low-segment customers, rewarding repeat buyers and converting the large No Purchase group offers the clearest path to reducing churn and increasing revenue.

---

## 👩‍💻 Author

**Madhu Priya S**
Data Research Specialist | Aspiring Data Analyst


- 🐙 GitHub: [[madhupriyasmp-del](https://github.com/madhupriyasmp-del)](https://github.com/madhupriyasmp-del/E-commerce-Customer-Churn-Analysis)
