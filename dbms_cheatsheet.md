# Database Management Systems Cheat Sheet

## Database Design Fundamentals

```sql
-- Primary Key: Unique identifier for each row
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    email VARCHAR(100) UNIQUE,
    first_name VARCHAR(50),
    last_name VARCHAR(50)
);

-- Foreign Key: Reference to another table
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    order_date DATE,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

-- Composite Primary Key
CREATE TABLE order_items (
    order_id INT,
    product_id INT,
    quantity INT,
    PRIMARY KEY (order_id, product_id)
);
```

**Reasoning:** Primary keys ensure row uniqueness and enable efficient lookups. Foreign keys maintain referential integrity. Use composite keys when uniqueness requires multiple columns.

---

## Normalization

**First Normal Form (1NF):** Atomic values, no repeating groups
```sql
-- Violates 1NF (comma-separated values)
-- phone_numbers: "555-1234,555-5678"

-- Correct 1NF
CREATE TABLE customer_phones (
    customer_id INT,
    phone_number VARCHAR(20),
    phone_type VARCHAR(20)
);
```

**Second Normal Form (2NF):** 1NF + no partial dependencies
```sql
-- Violates 2NF (supplier_name depends only on supplier_id)
-- product_id, supplier_id, product_name, supplier_name

-- Correct 2NF: Split into two tables
CREATE TABLE products (
    product_id INT PRIMARY KEY,
    supplier_id INT,
    product_name VARCHAR(100)
);

CREATE TABLE suppliers (
    supplier_id INT PRIMARY KEY,
    supplier_name VARCHAR(100)
);
```

**Third Normal Form (3NF):** 2NF + no transitive dependencies
```sql
-- Violates 3NF (city determines state)
-- customer_id, name, city, state

-- Correct 3NF
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name VARCHAR(100),
    city_id INT
);

CREATE TABLE cities (
    city_id INT PRIMARY KEY,
    city_name VARCHAR(50),
    state VARCHAR(50)
);
```

**Reasoning:** Normalization reduces data redundancy and prevents update anomalies. Aim for 3NF in transactional systems. Denormalize selectively for read-heavy analytics workloads.

---

## Indexes

```sql
-- Single column index
CREATE INDEX idx_customer_email ON customers(email);

-- Composite index
CREATE INDEX idx_order_date_customer 
ON orders(order_date, customer_id);

-- Unique index
CREATE UNIQUE INDEX idx_product_sku ON products(sku);

-- Drop index
DROP INDEX idx_customer_email;

-- View indexes
SHOW INDEX FROM customers;
```

**Reasoning:** Indexes speed up SELECT queries but slow down INSERT/UPDATE/DELETE. Index columns used in WHERE, JOIN, and ORDER BY clauses. Composite indexes follow left-prefix rule. Monitor and remove unused indexes.

---

## Transactions

```sql
-- Begin transaction
START TRANSACTION;

-- Execute operations
UPDATE accounts SET balance = balance - 100 WHERE account_id = 1;
UPDATE accounts SET balance = balance + 100 WHERE account_id = 2;

-- Commit (save changes)
COMMIT;

-- Rollback (undo changes)
ROLLBACK;

-- Transaction with error handling
START TRANSACTION;

UPDATE inventory SET quantity = quantity - 5 WHERE product_id = 101;

-- If quantity becomes negative, rollback
IF (SELECT quantity FROM inventory WHERE product_id = 101) < 0 THEN
    ROLLBACK;
ELSE
    COMMIT;
END IF;
```

**Reasoning:** Transactions ensure ACID properties (Atomicity, Consistency, Isolation, Durability). Use for operations that must succeed or fail together. Always handle errors and rollback on failure.

---

## ACID Properties

