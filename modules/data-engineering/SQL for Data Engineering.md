---
title: "SQL for Data Engineering"
slug: "sql-data-engineering"
tags: "SQL,WINDOW-FUNCTIONS,CTE,DATA-VALIDATION,POSTGRESQL,QUERY-OPTIMIZATION"
description: "Master SQL for pipelines - window functions, CTEs, SCD Type 2, and validation queries every data engineer writes daily."
primaryKeyword: "sql for data engineering"
---

## Why SQL Is the Skill That Never Leaves Your Desk

A dashboard at Zerodha shows yesterday's trade volume as zero. Support is already fielding questions. The pipeline logs show every task succeeded - no errors, no failed retries, nothing red anywhere in Airflow. The bug is not in the pipeline code at all. It is in a single SQL query three layers deep, where a `WHERE` clause silently excluded every row from the busiest exchange.

This is the moment every data engineer eventually meets, and SQL is the language they meet it in. Python builds the pipeline that moves data around. SQL is what you write to actually look at that data, question it, reshape it, and prove it is correct - every single day, on every single system you touch.

* Application SQL and analytical SQL are different jobs wearing the same syntax. A checkout page runs `SELECT * FROM orders WHERE id = 4471` against one row in milliseconds. A data engineer runs a query that scans two years of orders, joins them to five other tables, and groups the result by city and month - and that query has to finish in a reasonable time even at hundreds of millions of rows.
* SQL shows up at every stage of a data engineer's day - querying a source system to understand what you are about to extract, transforming raw data inside a warehouse, and validating that a pipeline's output actually looks right before anyone downstream trusts it.
* Every data engineer interview tests SQL directly, and nearly every job posting lists it as a required skill - not because it is trendy, but because nothing has replaced it as the way humans ask structured questions of structured data.

> 📌 **Remember:** if a pipeline breaks, the first tool you reach for to diagnose it is almost never Python. It is a SQL query against the table that looks wrong.

## Creating and Changing Tables - DDL and DML Basics

Before querying anything, it helps to know how the tables you are about to query came to exist. **DDL (Data Definition Language)** is the set of SQL commands that create and change the structure of a database - tables, columns, types. **DML (Data Manipulation Language)** is the set of commands that add, change, and remove the actual rows inside those tables.

```sql
-- DDL: define the shape of the table before any data exists
CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    customer_id BIGINT,
    amount DECIMAL(10, 2),
    order_date DATE,
    status VARCHAR(20)
);

-- DDL: change a table's structure after it already exists
ALTER TABLE orders ADD COLUMN delivery_partner_id BIGINT;

-- DDL: remove a table entirely, structure and all data with it
DROP TABLE IF EXISTS orders_staging_temp;
```

```sql
-- DML: add rows
INSERT INTO orders (order_id, customer_id, amount, order_date, status)
VALUES (100001, 5521, 649.00, '2026-08-10', 'delivered');

-- DML: change existing rows
UPDATE orders
SET status = 'cancelled'
WHERE order_id = 100001;

-- DML: remove rows
DELETE FROM orders
WHERE status = 'cancelled' AND order_date < '2025-01-01';
```

> **Note:** `DECIMAL(10, 2)` reserves up to 10 total digits with 2 after the decimal point - the right choice for money amounts, since floating-point types can introduce tiny rounding errors that are unacceptable when the column represents Rs and paise.

> 📌 **Remember:** DDL changes are structural and usually far-reaching - an `ALTER TABLE` or `DROP TABLE` run against the wrong environment can break every pipeline reading that table. DML changes affect rows, not structure, but an `UPDATE` or `DELETE` without a `WHERE` clause silently rewrites or empties an entire table. Always run a `SELECT` with the same `WHERE` clause first to see exactly which rows a DML statement is about to touch.

## Primary Keys, Foreign Keys, and Constraints

A **primary key** is the column, or set of columns, that uniquely identifies every row in a table - no two rows can share one, and it can never be NULL. A **foreign key** is a column in one table that points to a primary key in another, and it is how a database enforces that relationships between tables actually make sense.

```sql
CREATE TABLE customers (
    customer_id BIGINT PRIMARY KEY,
    email TEXT UNIQUE NOT NULL,
    signup_date DATE NOT NULL DEFAULT CURRENT_DATE
);

CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    amount DECIMAL(10, 2) CHECK (amount >= 0),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
```

* **PRIMARY KEY** guarantees every row is uniquely identifiable - the column a JOIN usually matches on.
* **FOREIGN KEY** enforces that a value like `customer_id` in `orders` must already exist as a `customer_id` in `customers` - the database rejects an order for a customer that does not exist, instead of silently allowing an orphaned row.
* **UNIQUE** guarantees no two rows share a value in that column, without making it the primary key.
* **NOT NULL** guarantees a column can never be left empty.
* **CHECK** enforces a business rule directly in the schema - here, an order amount can never be negative.

