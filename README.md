**1. Create table:** `CREATE TABLE user (
    columnName datatype constrain
);`

Example: 
```postgresql
    CREATE TABLE users (
       id BIGSERIAL PRIMARY KEY,
       name TEXT,
       email TEXT,
       age INT,
       country TEXT,
       is_active BOOLEAN,
       created_at TIMESTAMPTZ DEFAULT now()
    );
```

**2. Insert data:** `INSERT INTO table_name (column1, column2, column3)
VALUES (value1, value2, value3);`

```postgresql
INSERT INTO users (id, name, email, age, country, is_active, created_at) values (1, 'Ankit', 'ankit@gmail.com', 26, 'India', true, '2026-06-18');

-- Inserting Multiple Rows at Once
INSERT INTO users (id, name, email, age, country, is_active, created_at)
VALUES
    (2, 'Rahul', 'rahul@gmail.com', 31, 'India', true, '2026-06-18'),
    (3, 'John', 'john@gmail.com', 22, 'USA', true, '2026-06-18'),
    (4, 'Maria', 'maria@gmail.com', 29, 'Spain', true, '2026-06-18');

-- Using the RETURNING Clause (Postgres Special)
INSERT INTO users (id, name, email, age, country, is_active, created_at)
VALUES (5, 'Sakib', 'sakib@gmail.com', 31, 'India', true, '2026-06-18')
RETURNING id, email;
```
**Pro-Tip:** If you are inserting values for all columns in the exact order they were defined in the table schema, you can omit the column names.

**3. SELECT** — Your Most Used Weapon
```postgresql
SELECT * FROM users;
```
Never use SELECT * in production code Always select required columns
```postgresql
SELECT id, name, country FROM users;
```

**WHERE (Filtering)**
```postgresql
SELECT name, age
FROM users
WHERE country = 'India';
```
**Evaluation order (IMPORTANT):**
`FROM → WHERE → SELECT`

**Boolean Conditions**
```postgresql
SELECT name FROM users WHERE age >  25 AND is_active = true;
--Postgres shortcut:
SELECT name FROM users WHERE is_active AND age >= 25;
```

**4. NULL (Most Common Bug Source)**

**WRONG:**
`WHERE email = NULL;`

**CORRECT ✅**
`WHERE email IS NULL;`

**Negation:**
`WHERE email IS NOT NULL;`

**Rule:** NULL ≠ NULL (unknown value)

**5. DISTINCT (De-duplication)**

`SELECT DISTINCT country FROM users;`

With multiple columns:

`SELECT DISTINCT country, is_active FROM users;`

**6 INSERT — Creating Data**

```postgresql
INSERT INTO users (name, age, country, is_active)
VALUES ('Ravi', 28, 'India', true);
```
Multiple rows:
```postgresql
INSERT INTO users (name, age, country)
VALUES
('A', 25, 'India'),
('B', 30, 'USA');
```

**7 UPDATE — Modify Carefully**
```postgresql
UPDATE users
SET is_active = false
WHERE id = 2;
```
**Golden Rule** Before UPDATE/DELETE → run SELECT first:
`SELECT * FROM users WHERE id = 2;`

**8 DELETE — The Nuclear Button**
```postgresql
DELETE FROM users
WHERE is_active = false;
```
Missing WHERE deletes everything.


**9 IN, BETWEEN, LIKE**

**IN**

`WHERE country IN ('India', 'USA');
`

**BETWEEN (Inclusive)**

`WHERE age BETWEEN 25 AND 30;`

**LIKE (Case-sensitive)**

`WHERE name LIKE 'A%';`

**ILIKE (Case-insensitive — Postgres feature)**

`WHERE name ILIKE 'A%';`

**10 LIMIT + OFFSET (Pagination — Naive Way)**
```postgresql
SELECT id, name
FROM users
ORDER BY id
LIMIT 10 OFFSET 20;
```
This does not scale — we'll fix it later using indexes.


# PHASE 1 — Aggregations, Joins & Advanced Query Thinking
**1 Aggregations (GROUP BY)**

Basic aggregation
```postgresql
SELECT country, COUNT(*)
FROM users
GROUP BY country;
```
**Mental model**
* Rows are grouped
* Aggregate runs per group




