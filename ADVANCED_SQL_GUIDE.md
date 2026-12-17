# 🗄️ Advanced SQL Database Guide & Tips

Welcome to my Advanced SQL guide! I am **Sushil Khadka (Mount Ark)**, a learner from Nepal and the founder of **Varkonex** 🇳🇵.

This guide is for learners who already know basic SQL (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) and want to build faster, safer, and better-designed databases.

> **Golden rule:** A good database is not only about storing data. It is about storing the *right* data, in the *right* place, with rules that protect it.

---

## 📚 Table of Contents

1. [Database Design](#1-database-design)
2. [Normalization](#2-normalization)
3. [Keys and Constraints](#3-keys-and-constraints)
4. [Indexes](#4-indexes)
5. [Advanced Joins](#5-advanced-joins)
6. [Subqueries and CTEs](#6-subqueries-and-ctes)
7. [Window Functions](#7-window-functions)
8. [Transactions](#8-transactions)
9. [Views](#9-views)
10. [Stored Procedures and Triggers](#10-stored-procedures-and-triggers)
11. [Query Performance](#11-query-performance)
12. [Security](#12-security)
13. [Backup and Recovery](#13-backup-and-recovery)
14. [Pro Tips Checklist](#14-pro-tips-checklist)
15. [Practice Projects](#15-practice-projects)

---

## 1. Database Design

Before writing SQL, answer these questions:

- What things (entities) do I need? Example: `users`, `products`, `orders`
- How are they related? Example: one user can have many orders
- What must never be wrong? Example: an order must belong to a real user
- What questions will I ask often? Example: "Show today's sales"

### Example: Online Shop Schema

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE products (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(150) NOT NULL,
    price DECIMAL(10, 2) NOT NULL CHECK (price >= 0),
    stock INT NOT NULL DEFAULT 0 CHECK (stock >= 0)
);

CREATE TABLE orders (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE order_items (
    order_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    quantity INT NOT NULL CHECK (quantity > 0),
    unit_price DECIMAL(10, 2) NOT NULL CHECK (unit_price >= 0),
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (order_id) REFERENCES orders(id),
    FOREIGN KEY (product_id) REFERENCES products(id)
);
```

### Design Tips

- Use clear table names: `order_items`, not `tbl2`
- Use one table for one type of thing
- Store money as `DECIMAL`, never as `FLOAT`
- Store dates as `DATE` / `TIMESTAMP`, never as text
- Add `created_at` and `updated_at` to important tables

---

## 2. Normalization

Normalization means removing repeated data so you update information in only one place.

### Bad Design (Repeated Data)

| order_id | customer_name | customer_email | product |
|---|---|---|---|
| 1 | Sushil | sushil@example.com | Laptop |
| 2 | Sushil | sushil@example.com | Mouse |

If the email changes, you must fix it in many rows. Easy to make a mistake!

### Good Design (Separated Tables)

- `users` table stores the customer once
- `orders` table stores only `user_id`
- `products` table stores each product once

### Simple Normal Forms

- **1NF:** Each cell holds one value. No lists inside a cell like `"apple,banana,mango"`.
- **2NF:** Every column depends on the whole primary key.
- **3NF:** Columns depend on the key, not on other non-key columns.

> **Tip:** Normalize first for correctness. Denormalize later only when you have a proven speed problem.

---

## 3. Keys and Constraints

Constraints are rules the database enforces for you, even if your app has a bug.

```sql
CREATE TABLE students (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(255) NOT NULL UNIQUE,
    age INT CHECK (age >= 5 AND age <= 100),
    country VARCHAR(60) NOT NULL DEFAULT 'Nepal'
);
```

| Constraint | Meaning |
|---|---|
| `PRIMARY KEY` | Unique ID for every row |
| `FOREIGN KEY` | Must match a row in another table |
| `UNIQUE` | No duplicates allowed |
| `NOT NULL` | Value is required |
| `CHECK` | Value must pass a rule |
| `DEFAULT` | Automatic value if none is given |

### Foreign Key Actions

```sql
FOREIGN KEY (user_id) REFERENCES users(id)
    ON DELETE CASCADE
    ON UPDATE CASCADE
```

- `CASCADE` — delete/update child rows automatically
- `RESTRICT` — block the delete if children exist
- `SET NULL` — keep child rows, clear the link

> **Tip:** Choose delete behavior carefully. `CASCADE` is powerful and dangerous.

---

## 4. Indexes

An index is like a book's index page. It helps the database find rows fast without reading the whole table.

```sql
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_created_at ON orders(created_at);
CREATE INDEX idx_users_email ON users(email);
```

### When to Add an Index

- Columns used often in `WHERE`
- Columns used in `JOIN`
- Columns used in `ORDER BY`
- Foreign key columns

### Index Tips

- Indexes speed up reading but slow down writing a little
- Too many indexes waste space and slow inserts
- A composite index helps multi-column searches:

```sql
CREATE INDEX idx_orders_user_status ON orders(user_id, status);
```

This helps queries like:

```sql
SELECT * FROM orders
WHERE user_id = 10 AND status = 'paid';
```

> **Tip:** Index for your real queries, not for every column.

---

## 5. Advanced Joins

### INNER JOIN — Only Matching Rows

```sql
SELECT u.name, o.id AS order_id, o.status
FROM users u
INNER JOIN orders o ON o.user_id = u.id;
```

### LEFT JOIN — Keep All Left Rows

Find users who have never ordered:

```sql
SELECT u.name
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE o.id IS NULL;
```

### Join Many Tables

Total spent by each user:

```sql
SELECT
    u.name,
    COUNT(DISTINCT o.id) AS total_orders,
    SUM(oi.quantity * oi.unit_price) AS total_spent
FROM users u
JOIN orders o ON o.user_id = u.id
JOIN order_items oi ON oi.order_id = o.id
WHERE o.status = 'paid'
GROUP BY u.id, u.name
ORDER BY total_spent DESC;
```

### Join Tips

- Always write the join condition clearly with `ON`
- Use table aliases (`u`, `o`) to keep queries readable
- Watch out: joining can multiply rows and break `SUM` / `COUNT`

---

## 6. Subqueries and CTEs

### Subquery

Products more expensive than the average price:

```sql
SELECT name, price
FROM products
WHERE price > (SELECT AVG(price) FROM products);
```

### CTE (Common Table Expression)

CTEs make big queries readable, step by step:

```sql
WITH paid_orders AS (
    SELECT * FROM orders WHERE status = 'paid'
),
user_totals AS (
    SELECT user_id, COUNT(*) AS order_count
    FROM paid_orders
    GROUP BY user_id
)
SELECT u.name, ut.order_count
FROM user_totals ut
JOIN users u ON u.id = ut.user_id
ORDER BY ut.order_count DESC;
```

### Recursive CTE (Example: Number Series)

```sql
WITH RECURSIVE numbers AS (
    SELECT 1 AS n
    UNION ALL
    SELECT n + 1 FROM numbers WHERE n < 10
)
SELECT * FROM numbers;
```

> **Tip:** If a query is hard to read, break it into CTEs with meaningful names.

---

## 7. Window Functions

Window functions calculate across rows without collapsing them like `GROUP BY`.

### Rank Products by Price

```sql
SELECT
    name,
    price,
    RANK() OVER (ORDER BY price DESC) AS price_rank,
    ROW_NUMBER() OVER (ORDER BY price DESC) AS row_num
FROM products;
```

### Running Total of Sales

```sql
SELECT
    created_at,
    total,
    SUM(total) OVER (ORDER BY created_at) AS running_total
FROM orders;
```

### Top 3 Products in Each Category

```sql
WITH ranked AS (
    SELECT
        name,
        category,
        price,
        ROW_NUMBER() OVER (
            PARTITION BY category
            ORDER BY price DESC
        ) AS rn
    FROM products
)
SELECT * FROM ranked WHERE rn <= 3;
```

Useful window functions: `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `LAG()`, `LEAD()`, `SUM() OVER (...)`.

---

## 8. Transactions

A transaction groups statements so they all succeed or all fail together. This is **ACID**:

- **Atomicity** — all or nothing
- **Consistency** — rules stay valid
- **Isolation** — transactions don't disturb each other
- **Durability** — saved data survives a crash

### Example: Transfer Money Safely

```sql
START TRANSACTION;

UPDATE accounts SET balance = balance - 1000 WHERE id = 1;
UPDATE accounts SET balance = balance + 1000 WHERE id = 2;

COMMIT;
```

If something fails before `COMMIT`, use:

```sql
ROLLBACK;
```

> **Tip:** Use transactions for payments, stock changes, and any multi-step update that must stay correct.

---

## 9. Views

A view is a saved query that behaves like a table.

```sql
CREATE VIEW paid_order_summary AS
SELECT
    u.name AS customer,
    COUNT(o.id) AS orders_count
FROM users u
JOIN orders o ON o.user_id = u.id
WHERE o.status = 'paid'
GROUP BY u.id, u.name;
```

Then query it simply:

```sql
SELECT * FROM paid_order_summary ORDER BY orders_count DESC;
```

Views are great for reports and for hiding complex joins from beginners.

---

## 10. Stored Procedures and Triggers

### Stored Procedure

```sql
DELIMITER //

CREATE PROCEDURE GetUserOrders(IN p_user_id BIGINT)
BEGIN
    SELECT * FROM orders WHERE user_id = p_user_id;
END //

DELIMITER ;

CALL GetUserOrders(10);
```

### Trigger

Automatically log product price changes:

```sql
CREATE TABLE price_history (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    product_id BIGINT,
    old_price DECIMAL(10, 2),
    new_price DECIMAL(10, 2),
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

> **Tip:** Use procedures and triggers carefully. Hidden logic can surprise developers. Document them well.

---

## 11. Query Performance

### Use EXPLAIN

```sql
EXPLAIN SELECT * FROM orders WHERE user_id = 10;
```

Look for:

- Full table scans on big tables
- Missing indexes
- Very high row estimates

### Performance Tips

- ❌ Avoid `SELECT *` in real apps — select only needed columns
- ✅ Use `LIMIT` for large results and pagination
- ❌ Avoid functions on indexed columns in `WHERE`:

```sql
-- Slow: function on the column
SELECT * FROM orders WHERE YEAR(created_at) = 2026;

-- Faster: range condition
SELECT * FROM orders
WHERE created_at >= '2026-01-01'
  AND created_at < '2027-01-01';
```

- ✅ Filter early, join later
- ✅ Use `EXISTS` instead of `IN` for big subqueries when checking presence:

```sql
SELECT u.name
FROM users u
WHERE EXISTS (
    SELECT 1 FROM orders o WHERE o.user_id = u.id
);
```

- ❌ Avoid `LIKE '%word%'` on huge tables without a full-text index
- ✅ Keep statistics and indexes maintained

### Pagination Tip

For very large tables, keyset pagination is faster than big `OFFSET` values:

```sql
SELECT * FROM orders
WHERE id > 10000
ORDER BY id
LIMIT 20;
```

---

## 12. Security

### Prevent SQL Injection

Never build SQL by joining user input into a string.

```python
# ❌ Dangerous
query = "SELECT * FROM users WHERE email = '" + email + "'"

# ✅ Safe: parameterized query
cursor.execute("SELECT * FROM users WHERE email = %s", (email,))
```

### Security Checklist

- Use parameterized queries / prepared statements everywhere
- Give each app user only the permissions it needs
- Never store plain-text passwords — store a strong password hash
- Keep database ports private; don't expose them to the whole internet
- Encrypt connections with TLS where possible
- Back up regularly and test restoring

---

## 13. Backup and Recovery

A backup you have never tested is only a hope.

- Schedule automatic backups (daily or more often for important data)
- Keep copies in more than one place
- Test restoring into a separate database
- Know your recovery goals:
  - **RPO** — how much data loss is acceptable?
  - **RTO** — how fast must you be back online?

Example MySQL backup:

```bash
mysqldump -u root -p my_database > backup.sql
```

Example restore:

```bash
mysql -u root -p my_database < backup.sql
```

---

## 14. Pro Tips Checklist

- ✅ Design tables before writing app code
- ✅ Use primary keys and foreign keys always
- ✅ Add `NOT NULL`, `UNIQUE`, and `CHECK` constraints
- ✅ Use `DECIMAL` for money
- ✅ Index `WHERE`, `JOIN`, and `ORDER BY` columns
- ✅ Use CTEs to make complex queries readable
- ✅ Learn window functions — they solve hard report problems elegantly
- ✅ Wrap multi-step changes in transactions
- ✅ Check slow queries with `EXPLAIN`
- ✅ Never use string-built SQL with user input
- ✅ Back up and test restores
- ✅ Name things clearly: future you says thank you
- ❌ Don't store lists in one cell
- ❌ Don't repeat the same data in many tables
- ❌ Don't add indexes blindly to every column

---

## 15. Practice Projects

Build these to level up:

1. **Library System** — books, members, borrow/return records, late fees
2. **Online Shop** — users, products, orders, payments, stock control
3. **School Management** — students, teachers, classes, marks, attendance
4. **Blog Platform** — users, posts, comments, likes, tags
5. **Expense Tracker** — categories, transactions, monthly reports with window functions

### Challenge Queries to Try

- Top 5 customers by total spending
- Products that have never been sold
- Monthly sales growth percentage
- Users who ordered in the last 30 days but not before
- Running total of daily revenue

---

## 🌟 Final Words

SQL is a superpower. Every app — from a small student project in Nepal to the biggest company in the world — needs data stored safely and queried smartly.

Keep learning, keep building, and keep asking better questions of your data.

> Learn every day, stay curious, and keep moving forward.

— **Sushil Khadka (Mount Ark)** 🇳🇵  
Founder of **Varkonex**