> **Note:** this cluster of rules is called **referential integrity** - the guarantee that relationships declared between tables are never silently violated. It is exactly why a JOIN between `orders` and `customers` can be trusted to behave predictably: the foreign key constraint is what stops an order from ever pointing to a customer that does not exist in the first place.

> 💡 **Practice:** write the `CREATE TABLE` statements for a `restaurants` table and an `orders` table for a Swiggy-style schema, with `restaurant_id` as the primary key on `restaurants` and a foreign key on `orders` pointing to it. Then try inserting an order with a `restaurant_id` that does not exist in `restaurants`, and confirm the database rejects it.

## SELECT, FROM, WHERE - The Query Every Other Query Builds On

Every SQL query starts from the same three clauses. **SELECT** names the columns you want back, **FROM** names the table they come from, and **WHERE** filters which rows qualify before anything else happens.

```sql
-- Every Flipkart order from Bengaluru placed in the last 30 days
SELECT order_id, customer_id, amount, order_date
FROM orders
WHERE city = 'Bengaluru'
  AND order_date >= CURRENT_DATE - INTERVAL '30 days';
```

> **Note:** `WHERE` runs before any grouping or sorting happens. Think of it as a bouncer at the door - rows that fail the condition never make it into the rest of the query at all.

### Filtering, matching, and converting values

A handful of small operators do most of the day-to-day filtering work in pipeline queries, and it is worth knowing them cold before moving into JOINs and aggregation.

```sql
-- DISTINCT removes duplicate rows from the result
SELECT DISTINCT city FROM restaurants;

-- IN checks membership against a list of values, cleaner than chained OR conditions
SELECT * FROM orders WHERE status IN ('delivered', 'out_for_delivery');

-- BETWEEN checks an inclusive range
SELECT * FROM orders WHERE amount BETWEEN 500 AND 2000;

-- LIKE matches a text pattern - % means "any characters", _ means "one character"
-- ILIKE is the case-insensitive version, available in PostgreSQL
SELECT * FROM restaurants WHERE name ILIKE '%biryani%';

-- CAST converts a value from one type to another
SELECT CAST(amount AS INTEGER) AS amount_rounded FROM orders;

-- Common string functions used in cleaning raw data
SELECT UPPER(city), LOWER(email), TRIM(restaurant_name), LENGTH(customer_id)
FROM orders;

-- COUNT(*) counts every row, COUNT(column) skips NULLs in that column
SELECT
    COUNT(*) AS total_rows,
    COUNT(discount_code) AS rows_with_discount,
    COUNT(DISTINCT customer_id) AS unique_customers
FROM orders;
```

> **Note:** `COUNT(*)` and `COUNT(some_column)` often give different answers on the same table, and this trips up beginners constantly - `COUNT(*)` counts rows regardless of NULLs, while `COUNT(some_column)` only counts rows where that specific column is not NULL. `COUNT(DISTINCT column)` adds deduplication on top, counting each unique non-NULL value once.

> 💡 **Practice:** write a query using `LIKE` or `ILIKE` to find every restaurant with "Kitchen" in its name, then a second query using `IN` to select only orders with status `'delivered'` or `'cancelled'`, then compare `COUNT(*)` against `COUNT(DISTINCT customer_id)` on the `orders` table and explain in one sentence what the difference between the two numbers tells you.

### GROUP BY and aggregation - turning rows into answers

Raw rows rarely answer a business question by themselves. **Aggregation** functions like `COUNT`, `SUM`, `AVG`, `MIN`, and `MAX` collapse many rows into one summary value, and `GROUP BY` tells SQL which column defines each group.

```sql
-- Total revenue and order count per restaurant, Swiggy-style
SELECT
    restaurant_id,
    COUNT(*) AS total_orders,
    SUM(amount) AS total_revenue,
    AVG(amount) AS avg_order_value
FROM orders
WHERE status = 'delivered'
GROUP BY restaurant_id;
```

### HAVING - filtering after the group forms

**HAVING** filters groups after aggregation, while `WHERE` filters rows before it. This is the single most common reason a beginner's query throws a syntax error.

```sql
-- Only restaurants with more than 500 delivered orders
SELECT restaurant_id, COUNT(*) AS total_orders
FROM orders
WHERE status = 'delivered'
GROUP BY restaurant_id
HAVING COUNT(*) > 500;
```

> 🔴 **Common Mistake:** writing `WHERE COUNT(*) > 500` instead of `HAVING COUNT(*) > 500` throws a syntax error, because `WHERE` runs before `GROUP BY` has produced any counts to filter on. If your filter condition uses an aggregate function, it belongs in `HAVING`, never `WHERE`.

### ORDER BY, LIMIT, and aliases

```sql
-- Top 5 restaurants by revenue, most readable output first
SELECT
    restaurant_id,
    SUM(amount) AS total_revenue   -- alias makes the output column readable
FROM orders
WHERE status = 'delivered'
GROUP BY restaurant_id
ORDER BY total_revenue DESC
LIMIT 5;
```

