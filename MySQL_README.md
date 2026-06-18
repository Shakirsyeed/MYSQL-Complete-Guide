# MySQL for Data Analysts — Complete Guide

A complete, practical reference covering MySQL for data analysis, along with **70 interview questions and answers** (beginner to advanced).

---

## Table of Contents

1. [Introduction](#introduction)
2. [MySQL Basics & Database Structure](#mysql-basics--database-structure)
3. [Data Types](#data-types)
4. [DDL — Creating & Modifying Tables](#ddl--creating--modifying-tables)
5. [DML — Inserting, Updating, Deleting Data](#dml--inserting-updating-deleting-data)
6. [SELECT Queries & Filtering](#select-queries--filtering)
7. [Sorting, Limiting & Pagination](#sorting-limiting--pagination)
8. [Aggregate Functions & GROUP BY](#aggregate-functions--group-by)
9. [JOINs](#joins)
10. [Subqueries](#subqueries)
11. [Set Operations (UNION, INTERSECT, EXCEPT)](#set-operations-union-intersect-except)
12. [Window Functions](#window-functions)
13. [String, Date & Numeric Functions](#string-date--numeric-functions)
14. [CASE Statements](#case-statements)
15. [Views](#views)
16. [Indexes & Query Performance](#indexes--query-performance)
17. [Keys & Constraints](#keys--constraints)
18. [Normalization](#normalization)
19. [Transactions & ACID](#transactions--acid)
20. [Stored Procedures, Functions & Triggers](#stored-procedures-functions--triggers)
21. [Common Table Expressions (CTEs)](#common-table-expressions-ctes)
22. [User Management & Permissions](#user-management--permissions)
23. [Best Practices for Data Analysts](#best-practices-for-data-analysts)
24. [70 Interview Questions & Answers](#70-interview-questions--answers)
25. [Practical Scenario-Based SQL Questions](#practical-scenario-based-sql-questions)

---

## Introduction

MySQL is one of the most widely used relational database management systems (RDBMS) in the world, and SQL is the standard language analysts use to query, transform, and aggregate data stored in tables. This guide covers everything from basic syntax to advanced concepts like window functions and CTEs, followed by extensive interview preparation material.

---

## MySQL Basics & Database Structure

- **Database**: A container that holds related tables.
- **Table**: A structured collection of rows (records) and columns (fields/attributes).
- **Schema**: In MySQL, "schema" is effectively synonymous with "database."
- **Row/Record**: A single entry in a table.
- **Column/Field**: A single attribute shared by all rows.

```sql
SHOW DATABASES;
USE company_db;
SHOW TABLES;
DESCRIBE employees;
```

---

## Data Types

| Category | Types | Notes |
|---|---|---|
| Numeric | `INT`, `BIGINT`, `DECIMAL(p,s)`, `FLOAT`, `DOUBLE` | Use `DECIMAL` for money to avoid floating-point rounding errors |
| String | `CHAR(n)`, `VARCHAR(n)`, `TEXT` | `CHAR` is fixed length, `VARCHAR` is variable length |
| Date/Time | `DATE`, `DATETIME`, `TIMESTAMP`, `TIME`, `YEAR` | `TIMESTAMP` auto-converts to UTC; `DATETIME` does not |
| Boolean | `BOOLEAN` (stored as `TINYINT(1)`) | TRUE = 1, FALSE = 0 |
| Other | `ENUM`, `JSON`, `BLOB` | `ENUM` restricts to a fixed list of values |

---

## DDL — Creating & Modifying Tables

```sql
CREATE TABLE employees (
    emp_id      INT PRIMARY KEY AUTO_INCREMENT,
    first_name  VARCHAR(50) NOT NULL,
    last_name   VARCHAR(50) NOT NULL,
    department  VARCHAR(50),
    salary      DECIMAL(10,2),
    hire_date   DATE,
    manager_id  INT,
    FOREIGN KEY (manager_id) REFERENCES employees(emp_id)
);

ALTER TABLE employees ADD COLUMN email VARCHAR(100);
ALTER TABLE employees MODIFY COLUMN salary DECIMAL(12,2);
ALTER TABLE employees DROP COLUMN email;
RENAME TABLE employees TO staff;
DROP TABLE staff;
TRUNCATE TABLE employees;   -- removes all rows, resets AUTO_INCREMENT, faster than DELETE
```

---

## DML — Inserting, Updating, Deleting Data

```sql
INSERT INTO employees (first_name, last_name, department, salary, hire_date)
VALUES ('Ali', 'Khan', 'Sales', 65000, '2023-05-10');

UPDATE employees SET salary = salary * 1.10 WHERE department = 'Sales';

DELETE FROM employees WHERE emp_id = 105;
```

---

## SELECT Queries & Filtering

```sql
SELECT first_name, salary FROM employees;
SELECT * FROM employees WHERE department = 'Sales' AND salary > 50000;
SELECT * FROM employees WHERE department IN ('Sales','Marketing');
SELECT * FROM employees WHERE hire_date BETWEEN '2022-01-01' AND '2023-12-31';
SELECT * FROM employees WHERE first_name LIKE 'A%';     -- starts with A
SELECT * FROM employees WHERE manager_id IS NULL;
SELECT DISTINCT department FROM employees;
```

**Wildcards in LIKE**: `%` matches any number of characters, `_` matches exactly one character.

---

## Sorting, Limiting & Pagination

```sql
SELECT * FROM employees ORDER BY salary DESC;
SELECT * FROM employees ORDER BY department ASC, salary DESC;
SELECT * FROM employees LIMIT 10;
SELECT * FROM employees LIMIT 10 OFFSET 20;   -- pagination: skip 20, take next 10
```

---

## Aggregate Functions & GROUP BY

```sql
SELECT COUNT(*) FROM employees;
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department;

SELECT department, COUNT(*) AS headcount
FROM employees
GROUP BY department
HAVING COUNT(*) > 5;
```

**Key distinction**: `WHERE` filters rows *before* grouping; `HAVING` filters groups *after* aggregation.

Other aggregates: `SUM()`, `MIN()`, `MAX()`, `COUNT(DISTINCT column)`.

---

## JOINs

```sql
-- INNER JOIN: only matching rows from both tables
SELECT e.first_name, d.department_name
FROM employees e
INNER JOIN departments d ON e.dept_id = d.dept_id;

-- LEFT JOIN: all rows from left table, matched rows from right (NULL if no match)
SELECT e.first_name, d.department_name
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.dept_id;

-- RIGHT JOIN: all rows from right table, matched rows from left
SELECT e.first_name, d.department_name
FROM employees e
RIGHT JOIN departments d ON e.dept_id = d.dept_id;

-- SELF JOIN: joining a table to itself (e.g., employees and their managers)
SELECT e.first_name AS employee, m.first_name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.emp_id;

-- CROSS JOIN: cartesian product of both tables (every row paired with every row)
SELECT * FROM sizes CROSS JOIN colors;
```

> MySQL doesn't have a native `FULL OUTER JOIN`; it's typically simulated using `LEFT JOIN ... UNION ... RIGHT JOIN`.

---

## Subqueries

```sql
-- Scalar subquery
SELECT first_name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

-- Subquery with IN
SELECT * FROM employees
WHERE dept_id IN (SELECT dept_id FROM departments WHERE location = 'Lahore');

-- Correlated subquery (re-evaluated per outer row)
SELECT e.first_name, e.salary
FROM employees e
WHERE e.salary > (
    SELECT AVG(salary) FROM employees e2 WHERE e2.department = e.department
);

-- Subquery in FROM (derived table)
SELECT dept_id, max_salary
FROM (SELECT dept_id, MAX(salary) AS max_salary FROM employees GROUP BY dept_id) AS t;
```

---

## Set Operations (UNION, INTERSECT, EXCEPT)

```sql
SELECT city FROM customers
UNION
SELECT city FROM suppliers;          -- combines results, removes duplicates

SELECT city FROM customers
UNION ALL
SELECT city FROM suppliers;          -- keeps duplicates, faster than UNION

-- MySQL 8.0.31+ supports INTERSECT and EXCEPT directly:
SELECT city FROM customers INTERSECT SELECT city FROM suppliers;
SELECT city FROM customers EXCEPT SELECT city FROM suppliers;
```

> `UNION` requires both queries to return the same number of columns with compatible data types.

---

## Window Functions

Window functions perform calculations across a set of rows related to the current row, without collapsing them into a single output row (unlike `GROUP BY`).

```sql
SELECT first_name, department, salary,
       RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS dept_rank
FROM employees;

SELECT first_name, salary,
       SUM(salary) OVER (ORDER BY hire_date) AS running_total
FROM employees;

SELECT first_name, department, salary,
       LAG(salary) OVER (PARTITION BY department ORDER BY hire_date) AS prev_salary,
       LEAD(salary) OVER (PARTITION BY department ORDER BY hire_date) AS next_salary
FROM employees;
```

| Function | Purpose |
|---|---|
| `ROW_NUMBER()` | Unique sequential number per row in the partition |
| `RANK()` | Rank with gaps for ties (1,2,2,4) |
| `DENSE_RANK()` | Rank without gaps for ties (1,2,2,3) |
| `NTILE(n)` | Divides rows into n equal buckets |
| `LAG()` / `LEAD()` | Access prior/next row's value |
| `SUM()/AVG()/COUNT() OVER()` | Running or partitioned aggregates |

---

## String, Date & Numeric Functions

```sql
-- String
SELECT CONCAT(first_name, ' ', last_name) AS full_name FROM employees;
SELECT UPPER(first_name), LOWER(last_name) FROM employees;
SELECT LENGTH(first_name) FROM employees;
SELECT SUBSTRING(first_name, 1, 3) FROM employees;
SELECT TRIM(first_name) FROM employees;
SELECT REPLACE(first_name, 'a', 'A') FROM employees;

-- Date
SELECT NOW(), CURDATE(), CURTIME();
SELECT DATEDIFF('2026-06-17', hire_date) FROM employees;
SELECT DATE_ADD(hire_date, INTERVAL 1 YEAR) FROM employees;
SELECT DATE_FORMAT(hire_date, '%Y-%m') AS hire_month FROM employees;
SELECT YEAR(hire_date), MONTH(hire_date) FROM employees;

-- Numeric
SELECT ROUND(salary, 0), CEIL(salary), FLOOR(salary) FROM employees;
SELECT ABS(-15), MOD(10,3), POWER(2,3);
```

---

## CASE Statements

```sql
SELECT first_name, salary,
  CASE
    WHEN salary >= 100000 THEN 'High'
    WHEN salary >= 50000 THEN 'Medium'
    ELSE 'Low'
  END AS salary_band
FROM employees;
```

---

## Views

A view is a saved, reusable virtual table based on a query — useful for simplifying complex joins or restricting access to specific columns.

```sql
CREATE VIEW high_earners AS
SELECT first_name, department, salary
FROM employees
WHERE salary > 80000;

SELECT * FROM high_earners;
DROP VIEW high_earners;
```

A view does not store data physically (unless it's a materialized view, which MySQL doesn't support natively) — it re-runs the underlying query each time it's referenced.

---

## Indexes & Query Performance

- An **index** is a data structure (typically a B-Tree) that speeds up row lookups, similar to a book's index, at the cost of slightly slower writes and extra storage.
- Primary keys and unique constraints are automatically indexed.

```sql
CREATE INDEX idx_department ON employees(department);
CREATE UNIQUE INDEX idx_email ON employees(email);
DROP INDEX idx_department ON employees;
EXPLAIN SELECT * FROM employees WHERE department = 'Sales';  -- shows query execution plan
```

- **Composite index**: An index on multiple columns; most effective when queries filter on the leftmost column(s) first.
- Avoid over-indexing — every index slows down `INSERT`/`UPDATE`/`DELETE` because the index must also be maintained.

---

## Keys & Constraints

| Constraint | Purpose |
|---|---|
| `PRIMARY KEY` | Uniquely identifies each row; cannot be NULL |
| `FOREIGN KEY` | Enforces a link to a primary key in another table (referential integrity) |
| `UNIQUE` | Ensures all values in a column are distinct (NULLs allowed, unlike PK) |
| `NOT NULL` | Column must always have a value |
| `CHECK` | Restricts values based on a condition (e.g., `CHECK (salary > 0)`) |
| `DEFAULT` | Supplies a default value when none is provided |

---

## Normalization

Normalization organizes tables to reduce data redundancy and improve integrity:

- **1NF**: Each column holds atomic (indivisible) values; no repeating groups.
- **2NF**: Must be in 1NF, and every non-key column depends on the *whole* primary key (relevant for composite keys).
- **3NF**: Must be in 2NF, and no non-key column depends on another non-key column (eliminates transitive dependency).
- **Denormalization**: Deliberately introducing some redundancy (e.g., for reporting tables) to improve read performance, trading off storage and update complexity.

---

## Transactions & ACID

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 500 WHERE account_id = 1;
UPDATE accounts SET balance = balance + 500 WHERE account_id = 2;
COMMIT;        -- or ROLLBACK; to undo if something goes wrong
```

**ACID properties**:
- **Atomicity**: All statements in a transaction succeed together, or none do.
- **Consistency**: The database moves from one valid state to another, respecting all constraints.
- **Isolation**: Concurrent transactions don't interfere with each other's intermediate state.
- **Durability**: Once committed, changes survive even a system crash.

---

## Stored Procedures, Functions & Triggers

```sql
-- Stored Procedure
DELIMITER //
CREATE PROCEDURE GetEmployeesByDept(IN dept_name VARCHAR(50))
BEGIN
    SELECT * FROM employees WHERE department = dept_name;
END //
DELIMITER ;

CALL GetEmployeesByDept('Sales');

-- Function
DELIMITER //
CREATE FUNCTION GetAnnualSalary(monthly DECIMAL(10,2)) RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
    RETURN monthly * 12;
END //
DELIMITER ;

-- Trigger
CREATE TRIGGER before_salary_update
BEFORE UPDATE ON employees
FOR EACH ROW
BEGIN
    IF NEW.salary < 0 THEN
        SET NEW.salary = OLD.salary;
    END IF;
END;
```

---

## Common Table Expressions (CTEs)

A CTE (`WITH` clause) creates a temporary, named result set that improves readability for complex or multi-step queries, and can reference itself for recursive logic.

```sql
WITH dept_avg AS (
    SELECT department, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department
)
SELECT e.first_name, e.salary, d.avg_salary
FROM employees e
JOIN dept_avg d ON e.department = d.department
WHERE e.salary > d.avg_salary;

-- Recursive CTE example: organizational hierarchy
WITH RECURSIVE org_chart AS (
    SELECT emp_id, first_name, manager_id, 1 AS level
    FROM employees WHERE manager_id IS NULL
    UNION ALL
    SELECT e.emp_id, e.first_name, e.manager_id, oc.level + 1
    FROM employees e
    JOIN org_chart oc ON e.manager_id = oc.emp_id
)
SELECT * FROM org_chart;
```

---

## User Management & Permissions

```sql
CREATE USER 'analyst'@'localhost' IDENTIFIED BY 'StrongPassword123';
GRANT SELECT ON company_db.* TO 'analyst'@'localhost';
REVOKE SELECT ON company_db.* FROM 'analyst'@'localhost';
SHOW GRANTS FOR 'analyst'@'localhost';
DROP USER 'analyst'@'localhost';
```

---

## Best Practices for Data Analysts

- Always filter with `WHERE` before joining large tables when possible to reduce rows early.
- Use `EXPLAIN` to check whether a query is using indexes effectively before optimizing further.
- Prefer `JOIN` over correlated subqueries when performance matters on large datasets.
- Use `LIMIT` while exploring/testing a query on a large table to avoid pulling millions of rows accidentally.
- Be explicit about column names in `SELECT` (avoid `SELECT *`) in production queries/reports.
- Use `DECIMAL` instead of `FLOAT`/`DOUBLE` for any financial calculations.
- Always test `DELETE`/`UPDATE` statements with a `SELECT` using the same `WHERE` clause first to confirm which rows will be affected.
- Index columns that are frequently used in `WHERE`, `JOIN`, and `ORDER BY` clauses.

---

## 70 Interview Questions & Answers

### Basics (Q1–Q15)

**1. What is the difference between SQL and MySQL?**
SQL is a standard language used to interact with relational databases. MySQL is a specific RDBMS software that implements and extends SQL with its own engine and features.

**2. What is the difference between DDL, DML, and DCL?**
DDL (Data Definition Language) defines structure — `CREATE`, `ALTER`, `DROP`. DML (Data Manipulation Language) manages data — `INSERT`, `UPDATE`, `DELETE`. DCL (Data Control Language) manages permissions — `GRANT`, `REVOKE`.

**3. What is a Primary Key?**
A column (or set of columns) that uniquely identifies each row in a table. It cannot contain NULL values and a table can have only one primary key.

**4. What is a Foreign Key?**
A column that references the primary key of another table, enforcing referential integrity between the two tables.

**5. What is the difference between CHAR and VARCHAR?**
`CHAR(n)` always stores exactly n characters, padding with spaces if shorter, so it's faster for fixed-length data. `VARCHAR(n)` stores only as many characters as needed (up to n), saving space for variable-length text.

**6. What is the difference between DELETE, TRUNCATE, and DROP?**
`DELETE` removes specific rows (with optional `WHERE`) and can be rolled back inside a transaction. `TRUNCATE` removes all rows at once, resets auto-increment, and is faster, but generally can't be rolled back and can't use `WHERE`. `DROP` removes the entire table structure along with its data.

**7. What is a NULL value?**
NULL represents the absence of a value — it is not the same as zero or an empty string, and comparisons with `=` won't work; `IS NULL` / `IS NOT NULL` must be used instead.

**8. What is the difference between UNIQUE and PRIMARY KEY constraints?**
Both enforce uniqueness, but a table can have only one PRIMARY KEY while it can have multiple UNIQUE constraints, and a UNIQUE column can accept one NULL value (in MySQL, multiple NULLs are actually allowed since NULLs aren't considered equal to each other) whereas a PRIMARY KEY cannot accept NULL at all.

**9. What does AUTO_INCREMENT do?**
Automatically generates a unique, incrementing number for a column (commonly the primary key) every time a new row is inserted, without the value needing to be specified manually.

**10. What is the difference between WHERE and HAVING?**
`WHERE` filters individual rows before any grouping/aggregation occurs. `HAVING` filters groups after `GROUP BY` has aggregated the data, and can reference aggregate functions like `COUNT()` or `SUM()`.

**11. What does the LIKE operator do, and what do % and _ mean?**
`LIKE` performs pattern matching in string comparisons. `%` matches zero or more characters; `_` matches exactly one character.

**12. What is the difference between IN and BETWEEN?**
`IN` checks whether a value matches any value in a given list. `BETWEEN` checks whether a value falls within an inclusive range.

**13. What is a composite key?**
A primary key made up of two or more columns combined, used when no single column can uniquely identify a row on its own.

**14. What's the difference between a clustered and non-clustered index, conceptually (as in InnoDB)?**
A clustered index determines the physical order in which rows are stored on disk (in InnoDB, the primary key acts as the clustered index). A non-clustered (secondary) index stores a separate structure that points back to the primary key, rather than reordering the actual table data.

**15. What is the default storage engine in MySQL, and why does it matter?**
InnoDB is the default engine; it matters because it supports transactions, foreign keys, and row-level locking, unlike the older MyISAM engine which lacks transaction support.

### Intermediate (Q16–Q40)

**16. What is the difference between INNER JOIN and LEFT JOIN?**
`INNER JOIN` returns only rows that have matching values in both tables. `LEFT JOIN` returns all rows from the left table plus matching rows from the right table, filling in NULLs where there's no match.

**17. How do you find duplicate rows in a table?**
```sql
SELECT email, COUNT(*) 
FROM customers 
GROUP BY email 
HAVING COUNT(*) > 1;
```

**18. How do you delete duplicate rows while keeping one copy?**
```sql
DELETE c1 FROM customers c1
JOIN customers c2 
  ON c1.email = c2.email AND c1.id > c2.id;
```

**19. What is a self join and when would you use it?**
A self join joins a table to itself, typically using table aliases, used for hierarchical or comparative data within the same table — e.g., comparing each employee to their manager, both stored in the same `employees` table.

**20. What is the difference between UNION and UNION ALL?**
`UNION` combines result sets and removes duplicate rows (requires an internal sort/dedup, so it's slower). `UNION ALL` combines result sets and keeps all rows including duplicates, making it faster.

**21. What is a correlated subquery?**
A subquery that references a column from the outer query, so it's re-evaluated once for every row processed by the outer query, unlike a regular subquery which runs only once.

**22. What is the difference between a view and a table?**
A table physically stores data. A view is a stored query definition that produces a virtual result set on demand and does not store data itself (it always reflects the live underlying tables).

**23. What is the purpose of the EXPLAIN keyword?**
It shows the execution plan MySQL will use for a query — which indexes (if any) are used, the join order, and estimated rows scanned — helping diagnose slow queries.

**24. What is index cardinality and why does it matter?**
Cardinality refers to the number of distinct values in an indexed column. Higher cardinality (e.g., an email column) generally makes an index more useful/selective than low cardinality (e.g., a gender column with only two values).

**25. What is the difference between a scalar function and an aggregate function?**
A scalar function (e.g., `UPPER()`, `ROUND()`) operates on and returns a value for each individual row. An aggregate function (e.g., `SUM()`, `AVG()`) operates across multiple rows and returns a single summarized value.

**26. How would you find the second-highest salary in a table?**
```sql
SELECT MAX(salary) FROM employees 
WHERE salary < (SELECT MAX(salary) FROM employees);
```
Or using window functions:
```sql
SELECT salary FROM (
  SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
  FROM employees
) t WHERE rnk = 2;
```

**27. What is the difference between RANK(), DENSE_RANK(), and ROW_NUMBER()?**
`ROW_NUMBER()` assigns a unique sequential number to every row regardless of ties. `RANK()` assigns the same rank to tied values but leaves gaps afterward (1,2,2,4). `DENSE_RANK()` assigns the same rank to ties without leaving gaps (1,2,2,3).

**28. What does the COALESCE function do?**
Returns the first non-NULL value from a list of expressions — commonly used to substitute a default value when a column might be NULL, e.g. `COALESCE(phone, 'Not Provided')`.

**29. What is a CTE and why use one instead of a subquery?**
A Common Table Expression (`WITH` clause) defines a temporary named result set that can make complex, multi-step queries much more readable than deeply nested subqueries, and can also be referenced multiple times in the same query or used recursively.

**30. What is database normalization and why is it important?**
The process of structuring tables to minimize data redundancy and prevent inconsistencies (e.g., the same customer address stored differently in multiple rows), organized through normal forms (1NF, 2NF, 3NF).

**31. What is denormalization and when would you use it?**
Intentionally combining normalized tables or duplicating data to reduce the number of joins needed, typically done to improve read/query performance in reporting or analytics systems where write speed is less critical.

**32. What does the GROUP_CONCAT function do?**
Combines values from multiple rows within a group into a single concatenated string, e.g. `GROUP_CONCAT(product_name SEPARATOR ', ')`.

**33. What is the difference between a temporary table and a CTE?**
A temporary table (`CREATE TEMPORARY TABLE`) physically stores data for the duration of a session and can be indexed and reused across multiple queries. A CTE exists only for the duration of a single query and isn't materialized as a persistent object.

**34. How do you get the current date and time in MySQL?**
`NOW()` returns the current date and time; `CURDATE()` returns just the date; `CURTIME()` returns just the time.

**35. What is the difference between DATETIME and TIMESTAMP?**
`DATETIME` stores the date/time exactly as entered, with no time zone conversion. `TIMESTAMP` stores values in UTC internally and converts to the session's time zone when displayed, and has a smaller range (1970–2038).

**36. What is referential integrity?**
A rule ensuring that a foreign key value in a table always corresponds to an existing primary key value in the referenced table, preventing "orphaned" records.

**37. What happens if you try to insert a row that violates a foreign key constraint?**
MySQL rejects the insert/update and raises an error, unless the constraint is configured to allow it (e.g., `ON DELETE SET NULL`).

**38. What is the difference between ON DELETE CASCADE and ON DELETE SET NULL?**
`ON DELETE CASCADE` automatically deletes the related rows in the child table when the parent row is deleted. `ON DELETE SET NULL` instead sets the foreign key column in the child rows to NULL rather than deleting them.

**39. What is a composite index and how does column order affect it?**
An index built on multiple columns together. MySQL can only use the index efficiently if the query filters on the leftmost column(s) of the index first — filtering only on a later column in the composite index without the earlier ones usually won't use the index.

**40. What is the difference between a function and a stored procedure in MySQL?**
A function must return a single value and can be used directly inside a `SELECT` statement. A stored procedure may or may not return a value, can return multiple result sets, and is invoked with `CALL` rather than embedded in an expression.

### Advanced (Q41–Q60)

**41. Explain ACID properties in the context of a database transaction.**
Atomicity ensures all operations in a transaction succeed or fail together; Consistency ensures the database remains in a valid state before and after; Isolation ensures concurrent transactions don't see each other's uncommitted changes; Durability ensures committed changes persist even after a crash.

**42. What are the different transaction isolation levels in MySQL?**
`READ UNCOMMITTED`, `READ COMMITTED`, `REPEATABLE READ` (MySQL's default), and `SERIALIZABLE` — each offering a different tradeoff between consistency guarantees and concurrency performance.

**43. What is a dirty read?**
When a transaction reads data that has been modified by another transaction but not yet committed — if that other transaction rolls back, the first transaction acted on data that never actually existed.

**44. What is a deadlock and how can it be resolved?**
A deadlock occurs when two transactions each hold a lock the other needs, so neither can proceed. MySQL's InnoDB engine automatically detects deadlocks and rolls back one of the transactions; application code should be written to retry the rolled-back transaction.

**45. What is the difference between optimistic and pessimistic locking?**
Pessimistic locking locks a row immediately when it's read for update, preventing other transactions from touching it until release. Optimistic locking allows reads without locking, but checks (often via a version number) at update time whether the data changed since it was read, failing the update if a conflict occurred.

**46. How would you optimize a slow SELECT query?**
Check the execution plan with `EXPLAIN`, ensure relevant columns used in `WHERE`/`JOIN`/`ORDER BY` are indexed, avoid `SELECT *`, avoid functions wrapped around indexed columns in `WHERE` clauses (which can prevent index use), reduce unnecessary joins, and consider rewriting correlated subqueries as joins.

**47. What is a covering index?**
An index that contains all the columns needed to satisfy a query, allowing MySQL to retrieve the result entirely from the index without having to read the actual table rows.

**48. What is the N+1 query problem and how is it typically addressed in a reporting context?**
It happens when an application runs one query to get a list of records, then runs an additional query per record to fetch related data, resulting in many small repeated queries. It's typically resolved by using a single `JOIN` (or batched `IN` clause) instead of looping queries.

**49. How would you find employees who earn more than their direct manager?**
```sql
SELECT e.first_name AS employee, e.salary, m.salary AS manager_salary
FROM employees e
JOIN employees m ON e.manager_id = m.emp_id
WHERE e.salary > m.salary;
```

**50. How would you calculate a running total / cumulative sum?**
```sql
SELECT order_date, amount,
       SUM(amount) OVER (ORDER BY order_date) AS running_total
FROM orders;
```

**51. How would you find the top 3 highest-paid employees in each department?**
```sql
SELECT * FROM (
  SELECT first_name, department, salary,
         RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS rnk
  FROM employees
) t WHERE rnk <= 3;
```

**52. What is a recursive CTE, and what's a typical use case?**
A CTE that references itself to process hierarchical or graph-like data, such as an organizational chart, a bill-of-materials structure, or category trees with parent-child relationships.

**53. What does the EXPLAIN ANALYZE statement add over plain EXPLAIN (MySQL 8.0.18+)?**
`EXPLAIN` shows the *estimated* query plan without executing the query. `EXPLAIN ANALYZE` actually executes the query and reports real timing and row-count statistics for each step, giving a more accurate performance picture.

**54. What is partition pruning?**
When a table is partitioned (e.g., by date range), the query optimizer can skip scanning entire partitions that can't possibly contain matching rows, based on the query's `WHERE` clause, significantly speeding up queries on very large tables.

**55. What is the difference between a materialized view and a regular view?**
A regular view re-runs its underlying query every time it's accessed, always reflecting live data. A materialized view stores the computed result physically and must be refreshed periodically — MySQL does not support materialized views natively, so they're typically simulated using a real table refreshed via a scheduled event or trigger.

**56. How does MySQL handle NULL values in aggregate functions like AVG() and COUNT()?**
Aggregate functions (except `COUNT(*)`) ignore NULL values entirely — `AVG()` divides by the count of non-NULL rows, and `COUNT(column)` counts only non-NULL entries in that column, while `COUNT(*)` counts every row regardless of NULLs.

**57. What is the difference between a hash join and a nested loop join (conceptually)?**
A nested loop join compares every row of one table against every row of the other (efficient with good indexing and smaller tables). A hash join builds an in-memory hash table from one side and probes it with the other side's rows, often more efficient for large unindexed joins (MySQL added hash join support for certain cases in 8.0.18+).

**58. How would you write a query to pivot row-based data into columns (e.g., monthly sales as columns)?**
Using conditional aggregation since MySQL lacks a native `PIVOT` keyword:
```sql
SELECT product,
  SUM(CASE WHEN MONTH(sale_date)=1 THEN amount ELSE 0 END) AS Jan,
  SUM(CASE WHEN MONTH(sale_date)=2 THEN amount ELSE 0 END) AS Feb
FROM sales
GROUP BY product;
```

**59. What is the difference between a transaction's COMMIT and ROLLBACK?**
`COMMIT` permanently saves all changes made during the transaction. `ROLLBACK` undoes all changes made since the transaction began, restoring the previous state.

**60. What is the purpose of the `LIMIT` and `OFFSET` clauses, and what is a performance concern with large OFFSET values?**
They're used for pagination — `LIMIT` caps the number of returned rows, `OFFSET` skips a number of rows first. Large `OFFSET` values are inefficient because MySQL still has to scan and discard all the skipped rows internally; keyset/cursor-based pagination (filtering by the last seen ID/value instead of OFFSET) performs better on large tables.

### Scenario & Behavioral-Style SQL Questions (Q61–Q70)

**61. How would you find customers who placed an order in 2025 but not in 2026?**
```sql
SELECT DISTINCT customer_id FROM orders WHERE YEAR(order_date) = 2025
AND customer_id NOT IN (
  SELECT customer_id FROM orders WHERE YEAR(order_date) = 2026
);
```

**62. How would you calculate month-over-month percentage growth in sales?**
```sql
WITH monthly AS (
  SELECT DATE_FORMAT(order_date, '%Y-%m') AS month, SUM(amount) AS total
  FROM orders GROUP BY month
)
SELECT month, total,
  ROUND((total - LAG(total) OVER (ORDER BY month)) 
        / LAG(total) OVER (ORDER BY month) * 100, 2) AS pct_growth
FROM monthly;
```

**63. How would you identify the most recent order for each customer?**
```sql
SELECT * FROM (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date DESC) AS rn
  FROM orders
) t WHERE rn = 1;
```

**64. Two tables, Orders and Customers, share customer_id. How would you list customers who have never placed an order?**
```sql
SELECT c.customer_id, c.name
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

**65. How would you find the average order value per customer, but only for customers with more than 5 orders?**
```sql
SELECT customer_id, AVG(amount) AS avg_order_value
FROM orders
GROUP BY customer_id
HAVING COUNT(*) > 5;
```

**66. How would you safely test a DELETE statement before actually running it?**
Run the equivalent `SELECT` with the exact same `WHERE` clause first to confirm exactly which rows would be affected, and ideally wrap the actual `DELETE` inside a transaction (`START TRANSACTION ... ROLLBACK/COMMIT`) so it can be undone if the result looks wrong.

**67. How would you merge/insert data only if a record doesn't already exist (upsert)?**
```sql
INSERT INTO products (product_id, name, price)
VALUES (101, 'Widget', 9.99)
ON DUPLICATE KEY UPDATE price = 9.99;
```

**68. A report is running slowly after the underlying table grew to millions of rows. What's your general approach to diagnosing it?**
Run `EXPLAIN` on the slow query to see whether indexes are being used or a full table scan is happening; check whether `WHERE`/`JOIN`/`ORDER BY` columns are indexed; check for functions applied to indexed columns that block index usage; consider whether the query can be rewritten with a CTE/window function instead of correlated subqueries; and consider partitioning or archiving old data if the table has simply outgrown its current design.

**69. How would you find gaps in a sequence of dates (e.g., missing days with no transactions)?**
Generate a complete calendar using a recursive CTE or a reference calendar table, then `LEFT JOIN` it against the transactions table and filter for `NULL` matches:
```sql
WITH RECURSIVE calendar AS (
  SELECT MIN(order_date) AS dt FROM orders
  UNION ALL
  SELECT DATE_ADD(dt, INTERVAL 1 DAY) FROM calendar WHERE dt < (SELECT MAX(order_date) FROM orders)
)
SELECT c.dt FROM calendar c
LEFT JOIN orders o ON c.dt = o.order_date
WHERE o.order_date IS NULL;
```

**70. How would you explain a complex SQL query you wrote to a non-technical stakeholder?**
Break it into the underlying business question first ("this finds customers who bought in Q1 but not Q2"), then walk through the logic step by step in plain language (filter → group → compare) rather than discussing syntax, and where possible show the output as a small sample table so the result is concrete rather than abstract.

---

## Practical Scenario-Based SQL Questions

These extend a few of the scenarios above into fuller mini-case-study form, useful for live coding interview rounds:

**Scenario 1: "Given an Orders table, find the top 5 customers by total spend in the last 12 months."**
```sql
SELECT customer_id, SUM(amount) AS total_spend
FROM orders
WHERE order_date >= DATE_SUB(CURDATE(), INTERVAL 12 MONTH)
GROUP BY customer_id
ORDER BY total_spend DESC
LIMIT 5;
```

**Scenario 2: "Find products that have never been ordered."**
```sql
SELECT p.product_id, p.name
FROM products p
LEFT JOIN order_items oi ON p.product_id = oi.product_id
WHERE oi.product_id IS NULL;
```

**Scenario 3: "Calculate the percentage contribution of each department to total company salary cost."**
```sql
SELECT department,
       SUM(salary) AS dept_total,
       ROUND(SUM(salary) * 100.0 / (SELECT SUM(salary) FROM employees), 2) AS pct_of_total
FROM employees
GROUP BY department;
```

**Scenario 4: "Detect customers whose most recent order was more than 90 days ago (churn risk)."**
```sql
SELECT customer_id, MAX(order_date) AS last_order
FROM orders
GROUP BY customer_id
HAVING MAX(order_date) < DATE_SUB(CURDATE(), INTERVAL 90 DAY);
```

**Scenario 5: "Combine data from a 2025_sales table and a 2026_sales table with identical structure into one report."**
```sql
SELECT * FROM sales_2025
UNION ALL
SELECT * FROM sales_2026;
```

---

*This guide is intended as a study and reference document. Practicing each query hands-on against a real or sample MySQL database will reinforce the concepts far more than reading alone.*