**Atomicity:** All operations succeed or all fail
```sql
-- Both updates succeed or both fail
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

**Consistency:** Database moves from one valid state to another
```sql
-- Constraint ensures consistency
CREATE TABLE accounts (
    account_id INT PRIMARY KEY,
    balance DECIMAL(10,2),
    CHECK (balance >= 0)
);
```

**Isolation:** Concurrent transactions don't interfere
```sql
-- Set isolation level
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
START TRANSACTION;
-- operations here
COMMIT;
```

**Durability:** Committed data survives system failures

**Reasoning:** ACID ensures data integrity in multi-user environments. Isolation levels balance consistency vs. performance. Higher isolation prevents anomalies but reduces concurrency.

---

## Constraints

```sql
-- NOT NULL: Column must have value
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL
);

-- UNIQUE: No duplicate values
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    username VARCHAR(50) UNIQUE,
    email VARCHAR(100) UNIQUE
);

-- CHECK: Custom validation
CREATE TABLE products (
    product_id INT PRIMARY KEY,
    price DECIMAL(10,2),
    quantity INT,
    CHECK (price > 0),
    CHECK (quantity >= 0)
);

-- DEFAULT: Default value
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    status VARCHAR(20) DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Foreign key with CASCADE
CREATE TABLE order_items (
    item_id INT PRIMARY KEY,
    order_id INT,
    FOREIGN KEY (order_id) REFERENCES orders(order_id)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);
```

**Reasoning:** Constraints enforce business rules at database level. `NOT NULL` prevents missing critical data. `UNIQUE` prevents duplicates. `CHECK` validates custom conditions. `CASCADE` automatically propagates changes.

---

## Views

```sql
-- Create view
CREATE VIEW customer_orders AS
SELECT 
    c.customer_id,
    c.customer_name,
    COUNT(o.order_id) as order_count,
    SUM(o.total) as lifetime_value
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.customer_name;

-- Query view
SELECT * FROM customer_orders WHERE order_count > 5;

-- Update view (if updatable)
UPDATE customer_orders SET customer_name = 'New Name' 
WHERE customer_id = 1;

-- Drop view
DROP VIEW customer_orders;

-- Materialized view (PostgreSQL)
CREATE MATERIALIZED VIEW sales_summary AS
SELECT product_id, SUM(quantity) as total_sold
FROM order_items
GROUP BY product_id;

REFRESH MATERIALIZED VIEW sales_summary;
```

**Reasoning:** Views simplify complex queries and improve security by limiting data access. Regular views are virtual (computed on query). Materialized views store results physically for performance but require manual refresh.

---

## Stored Procedures

```sql
-- Create procedure
DELIMITER //
CREATE PROCEDURE get_customer_orders(IN customer_id INT)
BEGIN
    SELECT * FROM orders WHERE orders.customer_id = customer_id;
END //
DELIMITER ;

-- Execute procedure
CALL get_customer_orders(101);

-- Procedure with OUT parameter
DELIMITER //
CREATE PROCEDURE get_order_total(
    IN order_id INT,
    OUT total DECIMAL(10,2)
)
BEGIN
    SELECT SUM(price * quantity) INTO total
    FROM order_items
    WHERE order_items.order_id = order_id;
END //
DELIMITER ;

-- Execute with OUT
CALL get_order_total(501, @total);
SELECT @total;

-- Drop procedure
DROP PROCEDURE get_customer_orders;
```

**Reasoning:** Stored procedures encapsulate business logic in the database. Benefits: reduced network traffic, improved security, code reuse. Use for complex operations requiring multiple queries.

---

## Triggers

```sql
-- BEFORE INSERT trigger
DELIMITER //
CREATE TRIGGER before_product_insert
BEFORE INSERT ON products
FOR EACH ROW
BEGIN
    SET NEW.created_at = NOW();
    SET NEW.sku = UPPER(NEW.sku);
END //
DELIMITER ;

-- AFTER UPDATE trigger
DELIMITER //
CREATE TRIGGER after_order_update
AFTER UPDATE ON orders
FOR EACH ROW
BEGIN
    IF NEW.status = 'shipped' THEN
        INSERT INTO order_history (order_id, action, timestamp)
        VALUES (NEW.order_id, 'shipped', NOW());
    END IF;