### Handling NULLs - because real data always has gaps

**NULL** means "this value is unknown or missing" - it is not zero, not an empty string, and it does not equal anything, including itself.

```sql
-- COALESCE substitutes a default value when a column is NULL
SELECT
    order_id,
    COALESCE(discount_code, 'NONE') AS discount_code,
    -- NULLIF returns NULL if two values match - useful to avoid divide-by-zero
    amount / NULLIF(item_count, 0) AS price_per_item
FROM orders
WHERE delivery_partner_id IS NOT NULL;   -- IS NULL / IS NOT NULL, never = NULL
```

> 🔴 **Common Mistake:** writing `WHERE discount_code = NULL` returns zero rows every time, because NULL never equals anything with `=`, not even another NULL. Always use `IS NULL` or `IS NOT NULL` to test for missing values.

> 💡 **Practice:** using a sample `orders` table, write one query that counts delivered orders per city with more than 100 orders, and a second query that shows the average order value with NULL discount codes replaced by the string `'NONE'`.

## CASE WHEN - Conditional Logic Inside a Query

**CASE WHEN** lets a query make a decision per row, the same way an `if/elif/else` does in Python, but expressed as an expression that produces a value for a column.

```sql
-- Bucket every order into a size category, right inside the SELECT
SELECT
    order_id,
    amount,
    CASE
        WHEN amount >= 5000 THEN 'high'
        WHEN amount >= 1000 THEN 'medium'
        ELSE 'low'
    END AS order_category
FROM orders;
```

> **Note:** `CASE WHEN` checks each condition top to bottom and stops at the first match, so order matters - here, an amount of 6000 matches the first branch and never reaches the second. `ELSE` catches everything that fell through every prior condition; leaving it out means non-matching rows get NULL instead of a default label.

`CASE WHEN` is not a beginner curiosity - it is one of the most-used pieces of syntax in real transformation work, showing up constantly inside dbt models, warehouse marts, and data quality checks wherever raw values need to become business-readable categories.

> 💡 **Practice:** write a query that adds a `delivery_speed` column to `orders` using `CASE WHEN`, labelling orders `'fast'` if delivered within 30 minutes, `'normal'` within 60 minutes, and `'slow'` otherwise, based on a `delivery_minutes` column.

## JOINs - Connecting Tables the Way Real Data Is Split

Production data is never one giant table. A Razorpay-style payments system keeps `payments`, `merchants`, and `payment_methods` as separate tables, and a **JOIN** is how you combine rows across them based on a matching column.

    orders                  restaurants
    +-----------+           +---------------+
    | order_id  |           | restaurant_id |
    | rest_id   |---------->| name          |
    | amount    |  matches  | city          |
    +-----------+           +---------------+

* **INNER JOIN** keeps only rows that match in both tables - an order with no matching restaurant record disappears entirely.
* **LEFT JOIN** keeps every row from the left table, filling in NULLs for any right-table columns that have no match.
* **RIGHT JOIN** is the mirror of LEFT JOIN - rarely used, since you can always rewrite it as a LEFT JOIN by swapping table order.
* **FULL OUTER JOIN** keeps every row from both tables, matched where possible, NULL-filled where not.
* **CROSS JOIN** pairs every row in one table with every row in the other - a cartesian product, rarely intentional but important to recognise when a query accidentally produces one.

```sql
-- INNER JOIN - only orders that have a matching restaurant record
SELECT o.order_id, o.amount, r.name AS restaurant_name
FROM orders o
INNER JOIN restaurants r ON o.restaurant_id = r.restaurant_id;

-- LEFT JOIN - every order, even ones whose restaurant record was deleted
SELECT o.order_id, o.amount, r.name AS restaurant_name
FROM orders o
LEFT JOIN restaurants r ON o.restaurant_id = r.restaurant_id;
```

> 📌 **Engineering Decision:** default to LEFT JOIN when building a pipeline query, not INNER JOIN. INNER JOIN silently drops rows the moment a matching key is missing on either side, and in a pipeline that means data quietly disappears from a report with no error anywhere. Reach for INNER JOIN only when you have deliberately decided that unmatched rows are not wanted in the result - and even then, count rows before and after the join so the drop is a decision, not a surprise.

> 🔴 **Common Mistake:** writing a JOIN without checking whether the row count after the join matches expectations produces silently wrong results. A join on a column that is not actually unique on one side (for example, joining orders to a restaurants table that accidentally has duplicate restaurant_id rows) multiplies rows instead of matching them one-to-one - always sanity-check row counts before trusting a joined result.

## SQL Execution Order - Why WHERE, HAVING, and Aliases Behave the Way They Do

