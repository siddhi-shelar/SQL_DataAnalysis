# SQL_DataAnalysis
SQL Data Analysis Project – E-Commerce Orders
📌 Project Overview

This project demonstrates SQL-based data analysis using an e-commerce dataset. The dataset contains tables such as orders and order_items, with details about customer purchases, coupons, payment methods, order status, and product prices.

The analysis was performed in PostgreSQL (pgAdmin) to explore key business metrics such as Average Order Value (AOV), coupon usage impact, and order trends.

🎯 Objectives

Practice SQL queries on real-world business problems.

Compare order values with and without coupons.

Measure the effect of promotions and discounts on sales.

Understand cancellation/return rates by payment method.

Gain hands-on experience with JOINs, GROUP BY, CASE statements, and aggregate functions.

📊 Key Insights & Learnings

Coupon vs No-Coupon Orders

With Coupon orders generally had higher AOV (Average Order Value) compared to No Coupon orders.

Learned how to use CASE with GROUP BY to categorize data.

Data Cleaning for PostgreSQL

Discovered that ROUND() in PostgreSQL requires numeric type casting (fixed using ::numeric).

Error handling in SQL queries improved problem-solving skills.

Order Status Filtering

Focused only on delivered orders to measure realistic customer spending patterns.

Practical Business Understanding

Coupons drive customer engagement but may reduce profit margins.

SQL can help businesses decide whether promotions are worth running.

🛠️ Tech Stack

Database: PostgreSQL (pgAdmin 4)

Language: SQL

Dataset: E-commerce orders dataset (Orders + Order Items)

📝 Example Query
Coupon vs No-Coupon Orders (Impact on AOV)
SELECT 
    CASE 
        WHEN o.coupon_code IS NOT NULL THEN 'With Coupon'
        ELSE 'No Coupon'
    END AS coupon_usage,
    ROUND(AVG((oi.quantity * oi.unit_price)::numeric), 2) AS avg_order_value
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
WHERE o.status = 'delivered'
GROUP BY coupon_usage;

🚀 How to Run the Project

Install PostgreSQL & pgAdmin.

Import the dataset into pgAdmin.

Run the SQL scripts provided in the /queries folder.

Analyze query results to extract insights.

📌 Next Steps (Future Scope)

Build interactive dashboards (Power BI/Tableau) from query results.

Automate reporting using Python + SQLAlchemy.

Expand dataset to include customer demographics for deeper insights.

🏆 What I Gained from This Project

Stronger SQL query writing skills (JOINs, CASE, aggregate functions).

Experience fixing real SQL errors in PostgreSQL.

Practical knowledge of how business KPIs like AOV, coupon effectiveness, and cancellation rates are measured.

Confidence in applying SQL for data analyst roles and interview case studies.
