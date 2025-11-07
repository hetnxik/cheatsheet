# SQL Cheat Sheet

## Basic SELECT Queries

```sql
-- Select all columns
SELECT * FROM customers;

-- Select specific columns
SELECT first_name, last_name, email FROM customers;

-- Select with alias
SELECT first_name AS name, email AS contact FROM customers;

-- Select distinct values
SELECT DISTINCT city FROM customers;

-- Limit results
SELECT * FROM customers LIMIT 10;
```

**Reasoning:** Use `SELECT *` for exploration only. Always specify columns in production for performance. Use `DISTINCT` to find unique values. `LIMIT` prevents overwhelming output.

---

## Filtering with WHERE

```sql
-- Basic comparison
SELECT * FROM products WHERE price > 100;

-- Multiple conditions (AND)
SELECT * FROM orders 
WHERE status = 'shipped' AND total > 500;

-- Multiple conditions (OR)
SELECT * FROM customers 
WHERE city = 'NYC' OR city = 'LA';

-- IN operator
SELECT * FROM products 
WHERE category IN ('Electronics', 'Books', 'Toys');

-- BETWEEN operator
SELECT * FROM orders 
WHERE order_date BETWEEN '2024-01-01' AND '2024-12-31';

-- LIKE operator (pattern matching)
SELECT * FROM customers 
WHERE email LIKE '%@gmail.com';

-- IS NULL
SELECT * FROM orders WHERE shipped_date IS NULL;
```

**Reasoning:** Use `AND` when all conditions must be true, `OR` when any condition suffices. `IN` is cleaner than multiple `OR` conditions. `LIKE` uses `%` for wildcard (any characters). Always use `IS NULL`, not `= NULL`.

---

## Sorting Results

```sql
-- Sort ascending (default)
SELECT * FROM products ORDER BY price;

-- Sort descending
SELECT * FROM products ORDER BY price DESC;

-- Multiple columns
SELECT * FROM customers 
ORDER BY city ASC, last_name ASC;

-- Sort with LIMIT
SELECT * FROM products 
ORDER BY price DESC LIMIT 5;
```

**Reasoning:** `ORDER BY` determines result order. Ascending is default. Sort on multiple columns for tie-breaking. Combine with `LIMIT` for "top N" queries.

---

## Aggregate Functions

```sql
-- Count rows
SELECT COUNT(*) FROM orders;
SELECT COUNT(DISTINCT customer_id) FROM orders;

-- Sum
SELECT SUM(total) FROM orders;

-- Average
SELECT AVG(price) FROM products;

-- Min/Max
SELECT MIN(price), MAX(price) FROM products;

-- Multiple aggregates
SELECT 
    COUNT(*) as order_count,
    SUM(total) as revenue,
    AVG(total) as avg_order
FROM orders;
```

**Reasoning:** Aggregates compute summary statistics. `COUNT(*)` counts all rows including NULLs, `COUNT(column)` excludes NULLs. Use `DISTINCT` to count unique values. Always alias aggregate columns for clarity.

---

## GROUP BY

```sql
-- Group by single column
SELECT category, COUNT(*) as product_count
FROM products
GROUP BY category;

-- Group by multiple columns
SELECT category, supplier, AVG(price) as avg_price
FROM products
GROUP BY category, supplier;

-- Group with HAVING (filter groups)
SELECT customer_id, COUNT(*) as order_count
FROM orders
GROUP BY customer_id
HAVING COUNT(*) > 5;

-- Group with ORDER BY
SELECT category, SUM(quantity) as total_sold
FROM sales
GROUP BY category
ORDER BY total_sold DESC;
```

**Reasoning:** `GROUP BY` creates groups for aggregation. Every non-aggregated column in `SELECT` must be in `GROUP BY`. Use `HAVING` to filter groups (post-aggregation), `WHERE` to filter rows (pre-aggregation).

---

## JOIN Operations

```sql
-- INNER JOIN (matching rows only)
SELECT o.order_id, c.customer_name, o.total
FROM orders o
INNER JOIN customers c ON o.customer_id = c.customer_id;

-- LEFT JOIN (all from left table)
SELECT c.customer_name, o.order_id
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id;

-- RIGHT JOIN (all from right table)
SELECT o.order_id, c.customer_name
FROM orders o
RIGHT JOIN customers c ON o.customer_id = c.customer_id;

-- Multiple joins
SELECT o.order_id, c.customer_name, p.product_name
FROM orders o
INNER JOIN customers c ON o.customer_id = c.customer_id
INNER JOIN order_items oi ON o.order_id = oi.order_id
INNER JOIN products p ON oi.product_id = p.product_id;
```