A SQL query reads top to bottom, but it does not *run* top to bottom. The database executes clauses in a fixed logical order that has nothing to do with the order you type them in, and nearly every confusing SQL bug traces back to not knowing this order.

    1. FROM / JOIN     -- gather and combine the source tables first
    2. WHERE           -- filter individual rows
    3. GROUP BY         -- collapse rows into groups
    4. HAVING           -- filter groups
    5. SELECT           -- compute output columns and aliases
    6. WINDOW FUNCTIONS -- calculated after SELECT's other expressions
    7. ORDER BY         -- sort the final result
    8. LIMIT            -- cut down to the requested row count

> **Note:** this is exactly why `WHERE` cannot reference a column alias defined in `SELECT` - the alias does not exist yet when `WHERE` runs, since `SELECT` executes after it. It is also why `HAVING` can use aggregate functions but `WHERE` cannot - by the time `HAVING` runs, `GROUP BY` has already produced the aggregates. And it is why a window function's result cannot be filtered directly in the same query's `WHERE` clause - window functions are computed even later than `SELECT`'s other columns.

Keeping this order in your head turns a list of syntax rules into one coherent mental model - `WHERE` vs `HAVING`, why aliases sometimes work in `ORDER BY` but never in `WHERE`, and why window function results always need an outer query to filter on.

## Window Functions - The Skill Every Interview Tests

**GROUP BY** collapses many rows into one row per group. A **window function** does something different - it performs a calculation across a set of related rows but keeps every original row in the output. This is the single most tested SQL skill in data engineering interviews, because so much of real pipeline logic depends on it.

### ROW_NUMBER, RANK, and DENSE_RANK - three ways to number rows

```sql
-- Rank Zerodha customers by total trade value within each city
SELECT
    customer_id,
    city,
    total_trade_value,
    ROW_NUMBER() OVER (PARTITION BY city ORDER BY total_trade_value DESC) AS row_num,
    RANK()       OVER (PARTITION BY city ORDER BY total_trade_value DESC) AS rnk,
    DENSE_RANK() OVER (PARTITION BY city ORDER BY total_trade_value DESC) AS dense_rnk
FROM customer_trade_totals;
```

> **Note:** `PARTITION BY` splits the rows into groups the same way `GROUP BY` would, but instead of collapsing each group into one row, the window function calculates within each group and returns a value for every row. `ROW_NUMBER()` always gives unique, sequential numbers even for tied values. `RANK()` gives tied rows the same rank and then skips the next number (1, 1, 3). `DENSE_RANK()` gives tied rows the same rank without skipping (1, 1, 2).

### LAG and LEAD - looking at the previous or next row

```sql
-- For each customer, compare this order's amount to their previous order
SELECT
    customer_id,
    order_date,
    amount,
    LAG(amount) OVER (PARTITION BY customer_id ORDER BY order_date) AS previous_amount,
    amount - LAG(amount) OVER (PARTITION BY customer_id ORDER BY order_date) AS change_from_last
FROM orders;
```

### Running totals with SUM OVER

```sql
-- Running total of daily GMV for a Flipkart-style dashboard
SELECT
    order_date,
    daily_revenue,
    SUM(daily_revenue) OVER (ORDER BY order_date) AS running_total
FROM daily_revenue_summary;
```

> 💡 **Practice:** write a window function query against an `orders` table that shows, for every order, the customer's order number in sequence (their 1st order, 2nd order, and so on) using `ROW_NUMBER()`, partitioned by `customer_id` and ordered by `order_date`.

### FIRST_VALUE, LAST_VALUE, and defining the window frame

```sql
-- The very first order amount for each customer, shown on every row of theirs
SELECT
    customer_id,
    order_date,
    amount,
    FIRST_VALUE(amount) OVER (
        PARTITION BY customer_id
        ORDER BY order_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS first_order_amount
FROM orders;
```

> **Note:** `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` defines exactly which rows count as "the window" for each calculation - here, everything from the start of the partition up to the current row. Without an explicit frame, some databases default differently, so it is worth being explicit whenever the result depends on it.

## CTEs and Subqueries - Writing SQL a Teammate Can Actually Read

A **CTE (Common Table Expression)** is a named, temporary result set defined with `WITH`, used inside a larger query. It exists to break a complex query into readable, named steps instead of nesting nested subqueries five levels deep.

```sql
-- Without a CTE - readable for maybe the first two lines
SELECT city, AVG(total_revenue)
FROM (
    SELECT restaurant_id, city, SUM(amount) AS total_revenue
    FROM orders o
    JOIN restaurants r ON o.restaurant_id = r.restaurant_id
    WHERE o.status = 'delivered'
    GROUP BY restaurant_id, city
) AS restaurant_revenue
GROUP BY city;

-- With a CTE - the same query, but each step has a name
WITH restaurant_revenue AS (
    SELECT restaurant_id, city, SUM(amount) AS total_revenue
    FROM orders o
    JOIN restaurants r ON o.restaurant_id = r.restaurant_id
    WHERE o.status = 'delivered'
    GROUP BY restaurant_id, city
)
SELECT city, AVG(total_revenue) AS avg_restaurant_revenue
FROM restaurant_revenue
GROUP BY city;
```

