# Retail Sales Analytics Dashboard

[![Retail Sales Dashboard](Dashboard.png)](https://public.tableau.com/views/RetailSalesAnalytics_17965035291970/Dashboard1)

> **Interactive Dashboard:** [Click here to explore the live dashboard on Tableau Public](https://public.tableau.com/views/RetailSalesAnalytics_17965035291970/Dashboard1)

## Business Problem
Retail managers operating across multiple locations often struggle to track real-time profit margins, identify underperforming product categories, and spot seasonal demand shifts when transaction data is fragmented.

This end-to-end pipeline simulates a multi-store retail operation to centralize raw sales records into a relational database and surface actionable KPIs for inventory and pricing decisions.

## Key Business Insights and Recommendations
* **Category Profitability:** Beverages, Dairy, and Groceries generate **44%** of total net profit (**$1.8M**), representing nearly half of all earnings. *Recommendation: Prioritize shelf space and negotiate supplier volume discounts for top-performing SKUs within these categories.*
* **Product Concentration:** The Top 10 best-selling products account for **5%** of total revenue (**$8.4M**). *Recommendation: Implement automated reorder alerts for these core items to prevent stockouts.*
* **Store & Seasonal Performance:** Monthly revenue peaks in **January** (**+26%** vs. monthly average), while performance across the 3 stores remains within a **1%** variance, indicating consistent regional execution.

## Architecture & Tech Stack
* **Python (`seed_data.py`):** Generated realistic, relational synthetic datasets across 6 normalized tables (`stores`, `categories`, `suppliers`, `products`, `sales`, `sales_detail`).
* **MySQL (`Retail_Database_script.sql`):** Designed the relational schema with primary/foreign key constraints and built pre-aggregated SQL views to optimize BI query performance.
* **Tableau (`Dashboard.twbx`):** Built an executive dashboard tracking Total Revenue, Net Profit, Profit Margin, monthly trends, and category breakdowns.

## How to Run Locally
1. **Database Setup:** Execute `Retail_Database_script.sql` in MySQL Workbench to build the 6-table schema and analytical views.
2. **Data Seeding:** Run `python seed_data.py` to populate the database with transactional records.
3. **BI Exploration:** Open `Dashboard.twbx` in Tableau Desktop or explore the [live web version on Tableau Public](https://public.tableau.com/views/RetailSalesAnalytics_17965035291970/Dashboard1).

---
**Author:** Esau Cabrejos | Data Analyst
