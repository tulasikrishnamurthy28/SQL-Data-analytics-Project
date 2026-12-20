# SQL Data Analytics Project (EDA & Business Reporting)

A comprehensive end-to-end SQL data analytics project built on **Microsoft SQL Server (T-SQL)**, querying a Star Schema data warehouse (`gold` layer) to uncover business insights across sales, customer behavior, and product performance.

> **Note:** This project builds on top of the Gold layer created in my [SQL Data Warehouse Project](https://github.com/tulasikrishnamurthy28/SQL-Data-warehouse-Project).

---

## Project Overview

This repository is divided into two progressive analytical phases:
1. **Part 1: Exploratory Data Analysis (EDA)** — Profiling database metadata, dimensions, date boundaries, core KPIs, and entity rankings to understand data structure and baseline performance.
2. **Part 2: Advanced Data Analytics & Reporting** — Performing time-series trend analysis, cumulative growth tracking, year-over-year (YoY) benchmarking, customer/product segmentation, and building reusable SQL reporting views.

---

## Tech Stack & SQL Techniques

* **Database Engine:** Microsoft SQL Server (SSMS)
* **Language:** T-SQL
* **Core Techniques:**
  * **Exploratory Analysis:** `INFORMATION_SCHEMA` metadata querying, `DISTINCT`, `DATEDIFF`, multi-level `GROUP BY`, `HAVING`, and `TOP N` / `RANK()` filtering.
  * **Advanced Analytics:** Window Functions (`SUM() OVER`, `AVG() OVER`, `LAG()`), Common Table Expressions (CTEs), `CASE WHEN` conditional segmentation, and dynamic percentage-of-total calculations.
  * **Reporting:** Production-ready analytical `CREATE VIEW` objects (`gold.report_customers` and `gold.report_products`).

---

## Repository Structure

### Part 1: Exploratory Data Analysis (EDA)

| Script | Focus Area | Key Questions Answered |
| :--- | :--- | :--- |
| `01_database_exploration.sql` | Schema & Metadata | What tables and columns exist in the database? |
| `02_dimensions_exploration.sql` | Dimension Profiling | What countries, product categories, and subcategories exist? |
| `03_date_range_exploration.sql` | Time Boundaries | What is the full sales timeline and customer age range? |
| `04_measures_exploration.sql` | Core KPIs | What are total sales, total items sold, average price, total orders, and active customers? |
| `05_magnitude_analysis.sql` | Volume & Distribution | How do revenue and customer counts break down by country, gender, and category? |
| `06_ranking_analysis.sql` | Top & Bottom Performers | Which products and customers generate the highest and lowest revenue? |

### Part 2: Advanced Data Analytics & Reporting

| Script | Focus Area | Key Questions Answered |
| :--- | :--- | :--- |
| `07_change_over_time_analysis.sql` | Trend & Seasonality | How do sales, customer acquisition, and order volumes fluctuate by year and month? |
| `08_cumulative_analysis.sql` | Running Totals | What is the cumulative revenue growth and moving average price over time? |
| `09_performance_analysis.sql` | Benchmarking (YoY) | How does each product's yearly performance compare to its historical average and prior year? |
| `10_part_to_whole_analysis.sql` | Contribution Share | Which product categories contribute the largest percentage of overall company revenue? |
| `11_data_segmentation.sql` | Customer & Product Tiers | How do customers segment into VIP, Regular, and New tiers, and how are products distributed across cost brackets? |
| `12_report_customers.sql` | Customer Reporting View | Consolidates customer demographics, recency, lifespan, AOV, and monthly spend into `gold.report_customers`. |
| `13_report_products.sql` | Product Reporting View | Consolidates product performance tiers, lifespan, average order revenue, and monthly revenue into `gold.report_products`. |

---

## Key Business Insights

* **Category Concentration:** Bikes generate the overwhelming majority of total revenue compared to Accessories and Clothing, highlighting heavy revenue dependency on a single core category.
* **Customer Retention & Value:** Segmenting customers by lifespan (`>= 12 months`) and spend (`> $5,000`) isolates high-value **VIP** buyers from **Regular** and **New** cohorts for targeted retention campaigns.
* **Product Lifecycle Tracking:** The `gold.report_products` view categorizes SKUs into *High-Performers*, *Mid-Range*, and *Low-Performers* while tracking recency (`months since last sale`) to flag aging inventory.

---

## How to Run This Project

1. Ensure the Gold layer views (`gold.fact_sales`, `gold.dim_customers`, `gold.dim_products`) are built in your SQL Server instance (via the [SQL Data Warehouse Project](https://github.com/tulasikrishnamurthy28/SQL-Data-warehouse-Project)).
2. Open the scripts in **SQL Server Management Studio (SSMS)** in numerical order (`01` through `13`).
3. Execute `12_report_customers.sql` and `13_report_products.sql` to create the final analytical views, then query them directly using `SELECT * FROM gold.report_customers;` or `SELECT * FROM gold.report_products;`.

---

## Acknowledgments

Project framework and dataset inspired by [Baraa Khatib Salkini (DataWithBaraa)](https://github.com/DataWithBaraa/sql-data-analytics-project). All SQL scripts, queries, and reporting views were written and executed in SQL Server Management Studio as part of my Data Analytics portfolio.