> 📌 **Engineering Decision:** reach for a CTE the moment a query needs more than one logical step, even if a subquery would technically work. A subquery nested inside a subquery is unreadable to the next engineer who opens the file - a CTE gives every step a name, so the query reads top to bottom like a short story instead of an onion you have to peel from the inside out.

### Recursive CTEs - walking hierarchical data (Good to Know)

A **recursive CTE** repeatedly queries itself to walk a hierarchy, such as an organisation chart or a category tree with subcategories. Regular CTEs are a Must Know skill you will use daily. Recursive CTEs are Good to Know - useful when hierarchical data shows up, but not something to spend heavy practice time mastering before moving on.

```sql
-- Walk a Flipkart-style product category tree from root to leaf
WITH RECURSIVE category_tree AS (
    -- Base case: top-level categories with no parent
    SELECT category_id, category_name, parent_category_id, 1 AS depth
    FROM categories
    WHERE parent_category_id IS NULL

    UNION ALL

    -- Recursive case: join each level to its children, one level deeper each time
    SELECT c.category_id, c.category_name, c.parent_category_id, ct.depth + 1
    FROM categories c
    JOIN category_tree ct ON c.parent_category_id = ct.category_id
)
SELECT * FROM category_tree ORDER BY depth, category_name;
```

> 💡 **Practice:** rewrite the two-step nested subquery above (average restaurant revenue per city) as a three-step CTE that first computes revenue per restaurant, then joins in restaurant metadata, then aggregates per city - even though it is more lines, notice how much easier each individual step is to check on its own.

## Date and Time in SQL

Pipeline queries filter by date constantly - "last 30 days," "this month," "yesterday" - so handling dates correctly in SQL, not just in Python, is a core skill. These examples use PostgreSQL syntax, matching the rest of this module.

```sql
-- CURRENT_DATE and CURRENT_TIMESTAMP - the two most common starting points
SELECT CURRENT_DATE, CURRENT_TIMESTAMP;

-- DATE_TRUNC rounds a timestamp down to a given precision - month, day, hour, etc.
SELECT
    DATE_TRUNC('month', order_date) AS order_month,
    SUM(amount) AS monthly_revenue
FROM orders
GROUP BY 1
ORDER BY 1;

-- EXTRACT pulls out a specific part of a date - year, month, day, dow (day of week)
SELECT
    order_id,
    EXTRACT(dow FROM order_date) AS day_of_week   -- 0 = Sunday, 6 = Saturday
FROM orders;

-- The interval arithmetic used throughout this module, made explicit
SELECT *
FROM orders
WHERE order_date >= CURRENT_DATE - INTERVAL '30 days';
```

> **Note:** `GROUP BY 1` refers to the first column in the `SELECT` list by position instead of repeating the full expression - a common shorthand once a `GROUP BY` column is a computed expression like `DATE_TRUNC(...)` rather than a plain column name. It means exactly the same thing as writing `GROUP BY DATE_TRUNC('month', order_date)` again.

> 💡 **Practice:** write a query that shows total revenue per calendar month for the last 6 months, using `DATE_TRUNC('month', order_date)`, and a second query using `EXTRACT` that shows which day of the week has the highest average order volume.

## Set Operations - Combining Query Results Vertically

Where a JOIN combines tables side by side by matching columns, a **set operation** stacks the results of two queries on top of each other. Both queries must return the same number of columns with compatible types.

```sql
-- UNION - combines rows and removes exact duplicates
SELECT customer_id FROM app_signups
UNION
SELECT customer_id FROM web_signups;

-- UNION ALL - combines rows and keeps every duplicate
SELECT customer_id FROM app_signups
UNION ALL
SELECT customer_id FROM web_signups;
```

> 📌 **Engineering Decision:** default to `UNION ALL`, not `UNION`, unless you specifically need deduplication. `UNION` has to compare every row against every other row to remove duplicates, which is real extra work on large tables - and in a pipeline context, silently dropping "duplicate" rows that were actually two different legitimate records (two signups with the same customer_id from two genuinely separate events) is a common source of quietly wrong counts. Reach for `UNION` only when you have deliberately decided duplicates should not exist in the result.

`INTERSECT` returns only rows that appear in both queries; `EXCEPT` returns rows from the first query that do not appear in the second. Both are less common in pipeline work than `UNION ALL`, but useful for one-off comparisons - for example, finding customer IDs present in a source system but missing from the warehouse.

> 💡 **Practice:** write a `UNION ALL` query that combines a `swiggy_orders` and a `swiggy_orders_backfill` table into one result set, then write the same query with plain `UNION` and compare the row counts - the difference tells you exactly how many exact-duplicate rows existed between the two tables.

## Performance and Reading a Query Plan

