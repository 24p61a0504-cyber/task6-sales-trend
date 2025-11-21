# Task 6: Sales Trend Analysis Using Aggregations

## Files in This Project

### 📁 sql/01_create_orders.sql
- Contains table creation script.
- Inserts sample data into `orders` table.

### 📁 sql/02_monthly_aggregation.sql
- Calculates:
  - Monthly revenue
  - Monthly distinct order count
  - Top 3 months by sales

### 📁 results/monthly_report_sample.csv
- Contains exported monthly aggregation results.

---

## How to Run the Project

1. Create a database in PostgreSQL/MySQL.
2. Run `01_create_orders.sql` to create table + insert sample data.
3. Run `02_monthly_aggregation.sql` to generate monthly sales results.
4. Export the output as CSV and save it in `results/`.

---

## Concepts Covered
- GROUP BY year/month
- Monthly revenue using SUM()
- Order volume using COUNT(DISTINCT)
- Handling NULL values using COALESCE()
- Sorting results using ORDER BY
- Limiting results using LIMIT

---

## Interview Questions Asked in This Task
(You can add answers here if needed.)
