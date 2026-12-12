# Customer Shopping Behavior Analysis

An end-to-end retail data analytics project transforming **3,900 customer shopping transactions** into actionable revenue, segmentation, discount, and shipping insights using **Python (pandas)**, **PostgreSQL (SQL)**, and **Power BI**.

**Dashboard / Project Link:** [customer-analysis-ruddy.vercel.app](https://customer-analysis-ruddy.vercel.app)

---

## Workflow Overview

```text
customer_shopping_behavior.csv (3,900 rows, 18 columns)
   │
   ▼
customer_analysis.ipynb  ── Data cleaning, imputation, age/frequency feature engineering
   │                        (loads cleaned `customer` table into PostgreSQL via SQLAlchemy)
   ▼
Customer_behaviour_analysis.sql  ── 10 analytical SQL queries (revenue, segments, rankings)
   │
   ▼
Customer_analysis_dashboard.pbix ── Interactive Power BI executive dashboard
```

---

## Repository Contents

| File | Description |
| --- | --- |
| [`customer_shopping_behavior.csv`](customer_shopping_behavior.csv) | Raw retail dataset with 3,900 customer records across 18 attributes (`Customer ID`, `Age`, `Gender`, `Item Purchased`, `Category`, `Purchase Amount (USD)`, `Location`, `Size`, `Color`, `Season`, `Review Rating`, `Subscription Status`, `Shipping Type`, `Discount Applied`, `Promo Code Used`, `Previous Purchases`, `Payment Method`, `Frequency of Purchases`). |
| [`customer_analysis.ipynb`](customer_analysis.ipynb) | Python notebook performing missing-value handling, schema standardization, feature engineering, redundancy checks, and PostgreSQL ingestion. |
| [`Customer_behaviour_analysis.sql`](Customer_behaviour_analysis.sql) | 10 PostgreSQL business queries covering demographics, discounting, product ratings, shipping tiers, subscriptions, and customer loyalty segments. |
| [`Customer_analysis_dashboard.pbix`](Customer_analysis_dashboard.pbix) | Power BI workbook visualizing KPIs and customer purchasing trends. |

---

## Key Processing & SQL Analysis

### 1. Data Cleaning & Feature Engineering (`customer_analysis.ipynb`)
- Imputes missing `Review Rating` values using the median rating within each product `Category`.
- Normalizes column names to snake_case and renames `purchase_amount_(usd)` to `purchase_amount`.
- Segments customers into four quartile `age_group` bands (`Young Adult`, `Adult`, `Middle-aged`, `Senior`) with `pd.qcut`.
- Maps categorical `frequency_of_purchases` labels (`Weekly`, `Fortnightly`, `Bi-Weekly`, `Monthly`, `Quarterly`, `Every 3 Months`, `Annually`) to numeric `purchase_frequency_days`.
- Verifies that `discount_applied` and `promo_code_used` are identical across all rows and drops the redundant `promo_code_used` column before writing the `customer` table to PostgreSQL.

### 2. Business Questions Answered (`Customer_behaviour_analysis.sql`)
1. Total revenue comparison by **gender**
2. High-value **discount users** spending at or above the overall average purchase amount
3. **Top 5 products** by average review rating
4. Average purchase amount comparison between **Standard** and **Express** shipping
5. **Subscriber vs. non-subscriber** customer count, average spend, and total revenue
6. **Top 5 products** with the highest discount-application rate
7. **Customer segmentation** (`New`: 1 prior purchase, `Returning`: 2–10, `Loyal`: >10)
8. **Top 3 most purchased products** within each category (`ROW_NUMBER()` window function)
9. Subscription propensity among **repeat buyers** (`previous_purchases > 5`)
10. Total revenue contribution by **age group**

---

## Running Locally

### 1. Clone the Repository

```bash
git clone https://github.com/tejasnaikj/Customer_analysis.git
cd Customer_analysis
```

### 2. Run Data Preparation & Load into PostgreSQL

Ensure Python 3, `pandas`, `sqlalchemy`, and `psycopg2` are installed, create a PostgreSQL database named `customer_behaviour`, update the database credentials in `customer_analysis.ipynb`, and run all cells in Jupyter Notebook / JupyterLab.

### 3. Execute SQL Queries & Open Dashboard

- Run queries from [`Customer_behaviour_analysis.sql`](Customer_behaviour_analysis.sql) in **pgAdmin** or `psql` against the `customer_behaviour` database.
- Open [`Customer_analysis_dashboard.pbix`](Customer_analysis_dashboard.pbix) in **Power BI Desktop** to explore and refresh the interactive visuals.