A query that returns correct results but takes four minutes against a 200-million-row table is not actually a working query in production. **EXPLAIN** shows you the plan the database intends to use before running a query; **EXPLAIN ANALYZE** actually runs it and shows real timing alongside the plan.

```sql
EXPLAIN ANALYZE
SELECT restaurant_id, SUM(amount)
FROM orders
WHERE order_date >= '2026-08-01'
GROUP BY restaurant_id;
```

```text
GroupAggregate  (cost=15420.32..15890.11 rows=4200 width=40) (actual time=812.442..915.203 rows=4187 loops=1)
  ->  Sort  (cost=15420.32..15520.10 rows=39912 width=16) (actual time=780.114..802.556 rows=39912 loops=1)
        Sort Key: restaurant_id
        ->  Seq Scan on orders  (cost=0.00..12200.00 rows=39912 width=16) (actual time=0.021..340.882 rows=39912 loops=1)
              Filter: (order_date >= '2026-08-01'::date)
Planning Time: 0.412 ms
Execution Time: 918.775 ms
```

> **Note:** `Seq Scan` means the database read every single row in the table and checked the filter against each one - a table scan. An `Index Scan` instead uses an index to jump straight to the qualifying rows, skipping the rest. A `Seq Scan` on a large table with a highly selective filter is worth investigating, especially if you expected an index to help - but it is not automatically proof that an index is missing. The query planner chooses a `Seq Scan` deliberately whenever it estimates that is actually faster, which happens often on smaller tables or when a filter matches a large fraction of rows. Check the plan, the table statistics, and the available indexes before concluding an index needs to be added.

* Table scans read every row and check the condition against each one - slow on large tables, but sometimes genuinely the planner's best choice, particularly when a filter is not very selective.
* Index scans use a pre-built lookup structure to jump directly to matching rows - fast, but only when the `WHERE` clause filters on an indexed column and the filter is selective enough that scanning the index actually beats scanning the table.
* `SELECT *` in a production query forces the database to read every column even when only two are needed, and it silently breaks downstream code the moment someone adds a new column to the source table. It can also prevent an *index-only* scan specifically - a scan that never touches the underlying table at all - when the index does not already contain every column being requested.
* A well-written `WHERE` clause on an indexed column lets the query planner skip most of the table entirely - this is usually the single biggest lever a data engineer has over query speed.

> 🔴 **Common Mistake:** running `SELECT *` inside a dbt model or pipeline query because it is faster to type means the query's output silently changes shape whenever the source table gains or loses a column, and it can prevent the fastest possible index-only scan when the index does not cover every requested column. Name every column you actually need, every time.

> 📌 **Engineering Decision:** when a repeated aggregation query starts taking real time in a warehouse, the honest first question is not "should I pull this into pandas" - it is "does this table have the right index or partition." SQL run inside the warehouse or database is almost always faster than pulling the same rows over the network into Python and aggregating there, because the data never has to leave the machine it is stored on. Reach for pandas only once the transformation genuinely needs row-by-row logic that SQL cannot express cleanly, or once the result set is already small enough to move.

## SQL for Data Validation - The Queries You Will Write Every Day

Before any transformation or dashboard trusts a table, someone has to check that the data actually looks right. These validation patterns are not exotic - they are the queries a data engineer runs by muscle memory after every pipeline load.

```sql
-- How many rows have a NULL where one should never appear?
SELECT COUNT(*) AS null_amount_count
FROM orders
WHERE amount IS NULL;

-- Are there duplicate order_ids that should be unique?
SELECT order_id, COUNT(*) AS occurrences
FROM orders
GROUP BY order_id
HAVING COUNT(*) > 1;

-- Did any row land with a timestamp in the future - a sign of a bad source clock?
SELECT COUNT(*) AS future_dated_rows
FROM orders
WHERE created_at > CURRENT_TIMESTAMP;

-- Is today's row count wildly different from a typical day?
SELECT COUNT(*) AS todays_row_count
FROM orders
WHERE order_date = CURRENT_DATE;
```

> 💡 **Practice:** write one combined validation query using CTEs that returns a single summary row with four columns - `null_amount_count`, `duplicate_order_id_count`, `future_dated_row_count`, and `todays_row_count` - all computed in one pass over the `orders` table.

## Transactions (Good to Know)

A **transaction** groups multiple database operations so that they either all succeed together or all roll back together - there is no in-between state where only half the changes took effect. This matters anywhere a pipeline runs more than one write that depends on the others being correct, which is exactly the situation the SCD Type 2 lab below walks into.

```sql
BEGIN;
-- any statements here either all commit together, or all roll back together
UPDATE ...;
INSERT ...;
COMMIT;   -- or ROLLBACK; to undo everything since BEGIN
```

> 📌 **Remember:** without a transaction, a script that runs an `UPDATE` followed by an `INSERT` can fail after the `UPDATE` completes but before the `INSERT` runs - leaving the table in a half-changed state that is worse than either the old or new version. Wrapping both statements in `BEGIN` / `COMMIT` guarantees that never happens.