**Reasoning:** `INNER JOIN` returns only matching records. `LEFT JOIN` keeps all left table records, useful for finding missing relationships. Use table aliases (o, c) for readability. Chain joins to combine multiple tables.

---

## Subqueries

```sql
-- Subquery in WHERE
SELECT * FROM products
WHERE price > (SELECT AVG(price) FROM products);

-- Subquery in FROM
SELECT category, avg_price
FROM (
    SELECT category, AVG(price) as avg_price
    FROM products
    GROUP BY category
) as category_stats
WHERE avg_price > 100;

-- Subquery in SELECT
SELECT 
    customer_name,
    (SELECT COUNT(*) FROM orders 
     WHERE orders.customer_id = customers.customer_id) as order_count
FROM customers;

-- EXISTS
SELECT * FROM customers c
WHERE EXISTS (
    SELECT 1 FROM orders o 
    WHERE o.customer_id = c.customer_id
);
```

**Reasoning:** Subqueries enable complex filtering and nested logic. Use in `WHERE` for dynamic filters, in `FROM` for pre-aggregation, in `SELECT` for correlated calculations. `EXISTS` is efficient for checking existence.

---

## CASE Statements

```sql
-- Simple CASE
SELECT 
    product_name,
    price,
    CASE 
        WHEN price < 50 THEN 'Budget'
        WHEN price < 200 THEN 'Mid-range'
        ELSE 'Premium'
    END as price_category
FROM products;

-- CASE in aggregation
SELECT 
    category,
    SUM(CASE WHEN status = 'sold' THEN 1 ELSE 0 END) as sold_count,
    SUM(CASE WHEN status = 'available' THEN 1 ELSE 0 END) as available_count
FROM products
GROUP BY category;
```

**Reasoning:** `CASE` creates conditional logic in queries. Use for categorization, conditional aggregation, or custom sorting. Each `WHEN` is evaluated in order; use `ELSE` for default case.

---

## Date Functions

```sql
-- Current date/time
SELECT CURRENT_DATE, CURRENT_TIMESTAMP;

-- Extract parts
SELECT 
    order_date,
    YEAR(order_date) as year,
    MONTH(order_date) as month,
    DAY(order_date) as day
FROM orders;

-- Date arithmetic
SELECT order_date, 
       DATE_ADD(order_date, INTERVAL 7 DAY) as delivery_date
FROM orders;

-- Date difference
SELECT DATEDIFF(CURRENT_DATE, order_date) as days_ago
FROM orders;

-- Filter by date
SELECT * FROM orders
WHERE order_date >= DATE_SUB(CURRENT_DATE, INTERVAL 30 DAY);
```

**Reasoning:** Date functions enable time-based analysis. Use `YEAR()`, `MONTH()` for grouping by time periods. `DATE_ADD()` and `DATE_SUB()` for calculating future/past dates. Filter recent data with date arithmetic.

---

## String Functions

```sql
-- Concatenation
SELECT CONCAT(first_name, ' ', last_name) as full_name
FROM customers;

-- Case conversion
SELECT UPPER(email), LOWER(city) FROM customers;

-- Substring
SELECT SUBSTRING(phone, 1, 3) as area_code FROM customers;

-- Length
SELECT email, LENGTH(email) as email_length FROM customers;

-- Trim whitespace
SELECT TRIM(product_name) FROM products;

-- Replace
SELECT REPLACE(description, 'old', 'new') FROM products;
```

**Reasoning:** String functions clean and transform text data. Use `CONCAT()` for combining fields, `TRIM()` to remove spaces, `SUBSTRING()` to extract parts. Useful for data cleaning and formatting output.

---

## Common Table Expressions (CTEs)

```sql
-- Single CTE
WITH high_value_customers AS (
    SELECT customer_id, SUM(total) as lifetime_value
    FROM orders
    GROUP BY customer_id
    HAVING SUM(total) > 1000
)
SELECT c.customer_name, hvc.lifetime_value
FROM customers c
INNER JOIN high_value_customers hvc 
    ON c.customer_id = hvc.customer_id;

-- Multiple CTEs
WITH 
monthly_sales AS (
    SELECT 
        MONTH(order_date) as month,
        SUM(total) as revenue
    FROM orders
    GROUP BY MONTH(order_date)
),
avg_revenue AS (
    SELECT AVG(revenue) as avg_monthly_revenue
    FROM monthly_sales
)
SELECT * FROM monthly_sales
CROSS JOIN avg_revenue;
```

**Reasoning:** CTEs make complex queries readable by breaking them into named steps. Use instead of subqueries for clarity. Can reference multiple times. Essential for recursive queries and multi-step analysis.

