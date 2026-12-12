# Week 3 — Business Data Analysis Using SQL

Beginner-friendly project using MySQL 8+ (also adaptable to SQL Server).

## Project goal
Analyze sample retail sales to understand revenue, product performance, customer value, and monthly trends.

## Files
- `01_schema_and_sample_data.sql` — creates database tables and inserts sample records.
- `02_analysis_queries.sql` — SELECT, WHERE, ORDER BY, GROUP BY, aggregate functions, and JOIN analysis.
- `data/` — sample CSVs for customers, products, orders, and order items.
- `linkedin_post.md` — a ready-to-edit LinkedIn project post.

## Step-by-step (MySQL + VS Code)
1. Install MySQL Server and MySQL Workbench (or use an existing MySQL 8+ instance).
2. Install VS Code and the SQL extension of your choice. Connect it to your MySQL server.
3. Create a GitHub repository named `business-data-analysis-sql`.
4. Open `01_schema_and_sample_data.sql` in your SQL editor and execute it. It creates the database `business_analysis` and inserts demo data.
5. Select the `business_analysis` database, then run `02_analysis_queries.sql` section by section.
6. Review the result grids. Record at least 3 findings (for example: top revenue product, best month, highest-value customer).
7. Add your own questions and queries. Do not claim insights that your query output does not support.
8. Put the SQL files, README, and optionally screenshots of query results in your GitHub repository.
9. Edit `linkedin_post.md` to reflect what you actually completed, then publish it on LinkedIn.
10. Submit both your GitHub repository URL and LinkedIn post URL on the training dashboard.

## Database relationships
- `customers` 1 → many `orders`
- `orders` 1 → many `order_items`
- `products` 1 → many `order_items`

## Important
The data is synthetic and only for learning. Revenue is calculated as `quantity * unit_price` from order items. The dataset has no returns, discounts, taxes, or shipping fees.

## SQL Server note
The supplied SQL is written for MySQL 8+. For SQL Server, remove `CREATE DATABASE`/`USE` if your environment already has a database, replace `AUTO_INCREMENT` with `IDENTITY(1,1)`, and adapt date formatting if needed.