## Troubleshooting Scenario - Find and Fix the Broken Query

A teammate wrote this query to find Hotstar customers who watched more than 10 hours of content last month, but it is returning zero rows even though the underlying data clearly has qualifying customers.

```sql
SELECT customer_id, SUM(watch_minutes) AS total_minutes
FROM viewing_sessions
WHERE watch_minutes > 600
GROUP BY customer_id;
```

> 💡 **Practice:** before reading further, look at this query and identify the bug yourself. Think about what `WHERE watch_minutes > 600` actually filters, row by row, versus what the query is supposed to be measuring.

The bug: `WHERE` filters individual session rows before any grouping happens, so this query only keeps sessions where a *single viewing session* exceeded 600 minutes - not customers whose *total* watch time across all sessions exceeded 600 minutes. The aggregate condition belongs in `HAVING`, applied after `SUM()` has run per customer.

```sql
-- Fixed - the aggregate condition moves to HAVING, after grouping
SELECT customer_id, SUM(watch_minutes) AS total_minutes
FROM viewing_sessions
GROUP BY customer_id
HAVING SUM(watch_minutes) > 600;
```

## Hands-On Lab

This module's practice has already moved through increasing levels of challenge - basic filtering and NULL handling, then CASE WHEN and JOINs, then window functions and CTEs, then the troubleshooting scenario above. The lab below is the final, integrated level: a full project pulling every skill in this module into one connected exercise.

1. Write SQL against a sample e-commerce database to find the top 10 restaurants on Swiggy by total revenue in the last 30 days. Use a CTE to compute per-restaurant revenue first, then a second CTE or final `SELECT` to rank and limit the results.

```bash
psql -d swiggy_sample -c "\i top_restaurants.sql"
```
Expected output:
```text
 restaurant_id | restaurant_name    | total_revenue
---------------+---------------------+---------------
 RST4471       | Truffles            |     284500.00
 RST1182       | Meghana Foods       |     261900.00
 ...
(10 rows)
```

2. Write a window function query that shows, for each customer, their current order amount and their previous order amount using `LAG()`, and calculates the percentage change between the two orders. Handle the first order for each customer, where `LAG()` returns NULL, using `COALESCE` so the percentage change reads as `NULL` rather than crashing on a divide against a missing value.

```bash
psql -d swiggy_sample -c "\i order_amount_change.sql"
```
Expected output:
```text
 customer_id | order_date | amount | previous_amount | pct_change
-------------+------------+--------+------------------+------------
 CUST0091    | 2026-07-02 | 450.00 |             NULL |       NULL
 CUST0091    | 2026-07-15 | 620.00 |            450.00|      37.78
(2 rows)
```

3. Write a SQL data quality check script that returns one summary row covering: count of orders where `amount` is NULL or negative, count of duplicate `order_id` values, and count of orders where `created_at` is in the future.

```bash
psql -d swiggy_sample -c "\i data_quality_check.sql"
```
Expected output:
```text
 null_or_negative_amount | duplicate_order_ids | future_dated_orders
--------------------------+----------------------+----------------------
                        3 |                    1 |                    0
(1 row)
```

4. 🟡 **Intermediate / Must Know for Data Engineering.** Write the SQL to implement SCD Type 2 for a `customer_dim` table. Given a new batch of customer records in a `customer_staging` table, identify which records actually changed, expire the old record by setting `valid_to = CURRENT_DATE` and `is_current = FALSE`, and insert the new version with `valid_from = CURRENT_DATE` and `is_current = TRUE`.

> **Note:** this is a simplified, PostgreSQL-flavoured SCD Type 2 implementation meant to teach the core pattern clearly: detect a real change, expire the old version, insert the new one. A production implementation would wrap both steps in a single transaction so they either both succeed or both fail together, compare every tracked column rather than just one, and use a more robust change-detection key (such as a hash of all tracked columns) instead of a direct equality check column by column.

```sql
-- Wrapping both steps in a transaction - either both statements apply, or neither does
BEGIN;

-- Step 1: expire only the customer_dim rows where a tracked column actually changed
-- IS DISTINCT FROM behaves like != but also correctly handles NULL comparisons
UPDATE customer_dim AS d
SET valid_to = CURRENT_DATE, is_current = FALSE
FROM customer_staging AS s
WHERE d.customer_id = s.customer_id
  AND d.is_current = TRUE
  AND d.city IS DISTINCT FROM s.city;

-- Step 2: insert a new current version only for customers whose old row
-- was just expired in Step 1 above - unchanged customers are correctly skipped
INSERT INTO customer_dim (customer_id, city, valid_from, valid_to, is_current)
SELECT s.customer_id, s.city, CURRENT_DATE, NULL, TRUE
FROM customer_staging AS s
JOIN customer_dim AS d
    ON s.customer_id = d.customer_id
    AND d.valid_to = CURRENT_DATE
    AND d.is_current = FALSE;

COMMIT;
```
```bash
psql -d swiggy_sample -f scd_type2_update.sql
psql -d swiggy_sample -c "SELECT * FROM customer_dim WHERE customer_id = 'CUST0091' ORDER BY valid_from;"
```
Expected output:
```text
 customer_id | city      | valid_from | valid_to   | is_current
-------------+-----------+------------+------------+------------
 CUST0091    | Mumbai    | 2025-01-10 | 2026-08-15 | f
 CUST0091    | Bengaluru | 2026-08-15 | NULL       | t
(2 rows)
```