END //
DELIMITER ;

-- BEFORE DELETE trigger
DELIMITER //
CREATE TRIGGER before_customer_delete
BEFORE DELETE ON customers
FOR EACH ROW
BEGIN
    INSERT INTO deleted_customers 
    SELECT * FROM customers WHERE customer_id = OLD.customer_id;
END //
DELIMITER ;

-- Drop trigger
DROP TRIGGER before_product_insert;
```

**Reasoning:** Triggers automatically execute on data changes. Use for auditing, enforcing complex constraints, or maintaining derived data. Be cautious: triggers can complicate debugging and affect performance.

---

## Performance Optimization

```sql
-- Analyze query execution
EXPLAIN SELECT * FROM orders 
WHERE customer_id = 101 AND order_date > '2024-01-01';

-- Add index based on EXPLAIN results
CREATE INDEX idx_customer_date ON orders(customer_id, order_date);

-- Analyze table statistics
ANALYZE TABLE orders;

-- Optimize table
OPTIMIZE TABLE orders;

-- Query optimization techniques
-- Use specific columns instead of SELECT *
SELECT order_id, total FROM orders;

-- Use LIMIT for large results
SELECT * FROM orders LIMIT 1000;

-- Avoid functions in WHERE clause
-- Slow: WHERE YEAR(order_date) = 2024
-- Fast: WHERE order_date >= '2024-01-01' AND order_date < '2025-01-01'

-- Use EXISTS instead of COUNT
-- Slow: SELECT * FROM customers WHERE (SELECT COUNT(*) FROM orders WHERE customer_id = customers.customer_id) > 0
-- Fast: SELECT * FROM customers WHERE EXISTS (SELECT 1 FROM orders WHERE customer_id = customers.customer_id)
```

**Reasoning:** Use `EXPLAIN` to identify slow queries. Add indexes on filtered/joined columns. Avoid SELECT *. Use specific date ranges instead of functions. `EXISTS` is faster than `COUNT` for existence checks.

---

## Backup and Recovery

```sql
-- Backup database (command line)
-- mysqldump -u username -p database_name > backup.sql

-- Restore database
-- mysql -u username -p database_name < backup.sql

-- Backup specific table
-- mysqldump -u username -p database_name table_name > table_backup.sql

-- Point-in-time recovery (requires binary logs)
-- mysqlbinlog binlog.000001 | mysql -u username -p

-- Export to CSV
SELECT * FROM orders
INTO OUTFILE '/tmp/orders.csv'
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '
';

-- Import from CSV
LOAD DATA INFILE '/tmp/orders.csv'
INTO TABLE orders
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '
'
IGNORE 1 ROWS;
```

**Reasoning:** Regular backups prevent data loss. Use mysqldump for logical backups (portable, slower). Use file system snapshots for physical backups (faster, platform-specific). Test restore procedures regularly.

---

## User Management and Security

```sql
-- Create user
CREATE USER 'analyst'@'localhost' IDENTIFIED BY 'secure_password';

-- Grant privileges
GRANT SELECT, INSERT ON database.* TO 'analyst'@'localhost';
GRANT ALL PRIVILEGES ON database.* TO 'admin'@'localhost';

-- Revoke privileges
REVOKE INSERT ON database.* FROM 'analyst'@'localhost';

-- View privileges
SHOW GRANTS FOR 'analyst'@'localhost';

-- Change password
ALTER USER 'analyst'@'localhost' IDENTIFIED BY 'new_password';

-- Delete user
DROP USER 'analyst'@'localhost';

-- Create read-only user
CREATE USER 'readonly'@'%' IDENTIFIED BY 'password';
GRANT SELECT ON database.* TO 'readonly'@'%';

-- Apply changes
FLUSH PRIVILEGES;
```

**Reasoning:** Follow principle of least privilege. Create role-specific users (analyst, admin). Use strong passwords. Limit access to specific hosts with '@hostname'. Regularly audit user permissions.