> **Note:** running Step 1 before Step 2 matters - Step 2's join deliberately looks for rows that were just expired today (`valid_to = CURRENT_DATE AND is_current = FALSE`), so it only inserts a new version for customers whose old row was actually closed out in this same run. A customer whose city did not change never gets touched by Step 1, so Step 2's join finds nothing for them and correctly leaves their single current row alone. `BEGIN` / `COMMIT` ensures that if Step 2 somehow fails, Step 1's expiry does not get left in place on its own.

## Quick Reference

| Task | Syntax Pattern |
|:---|:---|
| Remove duplicate rows | `SELECT DISTINCT col FROM table` |
| Match against a list | `WHERE col IN (val1, val2)` |
| Match an inclusive range | `WHERE col BETWEEN low AND high` |
| Pattern match text | `WHERE col ILIKE '%text%'` |
| Convert a type | `CAST(col AS type)` |
| Count rows vs non-null values | `COUNT(*)` vs `COUNT(col)` vs `COUNT(DISTINCT col)` |
| Group multiple statements atomically | `BEGIN; ...; COMMIT;` |
| Define a new table | `CREATE TABLE name (col TYPE constraint, ...)` |
| Enforce a relationship | `FOREIGN KEY (col) REFERENCES other(col)` |
| Conditional column value | `CASE WHEN cond THEN val ELSE default END` |
| Combine result sets, dedupe | `query1 UNION query2` |
| Combine result sets, keep all | `query1 UNION ALL query2` |
| Round a timestamp down | `DATE_TRUNC('month', col)` |
| Filter rows before grouping | `WHERE condition` |
| Filter groups after aggregation | `GROUP BY col HAVING agg(col) > n` |
| Number rows within a group | `ROW_NUMBER() OVER (PARTITION BY col ORDER BY col2)` |
| Rank with ties, no skip | `DENSE_RANK() OVER (...)` |
| Previous / next row value | `LAG(col) OVER (...)` / `LEAD(col) OVER (...)` |
| Running total | `SUM(col) OVER (ORDER BY col2)` |
| Named query step | `WITH name AS (SELECT ...) SELECT ... FROM name` |
| Safe NULL default | `COALESCE(col, 'default')` |
| Safe divide-by-zero guard | `col1 / NULLIF(col2, 0)` |
| Keep only matched rows | `INNER JOIN table ON a.id = b.id` |
| Keep all left rows | `LEFT JOIN table ON a.id = b.id` |
| See the query plan | `EXPLAIN ANALYZE SELECT ...` |
| Find duplicate keys | `GROUP BY key HAVING COUNT(*) > 1` |

## Common Mistakes

Using `WHERE` to filter on an aggregate result instead of `HAVING` causes a syntax error every time, because `WHERE` runs before `GROUP BY` has produced anything to filter - any condition built from `COUNT()`, `SUM()`, `AVG()`, or another aggregate function belongs in `HAVING`.

Writing a JOIN without first deciding whether you want every row from one side (`LEFT JOIN`) or only matching rows from both (`INNER JOIN`) produces results that look plausible but silently drop or duplicate rows - always compare the row count before and after a join against what you expect.

Selecting every column with `SELECT *` in a query that runs against a large table can prevent the query planner from using the fastest index-only scan, and it means the query's output silently reshapes itself the moment someone adds or removes a column from the source table - name the columns you actually need.

Nesting subqueries three or four levels deep instead of using CTEs produces SQL that is technically correct but nearly impossible for a teammate, or for you in six months, to read and debug - prefer a CTE for any query with more than one logical transformation step.

Forgetting that window functions are evaluated after `WHERE` and `GROUP BY` means you cannot filter directly on a window function's result inside the same query's `WHERE` clause - wrap the windowed query in a CTE or subquery and filter in the outer layer instead.

Testing for missing values with `= NULL` instead of `IS NULL` returns zero rows every time, because NULL never equals anything under SQL's three-valued logic, not even another NULL - always use `IS NULL` or `IS NOT NULL`.

Advancing an SCD Type 2 update without checking whether the changed column actually changed causes every row to be needlessly expired and reinserted on every single run, destroying the historical record you were trying to preserve - always compare old and new values explicitly before expiring a row.

