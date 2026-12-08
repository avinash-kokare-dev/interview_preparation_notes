# 🌳 INDEXING IN MONGODB – SIMPLE & CLEAR NOTES

***

# 🧠 1. WHAT IS INDEX?

> Index = **Fast search mechanism for database queries**

👉 Without index:

* Mongo scans **every document** ❌ (slow)

👉 With index:

* Mongo uses **shortcut structure** ✅ (fast)

***

# ⚡ 2. WHY INDEX IS NEEDED?

## ❌ Without Index

```text
1 → 2 → 3 → 4 → 5 → ... → n
```

👉 Check one by one → **O(n)**

***

## ✅ With Index

```text
Check middle → go left/right → repeat
```

👉 **Divide & search → O(log n)**

***

# 🌳 3. INTERNAL STRUCTURE

> MongoDB uses **B-Tree (NOT Binary Tree)**

***

## 🔹 Binary Tree

* Each node → max 2 children

* Deep tree ❌

* More steps ❌

***

## 🔹 B-Tree (MongoDB)

```text
       [G M T]
      /   |   \
 [A B C] [H J] [P Q Z]
```

👉 Features:

* One node = multiple values

* Many children

* Tree is **short & wide**

***

# 🚀 4. HOW SEARCH WORKS

Search: `p@gmail.com`

```text
Step 1: Compare with middle node
Step 2: Decide direction (left/right)
Step 3: Repeat
Step 4: Found ✅
```

👉 No full scan
👉 Few steps only

***

# 📦 5. WHAT INDEX STORES

Index does NOT store full document ❌

It stores:

```text
email → document reference (ObjectId)
```

Example:

```text
a@gmail.com → ObjectId(123)
b@gmail.com → ObjectId(456)
```

***

# 🔄 6. QUERY FLOW

```ts
UserModel.findOne({ email: "test@gmail.com" })
```

👉 Internally:

```text
1. Index lookup
2. Find ObjectId
3. Fetch document
```

***

# ⚠️ 7. WRITE COST

When inserting:

```ts
UserModel.create(...)
```

Mongo does:

```text
1. Save document
2. Update index
3. Maintain tree balance
```

👉 Writes slightly slower ❌
👉 Reads much faster ✅

***

# 📊 8. INDEX TYPES

## 🔹 Single Field

```ts
userSchema.index({ email: 1 });
```

***

## 🔹 Compound Index

```ts
userSchema.index({ email: 1, name: 1 });
```

***

## 🔹 Unique Index

```ts
email: {
  type: String,
  unique: true
}
```

👉 Prevent duplicate values

***

# ⚠️ 9. WHEN TO USE INDEX

## ✅ Use when:

* Frequent search (email, phone)

* Login queries

* Filtering fields

***

## ❌ Avoid when:

* Rarely used fields

* Too many indexes (overhead)

***

# 🧠 10. COMPLEXITY

| Case          | Time     |
| ------------- | -------- |
| Without index | O(n)     |
| With index    | O(log n) |

***

# 🔥 11. FINAL INTUITION

```text
Index = Sorted structure + tree-based search
```

***

# 💀 INTERVIEW ANSWER

> MongoDB uses B-Tree indexes. Instead of scanning all documents, it performs a tree traversal (log n time) to find the key and then fetches the document using a pointer.

***

# 🚀 TL;DR

* Index = fast lookup

* Uses B-Tree (not binary tree)

* Stores key + reference

* Speeds up reads

* Slows down writes slightly

***

# Database Normalization Notes (1NF → BCNF)

# Why Normalization?

Normalization helps:

* reduce duplicate data

* avoid update/delete anomalies

* improve consistency

* structure tables properly

***

# 1NF (First Normal Form)

## Rule

* Every cell should contain atomic (single) values

* No repeating groups

* Clean tabular structure

* Rows should ideally be uniquely identifiable

***

## ❌ Bad

| id | phones  |
| -- | ------- |
| 1  | 111,222 |

Multiple values in one cell.

***

## ✅ Good

| id | phone |
| -- | ----- |
| 1  | 111   |
| 1  | 222   |

***

## Primary Key

Primary key uniquely identifies rows.

Example:

```sql
PRIMARY KEY(id)
```

If single column cannot uniquely identify row:

```sql
PRIMARY KEY(order_id, book_isbn)
```

This is called Composite Primary Key.

***

# Candidate Key

A column (or combination of columns) that can uniquely identify a row.

Example:

| id | email         |
| -- | ------------- |
| 1  | <a@gmail.com> |

Both:

* id

* email

can uniquely identify row.

Both are candidate keys.

One of them becomes primary key.

***

# Composite Candidate Key

Sometimes one column alone is not unique.

Example:

| student | subject |
| ------- | ------- |
| Avi     | Math    |
| Avi     | Science |

Neither student nor subject is unique alone.

But:

```text
(student + subject)
```

together uniquely identify row.

***

# 2NF (Second Normal Form)

## Rule

* Must already be in 1NF

* No Partial Dependency

***

# Partial Dependency

When a non-key column depends on only PART of composite primary key.

***

## Example

Composite PK:

```text
(order_id, book_isbn)
```

Table:

| order\_id | book\_isbn | customer\_name | book\_title | quantity |
| --------- | ---------- | -------------- | ----------- | -------- |
| 1         | A          | Avi            | DBMS        | 2        |

***

## Dependency Analysis

customer\_name depends only on:

```text
order_id
```

book\_title depends only on:

```text
book_isbn
```

quantity depends on:

```text
(order_id + book_isbn)
```

***

## Problem

customer\_name and book\_title depend only on PART of composite key.

This is Partial Dependency.

***

# 2NF Solution

Split tables.

***

## Orders

| order\_id | customer\_name |
| --------- | -------------- |
| 1         | Avi            |

***

## Books

| book\_isbn | book\_title |
| ---------- | ----------- |
| A          | DBMS        |

***

## Order\_Items

| order\_id | book\_isbn | quantity |
| --------- | ---------- | -------- |
| 1         | A          | 2        |

***

# Core Intuition of 2NF

If table has composite primary key:

Keep only those columns that require FULL composite key.

Move out columns that depend only on one part.

***

# 3NF (Third Normal Form)

## Rule

* Must already be in 2NF

* No Transitive Dependency

***

# Transitive Dependency

When:

```text
non-key column → another non-key column
```

***

## Example

| student\_id | student\_name | college\_id | college\_name |
| ----------- | ------------- | ----------- | ------------- |
| 1           | Avi           | 101         | IIT           |

***

## Dependency Analysis

student\_name depends on:

```text
student_id
```

college\_id depends on:

```text
student_id
```

college\_name depends on:

```text
college_id
```

NOT directly on student\_id.

***

## Problem

```text
student_id → college_id → college_name
```

Non-key column depends on another non-key column.

This is Transitive Dependency.

***

# 3NF Solution

***

## Students

| student\_id | student\_name | college\_id |
| ----------- | ------------- | ----------- |
| <br />      | <br />        | <br />      |

***

## Colleges

| college\_id | college\_name |
| ----------- | ------------- |
| <br />      | <br />        |

***

# Core Intuition of 3NF

Non-key column should not explain another non-key column.

Every non-key column should directly depend on primary key only.

***

# BCNF (Boyce-Codd Normal Form)

## Rule

If:

```text
A → B
```

Then:

```text
A must be candidate key
```

***

# BCNF Example

| teacher | subject | classroom |
| ------- | ------- | --------- |
| Ravi    | Math    | A1        |
| Ravi    | Physics | A1        |

***

## Business Rule

One teacher always teaches in same classroom.

```text
teacher → classroom
```

***

## Candidate Key

teacher alone is NOT unique.

subject alone is NOT unique.

But:

```text
(teacher + subject)
```

uniquely identifies row.

So candidate key:

```text
(teacher, subject)
```

***

## BCNF Violation

```text
teacher → classroom
```

But:

```text
teacher
```

is NOT candidate key.

***

## Problem

Repeated data:

| teacher | classroom |
| ------- | --------- |
| Ravi    | A1        |
| Ravi    | A1        |

***

# BCNF Solution

***

## Teacher\_Classroom

| teacher | classroom |
| ------- | --------- |
| <br />  | <br />    |

***

## Teacher\_Subject

| teacher | subject |
| ------- | ------- |
| <br />  | <br />  |

***

# Core Intuition of BCNF

If some column determines another column,
then determining column should itself be unique enough (candidate key).

***

# Final Summary

| NF   | Removes                              |
| ---- | ------------------------------------ |
| 1NF  | Repeating groups / non-atomic values |
| 2NF  | Partial dependency                   |
| 3NF  | Transitive dependency                |
| BCNF | Dependency by non-candidate key      |

***

# Golden Memory Tricks

## 1NF

Clean and atomic rows.

***

## 2NF

Non-key columns should depend on FULL composite key.

***

## 3NF

Non-key should not depend on another non-key.

***

## BCNF

If A determines B, then A should be candidate key.

# How Normalization Improves Storage & Performance

# Core Idea

Normalization reduces:

* duplicate data

* row size

* storage usage

And improves:

* page density

* indexing efficiency

* disk I/O performance

***

# BEFORE NORMALIZATION

## Single Table

| order\_id | customer\_name | address | book\_title | quantity |
| --------- | -------------- | ------- | ----------- | -------- |
| 1         | Avi            | Mumbai  | DBMS        | 2        |
| 1         | Avi            | Mumbai  | OS          | 1        |
| 1         | Avi            | Mumbai  | CN          | 5        |

***

# Problem

Repeated data:

```text
Avi
Mumbai
```

stored again and again.

***

# Assume Storage Size

Each column:

```text
20 bytes
```

5 columns:

```text
5 × 20 = 100 bytes per row
```

***

# Storage Layout

```text
ROW 1:
[1][Avi][Mumbai][DBMS][2]

ROW 2:
[1][Avi][Mumbai][OS][1]

ROW 3:
[1][Avi][Mumbai][CN][5]
```

***

# Total Storage

3 rows:

```text
3 × 100 = 300 bytes
```

***

# AFTER NORMALIZATION

Break into tables.

***

# Customers Table

| customer\_id | customer\_name | address |
| ------------ | -------------- | ------- |
| 1            | Avi            | Mumbai  |

***

# Orders Table

| order\_id | customer\_id | book\_title | quantity |
| --------- | ------------ | ----------- | -------- |
| 1         | 1            | DBMS        | 2        |
| 1         | 1            | OS          | 1        |
| 1         | 1            | CN          | 5        |

***

# What Changed?

Instead of storing:

```text
Avi
Mumbai
```

again and again,

we now store:

```text
customer_id
```

***

# Storage Size After Normalization

## Customers Table

3 columns:

```text
3 × 20 = 60 bytes
```

Stored only once.

***

## Orders Table

| column       | size     |
| ------------ | -------- |
| order\_id    | 20 bytes |
| customer\_id | 4 bytes  |
| book\_title  | 20 bytes |
| quantity     | 20 bytes |

Total:

```text
64 bytes per row
```

***

# Storage Layout After Normalization

## Customers

```text
[1][Avi][Mumbai]
```

***

## Orders

```text
[1][1][DBMS][2]
[1][1][OS][1]
[1][1][CN][5]
```

***

# Total Storage After Normalization

Customers:

```text
60 bytes
```

Orders:

```text
3 × 64 = 192 bytes
```

Total:

```text
252 bytes
```

instead of:

```text
300 bytes
```

***

# Real-World Impact

Small example:

```text
300 → 252 bytes
```

seems small.

But with:

```text
10 crore rows
```

storage savings become massive.

***

# Database Storage Internals

Database stores data in:

```text
PAGES
```

Example:

```text
1 page = 16KB
```

***

# BEFORE NORMALIZATION

100-byte rows:

```text
~160 rows/page
```

***

# AFTER NORMALIZATION

64-byte rows:

```text
~256 rows/page
```

***

# Performance Benefit

More rows per page means:

* fewer pages

* fewer disk reads

* better cache utilization

* smaller indexes

* faster search

***

# Connection With Indexing

B-Tree indexes store:

```text
keys + pointers
```

Smaller rows/index entries mean:

* more keys fit in one page

* smaller tree height

* fewer page traversals

***

# FINAL INTUITION

Normalization replaces:

```text
large repeated data
```

with:

```text
small references (IDs)
```

This reduces:

* storage size

* duplicate data

* disk I/O

and improves:

* indexing

* caching

* query performance

***

# Golden One-Liner

Normalization improves performance by reducing row size and duplicate data, allowing more rows and index entries per page, which reduces disk I/O and improves query efficiency.

# SQL INNER JOIN Notes

# What is INNER JOIN?

INNER JOIN combines rows from multiple tables based on matching values.

It returns:

```text
ONLY matching rows
```

***

# Why JOIN Needed?

After normalization:

* data gets split into multiple tables

* related data must be reconnected

Example:

```text
users table
orders table
products table
```

JOIN reconstructs related data dynamically.

***

# Basic INNER JOIN Syntax

```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

***

# Example Tables

## users

| id | name |
| -- | ---- |
| 1  | Avi  |
| 2  | Raj  |

***

## orders

| id | user\_id | product |
| -- | -------- | ------- |
| 1  | 1        | Laptop  |
| 2  | 1        | Phone   |
| 3  | 2        | Shoes   |

***

# INNER JOIN Example

```sql
SELECT users.name, orders.product
FROM users
INNER JOIN orders
ON users.id = orders.user_id;
```

***

# Result

| name | product |
| ---- | ------- |
| Avi  | Laptop  |
| Avi  | Phone   |
| Raj  | Shoes   |

***

# INNER JOIN Mental Model

```text
users.id = orders.user_id
```

Find matching rows from both tables.

Only matching data survives.

***

# Visual Thinking

```text
users
  ↓
orders
```

JOIN follows relationships between tables.

***

# Multi-Table INNER JOIN

Complex applications require multiple joins.

Example:

```text
users
  ↓
orders
  ↓
order_items
  ↓
products
```

***

# Example Query

Get:

* customer name

* product name

* quantity

```sql
SELECT 
    users.name AS customer_name,
    products.name AS product_name,
    order_items.quantity
FROM users
INNER JOIN orders
ON users.id = orders.user_id
INNER JOIN order_items
ON order_items.order_id = orders.id
INNER JOIN products
ON products.id = order_items.product_id;
```

***

# Step-by-Step Thinking Process

## Step 1

Ask:

```text
What data do I need?
```

***

## Step 2

Ask:

```text
Which tables contain that data?
```

***

## Step 3

Find relationships:

```text
PK ↔ FK
```

Example:

```text
users.id = orders.user_id
```

***

## Step 4

Traverse table relationships step-by-step.

***

# Important JOIN Relationships

| Relationship                           | Meaning                       |
| -------------------------------------- | ----------------------------- |
| users.id = orders.user\_id             | order belongs to user         |
| orders.id = order\_items.order\_id     | order contains products       |
| products.id = order\_items.product\_id | product belongs to order item |
| products.category\_id = categories.id  | product belongs to category   |

***

# Real Ecommerce Example

Get:

* customer name

* product name

* category

* quantity

* total price

```sql
SELECT 
    users.name AS customer_name,
    products.name AS product_name,
    categories.name AS category_name,
    order_items.quantity,
    (order_items.quantity * products.price) AS total_price
FROM users
INNER JOIN orders
ON orders.user_id = users.id
INNER JOIN order_items
ON order_items.order_id = orders.id
INNER JOIN products
ON products.id = order_items.product_id
INNER JOIN categories
ON categories.id = products.category_id;
```

***

# Important SQL Concepts

## Alias

```sql
AS customer_name
```

Used for readable column names.

***

# Calculated Columns

```sql
(quantity * price) AS total_price
```

Computed dynamically.

***

# Important Insight

INNER JOIN works like:

```text
intersection of matching rows
```

Non-matching rows are removed.

***

# Common INNER JOIN Mistakes

## Wrong Table Names

```sql
product
```

instead of:

```sql
products
```

***

## Wrong JOIN Syntax

❌ Wrong:

```sql
INNER JOIN ON
```

✅ Correct:

```sql
INNER JOIN table_name
ON condition
```

***

## Missing Relationship

Every JOIN requires:

```text
matching condition
```

using:

```text
PK ↔ FK
```

***

# Real Backend Engineering Insight

Normalization:

```text
splits data
```

INNER JOIN:

```text
reconnects related data
```

Indexes:

```text
make joins fast
```

***

# Golden Mental Model

Complex JOINs are just:

```text
relationship traversal between normalized tables
```

***

# Final One-Liner

INNER JOIN combines matching rows from multiple related tables using primary key and foreign key relationships.

# SQL LEFT JOIN and RIGHT JOIN Notes

# Why OUTER JOINs Exist

INNER JOIN returns:

```text
ONLY matching rows
```

But sometimes we want:

* all users even without orders

* all products even without category

* all orders even if user deleted

For this:

```text
LEFT JOIN and RIGHT JOIN
```

are used.

***

# LEFT JOIN

# Definition

LEFT JOIN returns:

```text
all rows from LEFT table
+
matching rows from RIGHT table
```

If no match exists:

```text
RIGHT table columns become NULL
```

***

# Syntax

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```

***

# Example Tables

## users

| id | name |
| -- | ---- |
| 1  | Avi  |
| 2  | Raj  |
| 3  | Neha |

***

## orders

| id  | user\_id |
| --- | -------- |
| 101 | 1        |
| 102 | 1        |
| 103 | 2        |

***

# LEFT JOIN Example

```sql
SELECT users.name, orders.id
FROM users
LEFT JOIN orders
ON users.id = orders.user_id;
```

***

# Final Output

| name | id   |
| ---- | ---- |
| Avi  | 101  |
| Avi  | 102  |
| Raj  | 103  |
| Neha | NULL |

***

# Why Neha Appears?

Because:

```text
LEFT JOIN preserves LEFT table rows
```

Even if:

```text
no matching order exists
```

***

# LEFT JOIN Internal Mental Model

Conceptually:

```js
for each user:
    for each order:
        check match
```

***

# LEFT JOIN Internal Trace

## Current user

```text
Avi
```

Scan orders:

```text
101 → match
102 → match
103 → no match
```

Output:

```text
[Avi, 101]
[Avi, 102]
```

***

## Current user

```text
Neha
```

No matching orders.

But LEFT JOIN says:

```text
preserve left row
```

So output:

```text
[Neha, NULL]
```

***

# LEFT JOIN Core Rule

```text
LEFT table always survives
```

***

# RIGHT JOIN

# Definition

RIGHT JOIN returns:

```text
all rows from RIGHT table
+
matching rows from LEFT table
```

If no match exists:

```text
LEFT table columns become NULL
```

***

# Syntax

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```

***

# Example Tables

## users

| id | name |
| -- | ---- |
| 1  | Avi  |
| 2  | Raj  |

***

## orders

| id  | user\_id |
| --- | -------- |
| 101 | 1        |
| 102 | 1        |
| 103 | 5        |

***

# RIGHT JOIN Example

```sql
SELECT users.name, orders.id
FROM users
RIGHT JOIN orders
ON users.id = orders.user_id;
```

***

# Final Output

| name | id  |
| ---- | --- |
| Avi  | 101 |
| Avi  | 102 |
| NULL | 103 |

***

# Why NULL Appears?

Because:

```text
order 103 has no matching user
```

But:

```text
RIGHT JOIN preserves RIGHT table rows
```

***

# RIGHT JOIN Internal Mental Model

Conceptually:

```js
for each order:
    for each user:
        check match
```

***

# RIGHT JOIN Internal Trace

## Current order

```text
101
```

Scan users:

```text
Avi → match
Raj → no match
```

Output:

```text
[Avi, 101]
```

***

## Current order

```text
103
```

Scan users:

```text
Avi → no match
Raj → no match
```

No user found.

But RIGHT JOIN says:

```text
preserve right row
```

So output:

```text
[NULL, 103]
```

***

# Important Difference

| JOIN       | Preserved Table |
| ---------- | --------------- |
| LEFT JOIN  | Left table      |
| RIGHT JOIN | Right table     |

***

# Conceptual Loop Difference

## LEFT JOIN

```js
for each left row:
    find matching right rows
```

***

## RIGHT JOIN

```js
for each right row:
    find matching left rows
```

***

# Important Note

The loop explanation is:

```text
conceptual understanding
```

Real databases may internally use:

* Nested Loop Join

* Merge Join

* Hash Join

* Index Lookups

depending on:

* table size

* indexes

* sorting

* optimizer decisions

***

# LEFT JOIN vs RIGHT JOIN

These two are equivalent:

***

## RIGHT JOIN

```sql
users RIGHT JOIN orders
```

***

## LEFT JOIN

```sql
orders LEFT JOIN users
```

Both preserve:

```text
orders table
```

***

# Industry Practice

Most engineers prefer:

```text
LEFT JOIN
```

because:

* easier readability

* left-to-right flow

* less confusion

RIGHT JOIN is used less frequently.

***

# Important SQL Execution Flow

Conceptually:

```text
FROM
  ↓
JOIN
  ↓
ON
  ↓
Build combined rows
  ↓
SELECT columns
```

***

# Important Internal Concept

JOIN first creates:

```text
temporary combined rows
```

Then:

```text
SELECT chooses which columns to display
```

***

# Example

```sql
SELECT *
```

means:

```text
show all columns from combined row
```

***

# Golden Mental Model

OUTER JOINs are matching algorithms where one table is guaranteed to survive even if no matching rows exist in the other table.

***

# Final One-Liners

## LEFT JOIN

Returns all rows from the left table and matching rows from the right table.

***

## RIGHT JOIN

Returns all rows from the right table and matching rows from the left table.

# SQL FULL OUTER JOIN Notes

# What is FULL OUTER JOIN?

FULL OUTER JOIN returns:

```text
ALL matching rows
+
ALL unmatched rows from LEFT table
+
ALL unmatched rows from RIGHT table
```

No rows are lost.

***

# Core Idea

FULL OUTER JOIN combines:

```text
LEFT JOIN + RIGHT JOIN
```

Both tables are preserved.

***

# Syntax

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

In PostgreSQL:

```sql
FULL JOIN
```

also works.

***

# Example Tables

## users

| id | name |
| -- | ---- |
| 1  | Avi  |
| 2  | Raj  |
| 3  | Neha |

***

## orders

| id  | user\_id |
| --- | -------- |
| 101 | 1        |
| 102 | 1        |
| 103 | 5        |

***

# Query Example

```sql
SELECT users.name, orders.id
FROM users
FULL OUTER JOIN orders
ON users.id = orders.user_id;
```

***

# Final Output

| name | id   |
| ---- | ---- |
| Avi  | 101  |
| Avi  | 102  |
| Raj  | NULL |
| Neha | NULL |
| NULL | 103  |

***

# Why This Output?

***

## Matching Rows

```text
users.id = orders.user_id
```

### Avi matches:

```text
101
102
```

So output:

```text
[Avi, 101]
[Avi, 102]
```

***

# Unmatched LEFT Rows

Raj:

```text
no matching order
```

Neha:

```text
no matching order
```

But FULL OUTER JOIN preserves left rows too.

So:

```text
[Raj, NULL]
[Neha, NULL]
```

***

# Unmatched RIGHT Rows

order 103:

```text
user_id = 5
```

No matching user exists.

But FULL OUTER JOIN preserves right rows too.

So:

```text
[NULL, 103]
```

***

# Final Mental Model

FULL OUTER JOIN means:

```text
“Nobody dies.”
```

Both tables survive.

***

# FULL OUTER JOIN Internal Concept

Conceptually:

```text
1. Emit matching rows
2. Emit unmatched LEFT rows
3. Emit unmatched RIGHT rows
```

***

# Conceptual Loop Understanding

FULL OUTER JOIN is harder to represent using a simple nested loop because:

* left unmatched rows must survive

* right unmatched rows must survive

Conceptually database tracks:

```text
matched rows
+
unmatched left rows
+
unmatched right rows
```

***

# Comparison of JOIN Types

| JOIN            | Returns                         |
| --------------- | ------------------------------- |
| INNER JOIN      | only matching rows              |
| LEFT JOIN       | matching + all left rows        |
| RIGHT JOIN      | matching + all right rows       |
| FULL OUTER JOIN | matching + all left + all right |

***

# Important Difference From CROSS JOIN

FULL OUTER JOIN still respects:

```sql
ON condition
```

Example:

```sql
ON users.id = orders.user_id
```

It does NOT combine every row with every row.

***

# CROSS JOIN vs FULL OUTER JOIN

## FULL OUTER JOIN

```text
match rows using ON condition
+
preserve unmatched rows
```

***

## CROSS JOIN

```text
combine every row with every row
```

***

# Example of CROSS JOIN

3 users × 3 orders:

```text
9 rows
```

This is NOT FULL OUTER JOIN.

***

# Important SQL Execution Flow

Conceptually:

```text
FROM
  ↓
JOIN
  ↓
ON
  ↓
Build combined rows
  ↓
SELECT columns
```

***

# Important Internal Insight

JOIN first creates:

```text
temporary combined rows
```

Then:

```text
SELECT chooses columns to display
```

***

# Real Database Optimizations

Real databases may internally use:

* Nested Loop Join

* Merge Join

* Hash Join

* Index Lookups

depending on:

* indexes

* sorting

* statistics

* memory

* optimizer decisions

***

# Golden Mental Model

FULL OUTER JOIN preserves all data from both tables while still respecting the JOIN condition.

***

# Final One-Liner

FULL OUTER JOIN returns matching rows plus all unmatched rows from both tables.

# SQL SELF JOIN and CROSS JOIN Notes

# SELF JOIN

# What is SELF JOIN?

SELF JOIN means:

```text
a table joins with itself
```

The same table is used twice in the query.

***

# Why SELF JOIN Needed?

Because sometimes:

```text
rows inside same table have relationships with other rows of the same table
```

***

# Real-World Examples

## Employees ↔ Managers

| id | name | manager\_id |
| -- | ---- | ----------- |
| 1  | Ravi | NULL        |
| 2  | Amit | 1           |

Amit’s manager is Ravi.

Both are stored in:

```text
same employees table
```

***

## Categories ↔ Parent Categories

| id | name        | parent\_id |
| -- | ----------- | ---------- |
| 1  | Electronics | NULL       |
| 2  | Mobiles     | 1          |

Mobiles belongs under Electronics.

***

## Comments ↔ Parent Comments

Used in:

* threaded comments

* nested replies

* discussion systems

***

# Important Concept

SELF JOIN requires:

```text
table aliases
```

because same table appears multiple times.

***

# Example Query

```sql
SELECT 
    e.name AS employee,
    m.name AS manager
FROM employees e
LEFT JOIN employees m
ON e.manager_id = m.id;
```

***

# Alias Meaning

| Alias | Meaning       |
| ----- | ------------- |
| e     | employee role |
| m     | manager role  |

***

# Internal Mental Model

Conceptually:

```text
employees table AS employee role
employees table AS manager role
```

Database treats them as:

```text
two virtual copies
```

of the same table.

***

# Conceptual Loop

```js
for each employee:
    for each manager:
        if employee.manager_id == manager.id:
            emit row
```

***

# Example Output

| employee | manager |
| -------- | ------- |
| Amit     | Ravi    |

***

# Important Insight

SELF JOIN is NOT a separate JOIN type internally.

It is simply:

```text
normal JOIN using same table twice
```

***

# Real Backend Usage

SELF JOIN is commonly used in:

* organization hierarchy

* category trees

* threaded comments

* folder/file structures

* referral systems

***

# CROSS JOIN

# What is CROSS JOIN?

CROSS JOIN returns:

```text
every possible combination of rows
```

between two tables.

This is called:

```text
Cartesian Product
```

***

# Important Difference

CROSS JOIN:

```text
does NOT require matching condition
```

No:

```text
ON clause
```

is needed.

***

# Syntax

```sql
SELECT columns
FROM table1
CROSS JOIN table2;
```

***

# Example Tables

## users

| id | name |
| -- | ---- |
| 1  | Avi  |
| 2  | Raj  |

***

## products

| id  | product |
| --- | ------- |
| 101 | Laptop  |
| 102 | Phone   |
| 103 | Shoes   |

***

# CROSS JOIN Query

```sql
SELECT users.name, products.product
FROM users
CROSS JOIN products;
```

***

# Internal Mental Model

Conceptually:

```js
for each user:
    for each product:
         emit(user + product)
```

No:

```text
if condition
```

exists.

***

# Step-by-Step Trace

## Current user

```text
Avi
```

Combine with:

* Laptop

* Phone

* Shoes

Output:

```text
[Avi, Laptop]
[Avi, Phone]
[Avi, Shoes]
```

***

## Current user

```text
Raj
```

Combine with:

* Laptop

* Phone

* Shoes

Output:

```text
[Raj, Laptop]
[Raj, Phone]
[Raj, Shoes]
```

***

# Final Output

| user | product |
| ---- | ------- |
| Avi  | Laptop  |
| Avi  | Phone   |
| Avi  | Shoes   |
| Raj  | Laptop  |
| Raj  | Phone   |
| Raj  | Shoes   |

***

# Important Formula

If:

```text
table A has N rows
```

and:

```text
table B has M rows
```

Then CROSS JOIN returns:

```text
N × M rows
```

***

# Example

2 users × 3 products:

```text
2 × 3 = 6 rows
```

***

# Why CROSS JOIN Can Be Dangerous?

Large tables can create:

```text
massive row explosion
```

Example:

```text
1 million × 1 million
```

results in:

```text
1 trillion rows
```

***

# Difference Between CROSS JOIN and Other JOINs

## INNER / LEFT / RIGHT / FULL JOIN

Need:

```text
matching condition
```

Example:

```sql
ON users.id = orders.user_id
```

***

## CROSS JOIN

```text
No matching condition
```

Every row combines with every row.

***

# Real-World Use Cases

## Generate Combinations

Examples:

* all colors × sizes

* all users × permissions

* all dates × time slots

***

## Mock/Test Data

Generate large datasets.

***

# Important Internal Insight

CROSS JOIN still creates:

```text
combined rows
```

using:

```text
outer row + inner row
```

The inner loop only drives combinations.

***

# Comparison Table

| JOIN            | Matching Condition | Preserves Rows       | Output                   |
| --------------- | ------------------ | -------------------- | ------------------------ |
| INNER JOIN      | Yes                | only matches         | matching rows            |
| LEFT JOIN       | Yes                | left table           | left + matching          |
| RIGHT JOIN      | Yes                | right table          | right + matching         |
| FULL OUTER JOIN | Yes                | both tables          | everything               |
| SELF JOIN       | Yes                | depends on join type | same table relationships |
| CROSS JOIN      | No                 | all combinations     | cartesian product        |

***

# Golden Mental Models

## SELF JOIN

```text
same table playing multiple roles
```

***

## CROSS JOIN

```text
combine everyone with everyone
```

***

# Final One-Liners

## SELF JOIN

A SELF JOIN joins a table with itself to represent relationships between rows in the same table.

***

## CROSS JOIN

A CROSS JOIN returns the cartesian product by combining every row from one table with every row from another table.

# PostgreSQL Data Types — Deep Notes

# Why Data Types Matter

Data types affect:

* storage size

* RAM usage

* query performance

* indexing efficiency

* sorting speed

* network transfer

* scalability

Choosing wrong data types can:

* waste storage

* slow queries

* create precision bugs

* increase index size

***

# Database Storage Mental Model

Data is stored in:

```text
bytes
```

***

# Byte Basics

```text
1 byte = 8 bits
```

Example:

Character:

```text
A
```

ASCII:

```text
65
```

Binary:

```text
01000001
```

So:

```text
1 character ≈ 1 byte
```

***

# INTEGER FAMILY

# SMALLINT

Storage:

```text
2 bytes
```

Bits:

```text
16 bits
```

Range:

```text
-32,768 to 32,767
```

Use Cases:

* small counters

* age

* ratings

* small enums

***

# INTEGER

Storage:

```text
4 bytes
```

Bits:

```text
32 bits
```

Range:

```text
~ -2 billion to +2 billion
```

Most common integer type.

Use Cases:

* user ids

* order ids

* counters

***

# BIGINT

Storage:

```text
8 bytes
```

Bits:

```text
64 bits
```

Very large range.

Use Cases:

* distributed systems

* analytics systems

* huge scale applications

***

# Important Engineering Insight

Suppose:

```text
100 million rows
```

***

# INTEGER

```text
4 bytes × 100M
=
400 MB
```

***

# BIGINT

```text
8 bytes × 100M
=
800 MB
```

Larger data types:

* increase disk usage

* increase index size

* reduce cache efficiency

***

# SERIAL

```sql
id SERIAL PRIMARY KEY
```

Means:

```text
auto increment integer
```

Internally PostgreSQL creates:

* INTEGER column

* SEQUENCE object

***

# BIGSERIAL

```sql
id BIGSERIAL PRIMARY KEY
```

Auto increment BIGINT.

Used for:

* large scale systems

***

# DECIMAL / NUMERIC

Used for:

```text
precise decimal calculations
```

Especially:

* money

* finance

* accounting

***

# Syntax

```sql
DECIMAL(10,2)
```

Meaning:

```text
10 total digits
2 digits after decimal
```

Example:

```text
99999999.99
```

***

# Why Important?

Floating point numbers can create:

```text
precision errors
```

Example:

```text
0.1 + 0.2
```

may become:

```text
0.30000000000004
```

***

# NEVER Use FLOAT for Money

Use:

```text
DECIMAL / NUMERIC
```

***

# REAL

Storage:

```text
4 bytes
```

Approximate floating point.

Lower precision.

***

# DOUBLE PRECISION

Storage:

```text
8 bytes
```

Higher precision floating point.

Still approximate.

***

# FLOAT vs DECIMAL

| Type              | Precision   | Use                     |
| ----------------- | ----------- | ----------------------- |
| REAL / DOUBLE     | approximate | scientific calculations |
| DECIMAL / NUMERIC | exact       | money                   |

***

# CHARACTER TYPES

# CHAR(n)

Fixed length string.

Example:

```sql
CHAR(10)
```

Even:

```text
'Avi'
```

stored as:

```text
'Avi       '
```

(padded spaces)

***

# VARCHAR(n)

Variable length string.

Example:

```sql
VARCHAR(100)
```

Stores only actual content length.

Most commonly used.

***

# TEXT

Unlimited variable length text.

Used for:

* blogs

* descriptions

* content systems

***

# CHAR vs VARCHAR

| Type    | Storage  |
| ------- | -------- |
| CHAR    | fixed    |
| VARCHAR | variable |

***

# Important Insight

Modern PostgreSQL:

```text
VARCHAR vs TEXT performance almost same
```

***

# DATE & TIME TYPES

# DATE

Stores:

```text
year-month-day
```

Example:

```text
2026-05-17
```

***

# TIME

Stores:

```text
hour-minute-second
```

***

# TIMESTAMP

Stores:

```text
date + time
```

WITHOUT timezone.

***

# TIMESTAMPTZ

Stores:

```text
timestamp with timezone awareness
```

VERY important for global applications.

Recommended for backend systems.

***

# Important Backend Insight

Always store:

```text
UTC timestamps
```

Then convert timezone at frontend/UI.

***

# INTERVAL

Represents:

```text
duration
```

Example:

```text
2 days
5 hours
```

***

# BOOLEAN

Stores:

```text
TRUE / FALSE
```

Example:

* is\_active

* is\_deleted

* is\_verified

***

# UUID

Universally Unique Identifier.

Example:

```text
550e8400-e29b-41d4-a716-446655440000
```

Used in:

* distributed systems

* microservices

* public APIs

***

# Why UUID?

Avoids:

```text
predictable incremental ids
```

***

# UUID Advantages

* globally unique

* safer public exposure

* distributed generation

***

# UUID Disadvantages

* larger indexes

* slower inserts

* poor cache locality

***

# INTEGER vs UUID

| Type    | Pros            | Cons          |
| ------- | --------------- | ------------- |
| INTEGER | smaller, faster | predictable   |
| UUID    | globally unique | larger/slower |

***

# JSON

Stores raw JSON text.

Example:

```json
{
  "name": "Avi",
  "age": 26
}
```

***

# JSONB

Binary optimized JSON.

PostgreSQL parses and stores efficiently.

Supports:

* indexing

* fast queries

* operators

Preferred over JSON.

***

# JSON vs JSONB

| Type  | Storage          | Performance |
| ----- | ---------------- | ----------- |
| JSON  | raw text         | slower      |
| JSONB | binary optimized | faster      |

***

# ARRAY

PostgreSQL supports arrays.

Example:

```sql
INTEGER[]
```

Example value:

```text
{1,2,3}
```

***

# ARRAY Use Cases

* tags

* permissions

* small collections

***

# INET

Stores IP addresses.

Example:

```text
192.168.1.1
```

***

# MACADDR

Stores MAC addresses.

***

# POINT

Stores geometric coordinates.

Example:

```text
(10,20)
```

***

# XML

Stores XML data.

Less commonly used now.

***

# Performance Thinking

Smaller data types:

* reduce disk I/O

* reduce index size

* improve cache efficiency

* improve query speed

***

# Indexing Impact

Indexes also store column data.

Larger columns:

```text
larger indexes
```

Larger indexes:

* more RAM

* more disk reads

* slower joins

***

# Important Senior Engineer Thinking

Always ask:

```text
What is the smallest safe data type?
```

***

# Recommended Real-World Choices

| Use Case      | Recommended Type |
| ------------- | ---------------- |
| IDs           | BIGSERIAL / UUID |
| money         | DECIMAL          |
| name/email    | VARCHAR          |
| large content | TEXT             |
| timestamps    | TIMESTAMPTZ      |
| config data   | JSONB            |
| booleans      | BOOLEAN          |

***

# Common Mistakes

## Using FLOAT for money

Causes precision bugs.

***

## Using BIGINT everywhere

Wastes storage and RAM.

***

## Using VARCHAR for numbers

Breaks sorting/indexing efficiency.

***

## Using TEXT for small fixed fields

Can reduce validation quality.

***

# Modern Backend Architecture Insight

Database schema design is:

```text
storage engineering
```

Good engineers think about:

* bytes

* memory

* disk pages

* indexing

* scalability

* query patterns

while designing tables.

***

# Final Golden Mental Models

## INTEGER FAMILY

```text
tradeoff between range and storage
```

***

## DECIMAL

```text
exact precision
```

***

## FLOAT

```text
approximate calculations
```

***

## VARCHAR/TEXT

```text
variable length storage
```

***

## JSONB

```text
semi-structured optimized data
```

***

## TIMESTAMPTZ

```text
timezone-safe timestamps
```

***

# Final One-Liner

Database data types are not just syntax choices — they directly impact storage layout, performance, indexing, scalability, and correctness of the entire system.

# PostgreSQL Constraints — Deep Notes

# What are Constraints?

Constraints are:

```text
rules enforced by the database
```

They protect:

```text
data integrity
```

Constraints ensure:

* valid data

* consistent relationships

* no accidental corruption

* reliable database behavior

***

# Why Constraints Matter

Without constraints:

```text
database becomes unreliable
```

Example problems:

* duplicate emails

* orders linked to non-existing users

* NULL names

* invalid ages

* orphaned rows

Constraints solve these problems at:

```text
database level
```

Even if:

* backend has bugs

* APIs fail

* developers make mistakes

DB still protects the data.

***

# PRIMARY KEY

# Purpose

PRIMARY KEY uniquely identifies each row.

***

# Rules

PRIMARY KEY automatically means:

```text
UNIQUE
+
NOT NULL
```

***

# Example

```sql
CREATE TABLE users (
   id SERIAL PRIMARY KEY,
   name VARCHAR(100)
);
```

***

# Behavior

Valid:

| id | name |
| -- | ---- |
| 1  | Avi  |
| 2  | Raj  |

***

# Invalid

Duplicate id:

| id | name |
| -- | ---- |
| 1  | Avi  |
| 1  | Raj  |

DB rejects it.

***

# Important Insight

Primary key creates:

```text
unique index internally
```

This helps:

* fast lookups

* joins

* indexing

***

# Composite Primary Key

Multiple columns together uniquely identify a row.

***

# Example

```sql
PRIMARY KEY(order_id, product_id)
```

Meaning:

```text
same product cannot repeat inside same order
```

***

# FOREIGN KEY

# Purpose

FOREIGN KEY enforces:

```text
valid relationships between tables
```

***

# Example

```sql
CREATE TABLE orders (
   id SERIAL PRIMARY KEY,
   user_id INTEGER REFERENCES users(id)
);
```

***

# Meaning

```text
orders.user_id must exist in users.id
```

***

# Valid Example

## users

| id |
| -- |
| 1  |

***

## orders

| user\_id |
| -------- |
| 1        |

Valid.

***

# Invalid Example

```text
user_id = 999
```

if user 999 does not exist.

DB rejects insert/update.

***

# Important Insight

Foreign keys:

* enforce relational integrity

* prevent orphaned rows

* maintain valid references

***

# UNIQUE Constraint

# Purpose

Prevents duplicate values.

***

# Example

```sql
CREATE TABLE users (
   email VARCHAR(255) UNIQUE
);
```

***

# Valid

| email         |
| ------------- |
| <a@gmail.com> |
| <b@gmail.com> |

***

# Invalid

| email         |
| ------------- |
| <a@gmail.com> |
| <a@gmail.com> |

Duplicate rejected.

***

# Common UNIQUE Use Cases

* email

* username

* phone number

* slug

* external ids

***

# Composite UNIQUE

```sql
UNIQUE(user_id, product_id)
```

Meaning:

```text
same combination cannot repeat
```

***

# NOT NULL

# Purpose

Value is mandatory.

***

# Example

```sql
name VARCHAR(100) NOT NULL
```

***

# Invalid

```sql
INSERT INTO users(name)
VALUES(NULL);
```

Rejected.

***

# Important Insight

NOT NULL improves:

* data quality

* query assumptions

* application safety

***

# CHECK Constraint

# Purpose

Custom validation rules.

***

# Example

```sql
CHECK(age >= 18)
```

***

# Example Table

```sql
CREATE TABLE users (
   age INTEGER CHECK(age >= 18)
);
```

***

# Invalid

```text
age = 10
```

Rejected.

***

# Real-World CHECK Examples

***

## Price Validation

```sql
CHECK(price > 0)
```

***

## Status Validation

```sql
CHECK(status IN ('pending', 'paid', 'cancelled'))
```

***

## Rating Validation

```sql
CHECK(rating BETWEEN 1 AND 5)
```

***

# DEFAULT Constraint

# Purpose

Automatic default value.

***

# Example

```sql
is_active BOOLEAN DEFAULT true
```

***

# Insert

```sql
INSERT INTO users(name)
VALUES('Avi');
```

***

# Result

```text
is_active = true
```

automatically.

***

# Common DEFAULT Examples

***

## Current Timestamp

```sql
created_at TIMESTAMPTZ DEFAULT NOW()
```

***

## Boolean Defaults

```sql
is_deleted BOOLEAN DEFAULT false
```

***

## Counters

```sql
views INTEGER DEFAULT 0
```

***

# CASCADE RULES

# Purpose

Controls what happens when parent rows change/delete.

***

# ON DELETE CASCADE

# Meaning

```text
delete parent
→ automatically delete child rows
```

***

# Example

## users

| id |
| -- |
| 1  |

***

## profiles

| user\_id |
| -------- |
| 1        |

***

# Foreign Key

```sql
user_id REFERENCES users(id)
ON DELETE CASCADE
```

***

# Query

```sql
DELETE FROM users
WHERE id = 1;
```

***

# Result

```text
profiles row also deleted automatically
```

***

# Important Insight

CASCADE helps:

* automatic cleanup

* prevent orphan rows

***

# ON DELETE RESTRICT

# Meaning

```text
cannot delete parent if child exists
```

DB throws error.

***

# Example

Cannot delete user if orders exist.

***

# ON DELETE SET NULL

# Meaning

```text
parent deleted
→ child foreign key becomes NULL
```

***

# Example

Deleted user:

```text
posts.user_id = NULL
```

***

# ON UPDATE CASCADE

# Meaning

If parent primary key changes:

```text
child foreign keys auto update
```

Rarely used.

***

# Constraint Combination Example

```sql
user_id UUID NOT NULL UNIQUE
REFERENCES users(id)
ON DELETE CASCADE
```

***

# Human Meaning

```text
mandatory unique valid user reference
that auto deletes if parent user deleted
```

***

# Constraint Execution Timing

Constraints are checked during:

* INSERT

* UPDATE

* DELETE

***

# Important Internal Insight

Constraints are enforced:

```text
inside database engine
```

not by application code.

***

# Constraint vs Validation

| Application Validation | DB Constraint       |
| ---------------------- | ------------------- |
| can be bypassed        | always enforced     |
| frontend/backend level | database level      |
| less reliable          | strongest guarantee |

***

# Important Production Insight

Good backend systems use:

```text
both application validation + DB constraints
```

***

# Constraint Performance Impact

Some constraints create indexes automatically.

***

# PRIMARY KEY

Creates:

```text
unique index
```

***

# UNIQUE

Creates:

```text
unique index
```

***

# FOREIGN KEY

May require indexes for efficient joins/checks.

***

# Important Constraint Design Thinking

Constraints should:

* protect data integrity

* reflect business rules

* prevent invalid states

***

# Real Backend Examples

***

# Users Table

```sql
CREATE TABLE users (
   id BIGSERIAL PRIMARY KEY,
   email VARCHAR(255) UNIQUE NOT NULL,
   age INTEGER CHECK(age >= 18),
   is_active BOOLEAN DEFAULT true,
   created_at TIMESTAMPTZ DEFAULT NOW()
);
```

***

# Orders Table

```sql
CREATE TABLE orders (
   id BIGSERIAL PRIMARY KEY,
   user_id BIGINT NOT NULL
      REFERENCES users(id)
      ON DELETE CASCADE,
   total DECIMAL(10,2) CHECK(total >= 0)
);
```

***

# Important Engineering Philosophy

Constraints make database:

```text
self-protecting
```

They act as:

```text
database-level business rules
```

***

# Golden Mental Models

## PRIMARY KEY

```text
unique identity
```

***

## FOREIGN KEY

```text
relationship integrity
```

***

## UNIQUE

```text
prevent duplicates
```

***

## NOT NULL

```text
mandatory value
```

***

## CHECK

```text
custom validation rule
```

***

## DEFAULT

```text
automatic fallback value
```

***

## CASCADE

```text
automatic relational cleanup
```

***

# Final One-Liner

Constraints are database-enforced rules that guarantee data integrity, valid relationships, and consistent business logic regardless of application behavior.

# Referential Integrity — Deep Notes

# What is Referential Integrity?

Referential Integrity means:

```text
relationships between tables must remain valid
```

It ensures:

```text
foreign key references always point to existing valid rows
```

***

# Core Idea

If one table references another table:

```text
referenced row must exist
```

Database prevents:

* invalid references

* orphaned rows

* broken relationships

***

# Real-World Analogy

Suppose:

* Order belongs to User

* Comment belongs to Post

* Profile belongs to User

Then:

```text
child records cannot exist without valid parent records
```

***

# Example Tables

## users

| id | name |
| -- | ---- |
| 1  | Avi  |
| 2  | Raj  |

***

## orders

| id  | user\_id |
| --- | -------- |
| 101 | 1        |
| 102 | 2        |

***

# Relationship

```text
orders.user_id
→ references
users.id
```

***

# Foreign Key Constraint

```sql
CREATE TABLE orders (
   id SERIAL PRIMARY KEY,

   user_id INTEGER
      REFERENCES users(id)
);
```

***

# Meaning

```text
every user_id inside orders table
must exist inside users table
```

***

# Valid Insert

```sql
INSERT INTO orders(user_id)
VALUES(1);
```

Because:

```text
user 1 exists
```

***

# Invalid Insert

```sql
INSERT INTO orders(user_id)
VALUES(999);
```

Rejected because:

```text
user 999 does not exist
```

***

# What Problem Does Referential Integrity Solve?

Without referential integrity:

| id  | user\_id |
| --- | -------- |
| 101 | 999      |

Now:

```text
order points to non-existing user
```

This creates:

* corrupted relationships

* broken joins

* inconsistent data

***

# Important Insight

Referential integrity is enforced using:

```text
FOREIGN KEY constraints
```

***

# Parent Table vs Child Table

## Parent Table

Referenced table.

Example:

```text
users
```

***

## Child Table

Referencing table.

Example:

```text
orders
```

***

# Visual Model

```text
users
   ↑
orders.user_id
```

Child points to parent.

***

# Referential Integrity During INSERT

DB checks:

```text
does referenced parent row exist?
```

If not:

```text
reject insert
```

***

# Referential Integrity During UPDATE

If foreign key changes:

```sql
UPDATE orders
SET user_id = 999;
```

DB checks:

```text
does user 999 exist?
```

If not:

```text
reject update
```

***

# Referential Integrity During DELETE

Suppose:

## users

| id |
| -- |
| 1  |

***

## orders

| user\_id |
| -------- |
| 1        |

***

# Query

```sql
DELETE FROM users
WHERE id = 1;
```

Now:

```text
orders.user_id = 1
```

would become invalid.

Database prevents this unless delete behavior defined.

***

# ON DELETE Behaviors

# 1. RESTRICT

Default behavior.

```text
cannot delete parent if children exist
```

DB throws error.

***

# Example

```sql
user_id REFERENCES users(id)
ON DELETE RESTRICT
```

***

# 2. CASCADE

```text
delete parent
→ automatically delete children
```

***

# Example

```sql
user_id REFERENCES users(id)
ON DELETE CASCADE
```

Delete user:

```text
all related orders auto deleted
```

***

# 3. SET NULL

```text
delete parent
→ child foreign key becomes NULL
```

***

# Example

```sql
user_id REFERENCES users(id)
ON DELETE SET NULL
```

After user delete:

| order\_id | user\_id |
| --------- | -------- |
| 101       | NULL     |

***

# 4. SET DEFAULT

Foreign key becomes:

```text
default value
```

Rarely used.

***

# Referential Integrity and JOINs

JOINs assume:

```text
relationships are valid
```

Without referential integrity:

* joins break

* analytics become wrong

* backend assumptions fail

***

# Important Production Insight

Referential integrity:

```text
protects data consistency at database level
```

Even if:

* backend has bugs

* APIs fail

* developers make mistakes

***

# Orphaned Rows

Rows referencing non-existing parent rows are called:

```text
orphaned rows
```

Example:

| order\_id | user\_id |
| --------- | -------- |
| 101       | 999      |

This is invalid relational state.

Referential integrity prevents this.

***

# One-to-One Referential Integrity

Example:

```sql
user_id UUID PRIMARY KEY
REFERENCES users(id)
```

Means:

```text
child row must map to exactly one valid parent row
```

Common in:

* profiles

* settings

* preferences

***

# One-to-Many Referential Integrity

Example:

```sql
user_id REFERENCES users(id)
```

without UNIQUE.

Means:

```text
many child rows can reference same parent
```

Common in:

* orders

* posts

* comments

***

# Referential Integrity vs Application Validation

| Application Validation | Referential Integrity |
| ---------------------- | --------------------- |
| backend/frontend level | database level        |
| can be bypassed        | always enforced       |
| less reliable          | strongest guarantee   |

***

# Performance Considerations

Foreign keys may:

* require indexes

* increase write checks

* improve relationship safety

Databases often use indexes for:

```text
fast FK validation
```

***

# Important Backend Engineering Insight

Relational databases are fundamentally:

```text
relationship management systems
```

Referential integrity is the mechanism that keeps those relationships valid.

***

# Golden Mental Models

## Foreign Key

```text
relationship reference
```

***

## Referential Integrity

```text
relationship validity guarantee
```

***

## Parent Table

```text
referenced table
```

***

## Child Table

```text
table holding foreign key
```

***

## CASCADE

```text
automatic relational cleanup
```

***

# Final One-Liner

Referential integrity guarantees that relationships between tables remain valid by ensuring foreign key values always reference existing parent rows.

# 🌲 Binary Tree vs B-Tree vs B+Tree — Deep Notes

# 1️⃣ Binary Search Tree (BST)

## 📌 What is Binary Search Tree?

A Binary Search Tree is a tree data structure where:

* Left child < Parent

* Right child > Parent

Each node stores:

* One key/value

* Maximum 2 children

***

## 📦 Structure Example

Insert:

10, 20, 30, 40, 50

Tree:

```
    30
   /  \
 20    40
/        \
```

10         50

***

## 📌 Search Algorithm

Search 50:

30 → right
40 → right
50 found

***

## 📌 Time Complexity

Balanced BST:

* Search → O(log N)

* Insert → O(log N)

* Delete → O(log N)

Worst Case:

* O(N)

***

## 🚨 Biggest Problem

If inserted in sorted order:

10,20,30,40,50

Tree becomes:

10

20

30

40

This behaves like a linked list.

Search becomes:

* O(N)

***

## 📌 BST Drawbacks

❌ Deep tree
❌ More traversal
❌ Not disk optimized
❌ One key per node
❌ Poor for huge databases

***

## 📌 BST Best Use Cases

✅ Small in-memory structures
✅ CPU/RAM-based operations
✅ Educational concepts

***

# 2️⃣ B-Tree

## 📌 Why B-Tree Introduced?

Databases needed:

✅ Fewer disk reads
✅ Smaller tree height
✅ More keys per node
✅ Better scalability

***

## 🧠 Core Idea

Instead of:

* 1 key per node

Store:

* Multiple keys per node

***

## 📦 Example

Order-3 B-Tree:

```
    [30 | 60]
   /    |    \
```

Meaning:

Left child   -> values < 30
Middle child -> 30 to 60
Right child  -> > 60

***

## 📌 Key Rules of B-Tree

### Rule 1 — Balanced Tree

All leaf nodes remain at same level.

***

### Rule 2 — Multiple Keys Per Node

Example:

\[20 | 50 | 80]

***

### Rule 3 — Sorted Keys

Keys inside node always sorted.

***

### Rule 4 — Children = Keys + 1

Example:

\[20 | 50]

Can have:

* 3 children

***

## 📌 Search Algorithm

Search 70:

Step 1:
Root:
\[30 | 60]

70 > 60

Go right.

***

Step 2:
Child:
\[70 | 80]

Found.

***

## 📌 Why B-Tree Fast?

Because:

* One node contains MANY keys

* Tree height stays small

***

## 🚨 MOST IMPORTANT

One B-Tree Node ≈ One Disk Page

***

## 📌 Insert Algorithm

Suppose max 3 keys/node.

Current node:

\[20 | 50 | 80]

Insert:
90

Overflow occurs.

***

## 📌 Split Process

Split:

\[20 | 50 | 80 | 90]

Middle promoted upward.

Result:

```
    [80]
   /    \
```

\[20 | 50] \[90]

***

## 📌 Delete Algorithm

Deletion may cause:

* Underflow

DB may:

* Borrow from sibling

* Merge nodes

* Rebalance tree

***

## 📌 B-Tree Advantages

✅ Small height
✅ Fewer disk reads
✅ Efficient inserts/deletes
✅ Balanced structure

***

## 📌 B-Tree Drawbacks

❌ Internal nodes may store actual data
❌ Range queries less efficient
❌ Sequential traversal weaker

***

# 3️⃣ B+Tree

## 📌 Why B+Tree Introduced?

B+Tree improves B-Tree specifically for databases.

***

## 🧠 Core Difference

### B-Tree

Data may exist in:

* Internal nodes

* Leaf nodes

***

### B+Tree

Actual data/index entries exist ONLY in:

* Leaf Nodes

Internal nodes are:

* Navigation only

***

## 📦 B+Tree Example

```
        [30 | 60]
       /    |    \
```

Internal nodes:

* Routing/navigation

Leaf nodes:
\[10,20]
\[30,40]
\[60,70]

***

## 📌 MOST IMPORTANT FEATURE

Leaf nodes are linked:

\[10,20] ↔ \[30,40] ↔ \[60,70]

***

## 📌 Why Leaf Linking Powerful?

Range queries become very fast.

Example:

WHERE age BETWEEN 20 AND 70

DB:

1. Finds first leaf
2. Traverses linked leaves sequentially

***

## 📌 Search Algorithm

Search 70:

1. Traverse internal nodes
2. Reach leaf node
3. Fetch actual value

***

## 📌 Insert Algorithm

Suppose:

\[1,2,3]

Insert 4:

\[1,2,3,4]

Overflow occurs.

Split:

```
     [3]
    /   \
[1,2] [3,4]
```

Leaf links:

\[1,2] ↔ \[3,4]

***

## 📌 Delete Algorithm

Deletion may cause:

* Underflow

DB handles:

* Borrow

* Merge

* Rebalancing

***

## 📌 Why Databases Love B+Tree?

✅ Very small tree height
✅ Fewer disk reads
✅ Excellent range queries
✅ Sequential traversal fast
✅ Optimized for disk/page systems
✅ Efficient inserts/deletes

***

## 🚨 MOST IMPORTANT DATABASE UNDERSTANDING

One B+Tree node ≈ One Page

Tree traversal actually means:

* Page traversal

NOT just algorithm traversal.

***

# 📌 Binary Tree vs B-Tree vs B+Tree

| Feature              | Binary Tree | B-Tree    | B+Tree     |
| -------------------- | ----------- | --------- | ---------- |
| Keys per node        | 1           | Multiple  | Multiple   |
| Tree height          | Large       | Small     | Very small |
| Disk optimized       | ❌           | ✅         | ✅✅         |
| Range queries        | Poor        | Good      | Excellent  |
| Sequential traversal | Poor        | Medium    | Excellent  |
| Leaf linking         | ❌           | ❌         | ✅          |
| DB usage             | Rare        | Sometimes | Standard   |

***

# 📌 Final Mental Model

Binary Tree:

* Small rooms

B-Tree:

* Large halls

B+Tree:

* Large halls connected with roads

***

# 📌 Ultimate Database Understanding

Database optimization =
Reducing page/block reads

B+Tree is designed specifically for:

* Fewer page reads

* Fast traversal

* Disk optimization

* Efficient range scanning

# 📚 Database Indexing — Deep Notes

# 1️⃣ What is Indexing?

## 📌 Definition

Indexing is a technique used by databases to:

* Reduce data retrieval time

* Avoid full table scans

* Optimize searching and joins

An index is a:

* Separate data structure

* Usually implemented using a B+Tree

***

## 📌 Main Goal of Indexing

Without index:

DB scans:

* Page1

* Page2

* Page3

* ...

This is called:

* Sequential Scan / Full Table Scan

Complexity:

* O(N)

***

With index:

DB directly jumps near the required data.

Complexity:

* O(log N)

***

# 2️⃣ Logical View vs Physical View

***

## 👨‍💻 User View (Logical Representation)

We see:

| id | name |
| -- | ---- |
| 1  | Aman |
| 2  | Ravi |

Looks like rows and columns.

***

## ⚙️ DBMS View (Physical Representation)

DB internally sees:

Disk
↓
Data Blocks
↓
Data Pages
↓
Rows

***

# 3️⃣ Data Pages

## 📌 What is a Data Page?

A fixed-size unit used by DBMS to store rows.

Usually:

* 8KB page

***

## 📦 Structure of Data Page

┌──────────────────┐
│ Header           │
├──────────────────┤
│ Data Rows        │
├──────────────────┤
│ Offset Array     │
└──────────────────┘

***

## 📌 Header

Stores metadata:

* Page ID

* Free space

* Transaction info

* Checksum

***

## 📌 Data Rows

Contains actual table rows.

Example:

(1, 'Aman')
(2, 'Ravi')

***

## 📌 Offset Array

Stores pointers to rows.

Helps DB:

* Access rows logically

* Even if physical row positions change

***

# 4️⃣ Data Blocks

## 📌 What is a Data Block?

Physical storage unit on disk.

Minimum I/O unit.

Disk reads:

* Blocks/pages
  NOT individual rows.

***

## 🚨 Important Understanding

Need 1 row?

Disk still loads:

* Entire page/block

***

# 📌 Biggest Database Understanding

Database optimization =
Reducing page/block reads

NOT mostly CPU optimization.

***

# 5️⃣ What is an Index Internally?

Index is:

* A separate B+Tree structure

Stored separately from actual table data.

***

## 📦 Internally Index Stores

Indexed Key + Row Location

Example:

"Aman" → (Page10, Slot2)
"Ravi" → (Page20, Slot4)

***

# 6️⃣ What is CTID (PostgreSQL)?

PostgreSQL internally identifies rows using:

(PageID, RowSlot)

Example:

(12,5)

Meaning:

* Page 12

* Row slot 5

***

# 7️⃣ B+Tree Structure in Indexing

## 📌 Internal Nodes

Contain:

* Navigation keys only

Used for:

* Routing/traversal

***

## 📌 Leaf Nodes

Contain:

* Indexed values

* Row pointers

Example:

10 → (Page5, Slot2)

***

## 📌 Leaf Node Linking

Leaf nodes linked sequentially:

\[1,2] ↔ \[3,4] ↔ \[5,6]

This makes:

* Range queries extremely fast

***

# 8️⃣ Why Databases Use B+Tree?

Because B+Tree provides:

✅ Small tree height
✅ Fewer page reads
✅ Fast inserts/deletes
✅ Sorted traversal
✅ Efficient range scans
✅ Disk optimization

***

# 9️⃣ One Node ≈ One Page

MOST IMPORTANT UNDERSTANDING.

Each B+Tree node usually maps to:

* One disk page

So tree traversal actually means:

* Page traversal

***

# 🔟 Query Execution Without Index

Query:

SELECT \* FROM users
WHERE id = 100;

***

## DB Flow

1. Read Page1
2. Check rows
3. Read Page2
4. Check rows
5. Continue...

This is:

* Sequential Scan

Very expensive for huge tables.

***

# 1️⃣1️⃣ Query Execution With Index

Query:

SELECT \* FROM users
WHERE id = 100;

***

## DB Flow

1. Traverse B+Tree
2. Reach leaf node
3. Get row location
4. Load exact data page
5. Fetch row

Very few page reads needed.

***

# 1️⃣2️⃣ Clustered Index

## 📌 Definition

Rows are physically ordered according to the index.

***

## 📌 Example

If clustered index on id:

Rows stored physically like:

1
2
3
4
5

***

## 📌 Important

Clustered index determines:

* Physical row order

Only ONE clustered index possible.

Because:

* Table can physically exist in one order only.

***

## 📌 Clustered Leaf Nodes

Leaf nodes contain:

* Actual table rows

***

## 📌 Advantages

✅ Fast range queries
✅ Better sequential reads
✅ Fewer lookups

***

## 📌 Drawbacks

❌ Page splits expensive
❌ Random inserts fragment pages

***

# 1️⃣3️⃣ Non-Clustered Index

## 📌 Definition

Separate B+Tree structure.

Does NOT change physical row order.

***

## 📌 Example

Index on name:

"Aman" → (Page10, Slot2)

***

## 📌 Leaf Nodes Store

Pointers to actual rows.

NOT full rows.

***

# 1️⃣4️⃣ How Index Helps JOINs

JOIN internally means:

Repeated lookup operation.

***

## Example

users.id = orders.user\_id

Without index:

For each user:

* Scan entire orders table

Very expensive.

***

## With Index on orders.user\_id

DB:

1. Traverses B+Tree
2. Finds matching order rows quickly
3. Loads only required pages

***

## 📌 Main Understanding

Index helps JOIN by:

* Reducing repeated searching cost

***

# 1️⃣5️⃣ Why Too Many Indexes Bad?

Every INSERT/UPDATE/DELETE must update:

* Table data

* Index1

* Index2

* Index3

***

## 📌 Problems

❌ More disk usage
❌ More memory usage
❌ Slower writes
❌ More page splits
❌ More maintenance

***

# 1️⃣6️⃣ Sequential vs Random Inserts

## Sequential IDs

1,2,3,4,5

Benefits:

* Append at end

* Minimal page splits

* Better locality

***

## Random UUIDs

A91X, ZZ12, QW88

Problems:

* Random page writes

* More fragmentation

* More page splits

***

# 1️⃣7️⃣ Range Queries

Query:

WHERE age BETWEEN 20 AND 40

***

## Why B+Tree Excellent?

Leaf nodes linked sequentially.

DB:

1. Finds first leaf
2. Sequentially traverses nearby leaves

Very efficient.

***

# 1️⃣8️⃣ Why B+Tree Better Than Hash Index?

Hash index:

* Good for exact lookup

* Bad for range queries

B+Tree:

* Supports exact lookup

* Supports range scans

* Supports sorting

* Supports ordered traversal

***

# 1️⃣9️⃣ Real Query Execution Mental Model

Query
↓
Optimizer
↓
Choose index?
↓
Traverse B+Tree pages
↓
Reach leaf node
↓
Get row location
↓
Load data page
↓
Fetch row

***

# 2️⃣0️⃣ Golden Memory Rules

Rule 1:
DB reads pages, not rows.

***

Rule 2:
Index reduces page reads.

***

Rule 3:
One B+Tree node ≈ One page.

***

Rule 4:
Internal nodes = navigation.

***

Rule 5:
Leaf nodes = indexed entries.

***

Rule 6:
Leaf links optimize range queries.

***

Rule 7:
Too many indexes slow writes.

***

Rule 8:
JOIN = repeated lookup operation.

Index speeds up lookup.

***

# 📌 Final Ultimate Mental Model

Table:
Actual data pages

Index:
Fast navigation system to data pages

B+Tree:
Disk-optimized page traversal system


# PostgreSQL Stored Procedures / Functions — Deep Notes

# What are Stored Procedures / Functions?

Stored procedures and functions are:

```text
programmable logic stored inside the database
```

Instead of writing all business logic in backend code:

* Node.js
* Java
* Python

some logic can run:

```text
inside PostgreSQL itself
```

---

# Important PostgreSQL Note

PostgreSQL primarily uses:

```text
FUNCTIONS
```

Modern PostgreSQL also supports:

```text
PROCEDURES
```

but functions are more commonly used.

---

# Core Idea

Think of database functions like:

```js
function getTotalUsers() {
   return users.length;
}
```

but implemented:

```text
inside PostgreSQL
```

---

# Why Functions Exist?

Functions help:

* reuse SQL logic
* reduce repeated queries
* centralize data operations
* improve transactional consistency
* reduce network round trips
* execute heavy data operations efficiently

---

# Real-World Use Cases

Functions are commonly used for:

* analytics
* financial calculations
* reporting
* transactional workflows
* batch processing
* reusable queries
* ETL jobs
* data cleanup
* aggregation

---

# PostgreSQL Function Syntax

```sql
CREATE OR REPLACE FUNCTION function_name()
RETURNS return_type
AS $$
BEGIN

   -- SQL logic

END;
$$ LANGUAGE plpgsql;
```

---

# Syntax Breakdown

| Part            | Meaning                        |
| --------------- | ------------------------------ |
| CREATE FUNCTION | create DB function             |
| RETURNS         | output type                    |
| BEGIN/END       | logic block                    |
| plpgsql         | PostgreSQL procedural language |

---

# Simple Function Example

# Goal

Return total number of users.

---

# Function

```sql
CREATE OR REPLACE FUNCTION get_total_users()
RETURNS INTEGER
AS $$
BEGIN

   RETURN (
      SELECT COUNT(*)
      FROM users
   );

END;
$$ LANGUAGE plpgsql;
```

---

# Calling Function

```sql
SELECT get_total_users();
```

---

# Result

```text
5
```

---

# Important Insight

Functions can:

* execute queries
* return values
* modify data
* use conditions
* use loops
* manage transactions

---

# Function Parameters

Functions can accept inputs.

---

# Example

```sql
CREATE OR REPLACE FUNCTION get_user_posts(userId BIGINT)
RETURNS INTEGER
AS $$
BEGIN

   RETURN (
      SELECT COUNT(*)
      FROM posts
      WHERE user_id = userId
   );

END;
$$ LANGUAGE plpgsql;
```

---

# Calling

```sql
SELECT get_user_posts(1);
```

---

# Meaning

```text
returns number of posts created by user 1
```

---

# Insert Function Example

Functions can also:

```text
insert/update/delete data
```

---

# Example

```sql
CREATE OR REPLACE FUNCTION create_user(
   user_name VARCHAR,
   user_email VARCHAR
)
RETURNS VOID
AS $$
BEGIN

   INSERT INTO users(name, email)
   VALUES(user_name, user_email);

END;
$$ LANGUAGE plpgsql;
```

---

# Call

```sql
SELECT create_user(
   'Avinash',
   'avi@gmail.com'
);
```

---

# RETURNS VOID

Means:

```text
function returns nothing
```

---

# Returning Tables

Functions can return:

```text
entire result sets
```

---

# Example

```sql
CREATE OR REPLACE FUNCTION get_all_users()
RETURNS TABLE(
   id BIGINT,
   name VARCHAR
)
AS $$
BEGIN

   RETURN QUERY
   SELECT users.id, users.name
   FROM users;

END;
$$ LANGUAGE plpgsql;
```

---

# Calling

```sql
SELECT * FROM get_all_users();
```

---

# Result

| id | name |
| -- | ---- |
| 1  | Avi  |
| 2  | Raj  |

---

# RETURN QUERY

Used when function returns:

```text
multiple rows
```

---

# Variables in Functions

Functions support variables.

---

# Example

```sql
DECLARE
   total_users INTEGER;
```

---

# Full Example

```sql
CREATE OR REPLACE FUNCTION get_users_count()
RETURNS INTEGER
AS $$
DECLARE
   total_users INTEGER;
BEGIN

   SELECT COUNT(*)
   INTO total_users
   FROM users;

   RETURN total_users;

END;
$$ LANGUAGE plpgsql;
```

---

# Important Concepts

| Keyword | Meaning                          |
| ------- | -------------------------------- |
| DECLARE | define variables                 |
| INTO    | store query result into variable |
| RETURN  | return value                     |

---

# Conditional Logic

Functions support:

```text
IF conditions
```

---

# Example

```sql
IF total_users > 100 THEN
   RETURN 'Large';
ELSE
   RETURN 'Small';
END IF;
```

---

# Loops

Functions support loops.

---

# FOR LOOP Example

```sql
FOR user_record IN
SELECT * FROM users
LOOP

   -- logic

END LOOP;
```

---

# WHILE LOOP

```sql
WHILE counter < 10 LOOP

   -- logic

END LOOP;
```

---

# Transactions in Functions

Functions are powerful because:

```text
multiple operations can execute atomically
```

---

# Example

Bank transfer:

* debit sender
* credit receiver
* insert transaction log

All succeed together or rollback together.

---

# Exception Handling

Functions support:

```text
try/catch style handling
```

---

# Example

```sql
BEGIN

   -- logic

EXCEPTION
   WHEN OTHERS THEN
      RAISE NOTICE 'Error occurred';

END;
```

---

# Important Keywords

| Keyword      | Meaning        |
| ------------ | -------------- |
| BEGIN        | start block    |
| END          | end block      |
| EXCEPTION    | error handling |
| RAISE NOTICE | print message  |

---

# SQL Functions vs PL/pgSQL Functions

---

# SQL Function

Simple reusable query.

---

# Example

```sql
CREATE FUNCTION get_users()
RETURNS SETOF users
AS $$
   SELECT * FROM users;
$$ LANGUAGE sql;
```

---

# PL/pgSQL Function

Supports:

* variables
* conditions
* loops
* transactions

Much more powerful.

---

# Stored Procedures in PostgreSQL

Modern PostgreSQL supports:

```sql
CREATE PROCEDURE
```

Difference:

* procedures called with `CALL`
* procedures better for transaction control

---

# Example Procedure

```sql
CREATE PROCEDURE create_simple_user(
   user_name VARCHAR
)
LANGUAGE plpgsql
AS $$
BEGIN

   INSERT INTO users(name)
   VALUES(user_name);

END;
$$;
```

---

# Call Procedure

```sql
CALL create_simple_user('Avi');
```

---

# Function vs Procedure

| Feature | Function | Procedure |
|---|---|
| returns value | yes |
| callable in SELECT | yes |
| transaction control | limited |
| called using | SELECT |

---

| Feature             | Procedure |
| ------------------- | --------- |
| returns value       | optional  |
| callable in SELECT  | no        |
| transaction control | better    |
| called using        | CALL      |

---

# Why Many Teams Prefer Functions?

Functions:

* integrate naturally with queries
* composable
* easier to reuse
* widely supported

---

# Performance Benefits

Functions can:

* reduce backend queries
* reduce network round trips
* keep data-heavy logic near DB
* optimize aggregation workflows

---

# Example

Instead of:

```text
backend makes 10 queries
```

Function can:

```text
perform everything inside DB
```

---

# Potential Problems

Heavy DB logic can create:

* debugging difficulty
* database lock-in
* deployment complexity
* harder testing
* business logic duplication

---

# Modern Backend Architecture Approach

Most modern systems:

* keep core business logic in backend
* use DB functions for:

  * analytics
  * reporting
  * aggregation
  * transactional operations

---

# Real Production Examples

Functions often power:

* dashboards
* reports
* rankings
* financial calculations
* batch jobs
* recommendation systems

---

# Function Execution Flow

```text
Application
   ↓
Call DB function
   ↓
PostgreSQL executes logic internally
   ↓
Result returned
```

---

# Important Internal Insight

Functions execute:

```text
inside PostgreSQL process
```

This avoids:

```text
extra network communication
```

---

# Security Benefits

Functions can:

* hide table complexity
* restrict direct access
* expose controlled operations

Used in:

* RBAC systems
* internal APIs

---

# Golden Mental Models

## Function

```text
database-side reusable logic
```

---

## Procedure

```text
database-side executable workflow
```

---

## RETURN QUERY

```text
return multiple rows
```

---

## DECLARE

```text
define variables
```

---

## plpgsql

```text
PostgreSQL procedural programming language
```

---

# Final One-Liner

Stored procedures/functions allow PostgreSQL to execute reusable programmable logic directly inside the database engine, enabling transactional workflows, reusable queries, and data-heavy processing close to the data itself.


# SQL Clauses — Complete One-Shot Notes

# What are SQL Clauses?

Clauses are:

```text
building blocks of SQL queries
```

Each clause performs:

```text
specific operation in query execution
```

---

# SQL Query Mental Model

```sql
SELECT columns
FROM table
WHERE condition
GROUP BY columns
HAVING condition
ORDER BY columns
LIMIT n;
```

Each line:

```text
clause
```

---

# Important SQL Execution Order

Conceptually SQL executes like:

```text
FROM
  ↓
JOIN
  ↓
WHERE
  ↓
GROUP BY
  ↓
HAVING
  ↓
SELECT
  ↓
ORDER BY
  ↓
LIMIT
```

Very important for understanding SQL.

---

# SELECT Clause

# Purpose

Choose:

```text
which columns to return
```

---

# Example

```sql
SELECT name, email
FROM users;
```

---

# Result

| name | email                                 |
| ---- | ------------------------------------- |
| Avi  | [avi@gmail.com](mailto:avi@gmail.com) |

---

# SELECT *

Returns:

```text
all columns
```

---

# Example

```sql
SELECT *
FROM users;
```

---

# Important Insight

SELECT happens:

```text
after filtering/grouping
```

not first.

---

# Aliases (AS)

Rename columns temporarily.

---

# Example

```sql
SELECT name AS user_name
FROM users;
```

---

# FROM Clause

# Purpose

Specifies:

```text
source table
```

---

# Example

```sql
FROM users
```

---

# Important Insight

FROM starts query execution.

Database first determines:

```text
where data comes from
```

---

# WHERE Clause

# Purpose

Filters:

```text
individual rows
```

before grouping.

---

# Example

```sql
SELECT *
FROM users
WHERE age > 18;
```

---

# Operators

| Operator | Meaning       |
| -------- | ------------- |
| =        | equal         |
| !=       | not equal     |
| >        | greater       |
| <        | smaller       |
| >=       | greater/equal |
| <=       | smaller/equal |

---

# AND / OR

```sql
WHERE age > 18
AND city = 'Mumbai'
```

---

# LIKE

Pattern matching.

---

# Example

```sql
WHERE name LIKE 'A%'
```

Starts with A.

---

# IN

Multiple matching values.

---

# Example

```sql
WHERE city IN ('Mumbai', 'Delhi')
```

---

# BETWEEN

Range filtering.

---

# Example

```sql
WHERE age BETWEEN 18 AND 30
```

---

# IS NULL

```sql
WHERE deleted_at IS NULL
```

---

# Important Insight

WHERE filters:

```text
rows BEFORE grouping
```

---

# ORDER BY Clause

# Purpose

Sort result rows.

---

# Example

```sql
SELECT *
FROM users
ORDER BY name;
```

---

# ASC / DESC

| Keyword | Meaning    |
| ------- | ---------- |
| ASC     | ascending  |
| DESC    | descending |

---

# Example

```sql
ORDER BY created_at DESC
```

Newest first.

---

# Multi-Column Sorting

```sql
ORDER BY city, age DESC
```

---

# Important Insight

Sorting can become:

```text
expensive operation
```

on huge datasets.

Indexes can optimize ORDER BY.

---

# LIMIT Clause

# Purpose

Restrict number of rows returned.

---

# Example

```sql
SELECT *
FROM users
LIMIT 10;
```

---

# OFFSET Clause

# Purpose

Skip rows.

---

# Example

```sql
SELECT *
FROM users
LIMIT 10 OFFSET 20;
```

---

# Pagination Example

Page 1:

```sql
LIMIT 10 OFFSET 0
```

Page 2:

```sql
LIMIT 10 OFFSET 10
```

---

# Important Production Insight

Large OFFSET can become:

```text
slow
```

because DB still scans skipped rows.

Modern systems often use:

```text
cursor pagination
```

instead.

---

# DISTINCT Clause

# Purpose

Remove duplicate rows.

---

# Example

```sql
SELECT DISTINCT city
FROM users;
```

---

# GROUP BY Clause

# Purpose

Groups rows into categories.

Usually used with:

* COUNT
* SUM
* AVG
* MIN
* MAX

---

# Example

```sql
SELECT city, COUNT(*)
FROM users
GROUP BY city;
```

---

# Meaning

Rows grouped:

```text
city-wise
```

---

# Example Result

| city   | count |
| ------ | ----- |
| Mumbai | 5     |
| Delhi  | 3     |

---

# Important Insight

GROUP BY transforms:

```text
many rows → grouped summaries
```

---

# Aggregate Functions

| Function | Purpose   |
| -------- | --------- |
| COUNT    | row count |
| SUM      | total     |
| AVG      | average   |
| MIN      | minimum   |
| MAX      | maximum   |

---

# Example

```sql
SELECT AVG(price)
FROM products;
```

---

# HAVING Clause

# Purpose

Filters:

```text
grouped data
```

after GROUP BY.

---

# Example

```sql
SELECT city, COUNT(*)
FROM users
GROUP BY city
HAVING COUNT(*) > 5;
```

---

# Important Difference

| Clause | Filters |
| ------ | ------- |
| WHERE  | rows    |
| HAVING | groups  |

---

# Why HAVING Exists?

Because:

```text
WHERE cannot use aggregate functions
```

---

# Invalid

```sql
WHERE COUNT(*) > 5
```

---

# Valid

```sql
HAVING COUNT(*) > 5
```

---

# JOIN Clauses

# INNER JOIN

Returns:

```text
matching rows only
```

---

# LEFT JOIN

Returns:

```text
all left rows
+
matching right rows
```

---

# RIGHT JOIN

Returns:

```text
all right rows
+
matching left rows
```

---

# FULL OUTER JOIN

Returns:

```text
all rows from both tables
```

---

# CROSS JOIN

Returns:

```text
cartesian product
```

Every row with every row.

---

# UNION Clause

# Purpose

Combine query results vertically.

---

# Example

```sql
SELECT name FROM employees

UNION

SELECT name FROM customers;
```

---

# UNION vs UNION ALL

| Clause    | Duplicate Handling |
| --------- | ------------------ |
| UNION     | removes duplicates |
| UNION ALL | keeps duplicates   |

---

# Subqueries

# Purpose

Query inside another query.

---

# Example

```sql
SELECT *
FROM users
WHERE id IN (
   SELECT user_id
   FROM orders
);
```

---

# EXISTS Clause

# Purpose

Checks:

```text
whether matching rows exist
```

---

# Example

```sql
SELECT *
FROM users u
WHERE EXISTS (
   SELECT 1
   FROM orders o
   WHERE o.user_id = u.id
);
```

---

# Important Insight

EXISTS often:

```text
faster than IN
```

for large datasets.

---

# CTE (WITH Clause)

# Purpose

Creates:

```text
temporary named query
```

Makes SQL readable.

---

# Example

```sql
WITH active_users AS (
   SELECT *
   FROM users
   WHERE is_active = true
)

SELECT *
FROM active_users;
```

---

# Benefits

* readability
* modular queries
* reusable intermediate results

---

# Window Functions

# Purpose

Perform calculations:

```text
across related rows
without collapsing rows
```

---

# Example

```sql
SELECT
   name,
   salary,
   RANK() OVER (
      ORDER BY salary DESC
   )
FROM employees;
```

---

# Important Difference

| GROUP BY       | Window Function |
| -------------- | --------------- |
| collapses rows | keeps rows      |

---

# Common Window Functions

| Function   | Purpose              |
| ---------- | -------------------- |
| RANK       | ranking              |
| ROW_NUMBER | unique row numbering |
| SUM OVER   | running totals       |
| AVG OVER   | moving averages      |

---

# CASE Clause

# Purpose

Conditional logic inside queries.

---

# Example

```sql
SELECT
   name,

   CASE
      WHEN age >= 18 THEN 'Adult'
      ELSE 'Minor'
   END AS category

FROM users;
```

---

# EXISTS vs JOIN

| EXISTS          | JOIN                  |
| --------------- | --------------------- |
| existence check | combine data          |
| often faster    | returns combined rows |

---

# Important SQL Optimization Insights

---

# WHERE Before GROUP BY

Always filter early if possible.

---

# SELECT Specific Columns

Avoid:

```sql
SELECT *
```

in production APIs.

---

# Indexes Help

Indexes improve:

* WHERE
* JOIN
* ORDER BY

---

# LIMIT Helps

Avoid returning:

```text
millions of rows
```

---

# SQL Query Flow Mental Model

```text
1. FROM/JOIN → build row set
2. WHERE → filter rows
3. GROUP BY → group rows
4. HAVING → filter groups
5. SELECT → choose columns
6. ORDER BY → sort
7. LIMIT → restrict output
```

---

# Real Backend Examples

---

# Dashboard

Uses:

* GROUP BY
* COUNT
* SUM

---

# Feed APIs

Uses:

* ORDER BY
* LIMIT
* OFFSET

---

# Analytics

Uses:

* Window functions
* CTEs
* Aggregates

---

# Complex Reporting

Uses:

* subqueries
* EXISTS
* joins
* CTEs

---

# Golden Mental Models

## WHERE

```text
row filtering
```

---

## GROUP BY

```text
group rows into categories
```

---

## HAVING

```text
filter grouped data
```

---

## ORDER BY

```text
sort rows
```

---

## LIMIT

```text
restrict output size
```

---

## CTE

```text
temporary named query
```

---

## Window Function

```text
analytics without collapsing rows
```

---

# Final One-Liner

SQL clauses are composable building blocks that progressively transform, filter, aggregate, sort, and shape data into the final query result.


# PostgreSQL Triggers — Short Deep-Dive Notes

# What is a Trigger?

A trigger is:

```text
automatic database logic
```

that executes when a database event happens.

---

# Trigger Mental Model

```text
DB Event Happens
   ↓
Trigger Fires Automatically
   ↓
Trigger Function Executes
```

---

# Trigger Events

| Event  | Meaning               |
| ------ | --------------------- |
| INSERT | new row inserted      |
| UPDATE | existing row modified |
| DELETE | row removed           |

---

# Core Purpose

Triggers automate:

```text
database-side reactions
```

without backend manually handling them.

---

# Trigger Architecture

Triggers require:

```text
1. Trigger Function
2. Trigger Binding
```

---

# Trigger Function

Contains:

```text
actual logic
```

Example:

```sql
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER
AS $$
BEGIN

   NEW.updated_at = NOW();

   RETURN NEW;

END;
$$ LANGUAGE plpgsql;
```

---

# Trigger Binding

Attaches trigger to table event.

Example:

```sql
CREATE TRIGGER set_updated_at
BEFORE UPDATE
ON users
FOR EACH ROW
EXECUTE FUNCTION update_updated_at();
```

---

# Real-World Example

# Auto Updating updated_at

Whenever row updates:

```text
updated_at automatically changes
```

Backend no longer needs:

```sql
updated_at = NOW()
```

manually.

---

# Trigger Flow Example

Query:

```sql
UPDATE users
SET name = 'Avi'
WHERE id = 1;
```

Internal Flow:

```text
UPDATE starts
   ↓
trigger fires
   ↓
NEW.updated_at = NOW()
   ↓
row saved
```

---

# BEFORE vs AFTER Triggers

| Type   | When Executes       |
| ------ | ------------------- |
| BEFORE | before DB operation |
| AFTER  | after DB operation  |

---

# BEFORE Trigger Use Cases

* validation
* modify incoming row
* timestamps

---

# AFTER Trigger Use Cases

* audit logs
* analytics
* notifications
* history tracking

---

# FOR EACH ROW

Means:

```text
trigger runs for every affected row
```

---

# Example

If UPDATE affects:

```text
100 rows
```

trigger executes:

```text
100 times
```

---

# OLD and NEW

| Keyword | Meaning                |
| ------- | ---------------------- |
| OLD     | previous row state     |
| NEW     | incoming/new row state |

---

# Example

Before update:

| id | name |
| -- | ---- |
| 1  | Raj  |

After update:

| id | name |
| -- | ---- |
| 1  | Avi  |

---

# Trigger Access

```text
OLD.name = Raj
NEW.name = Avi
```

---

# INSERT Trigger

Only:

```text
NEW
```

exists.

---

# DELETE Trigger

Only:

```text
OLD
```

exists.

---

# UPDATE Trigger

Both:

```text
OLD and NEW
```

exist.

---

# Common Real-World Trigger Use Cases

---

# 1. updated_at Automation

Most common trigger.

---

# 2. Audit Logs

Automatically store:

* who updated
* who deleted
* previous values

---

# 3. Analytics Counters

Example:

```text
new comment inserted
→ increment post.comment_count
```

---

# 4. Soft Deletes

Instead of DELETE:

```text
mark deleted_at timestamp
```

---

# 5. Fraud Detection

Large transaction:

```text
automatically flag suspicious activity
```

---

# Important Insight

Triggers execute:

```text
inside PostgreSQL engine
```

No backend/API call required.

---

# Trigger Benefits

* automatic enforcement
* centralized DB behavior
* consistency
* reduced backend duplication
* infrastructure automation

---

# Trigger Dangers

Triggers can:

* hide logic
* slow writes
* create recursion
* complicate debugging

---

# Example Dangerous Trigger Chain

```text
trigger updates another table
that fires another trigger
```

Can create:

```text
infinite loops
```

---

# Performance Insight

Triggers add:

```text
extra work during writes
```

Especially dangerous on:

* massive batch updates
* high-write systems

---

# Senior Engineer Recommendation

Triggers are GREAT for:

* timestamps
* audit logs
* analytics counters
* infrastructure-level automation

Avoid using triggers for:

* large business workflows
* application orchestration
* complex backend logic

---

# Trigger vs Stored Procedure

| Feature | Trigger | Stored Procedure |
|---|---|
| automatic | yes |
| manually callable | no |
| tied to DB events | yes |

---

| Feature           | Stored Procedure |
| ----------------- | ---------------- |
| automatic         | no               |
| manually callable | yes              |
| tied to DB events | no               |

---

# Golden Mental Models

## Trigger

```text
automatic DB event listener
```

---

## Trigger Function

```text
logic executed automatically
```

---

## BEFORE Trigger

```text
modify/prevent operation
```

---

## AFTER Trigger

```text
react after operation completes
```

---

## NEW

```text
incoming row state
```

---

## OLD

```text
previous row state
```

---

# Final One-Liner

Triggers automatically execute database-side logic in response to INSERT, UPDATE, or DELETE events, enabling automation, consistency, and infrastructure-level behavior inside PostgreSQL itself.

# SQL Revision Notes — Complete Structured Summary

# PHASE 1 — Database Fundamentals

# What is a Database?

A database is:

```text id="8w1ydr"
structured storage system
```

used to store, manage, and retrieve data efficiently.

---

# Tables

Tables store:

```text id="mwdcf2"
rows and columns
```

Example:

* users
* orders
* products

---

# Rows

Each row represents:

```text id="l0n3al"
one record/entity
```

Example:

```text id="a6xw7r"
one user
```

---

# Columns

Columns define:

```text id="8rpxkp"
data structure/schema
```

Example:

* id
* name
* email

---

# Storage Thinking

Data is stored in:

```text id="b8uwu0"
bytes
```

---

# Byte Basics

```text id="gf7m9h"
1 byte = 8 bits
```

Character:

```text id="tvhl7w"
A
```

ASCII:

```text id="fktlb4"
65
```

Stored as binary bits.

---

# PHASE 2 — Datatypes

# Integer Types

| Type     | Storage |
| -------- | ------- |
| SMALLINT | 2 bytes |
| INTEGER  | 4 bytes |
| BIGINT   | 8 bytes |

---

# SERIAL

```text id="s9v6n8"
auto increment integer
```

---

# BIGSERIAL

```text id="53j4z4"
auto increment bigint
```

---

# DECIMAL / NUMERIC

Used for:

```text id="epgv91"
precise calculations
```

Especially:

* money
* finance

---

# FLOAT / DOUBLE

Approximate floating point numbers.

Can create:

```text id="w7qtwq"
precision errors
```

---

# VARCHAR

Variable length string.

---

# TEXT

Unlimited length string.

Used for:

* blogs
* descriptions

---

# TIMESTAMP

Date + time storage.

---

# TIMESTAMPTZ

Timezone-aware timestamps.

Recommended for backend systems.

---

# UUID

Globally unique identifiers.

Used in:

* distributed systems
* microservices

---

# JSONB

Optimized binary JSON storage.

Supports:

* indexing
* fast querying

---

# PHASE 3 — Normalization

# 1NF

```text id="7mpj4u"
atomic values only
```

No arrays/multiple values in single cell.

---

# 2NF

```text id="ng3e5n"
remove partial dependencies
```

Non-key columns should depend on:

```text id="x50vv1"
full composite key
```

---

# 3NF

```text id="ttxr4j"
remove transitive dependencies
```

Non-key columns should not depend on:

```text id="mllyhc"
other non-key columns
```

---

# BCNF

Every determinant must be:

```text id="ph0suj"
candidate key
```

---

# Candidate Key

Column(s) that can uniquely identify rows.

---

# PHASE 4 — Relationships

# Primary Key

Uniquely identifies rows.

Automatically:

```text id="8x0dz0"
UNIQUE + NOT NULL
```

---

# Foreign Key

Enforces:

```text id="zib77q"
valid relationships
```

between tables.

---

# Referential Integrity

Relationships between tables must remain:

```text id="fyx7mg"
valid and consistent
```

---

# One-to-One Relationship

Example:

```text id="8fdg5v"
users ↔ profiles
```

Implemented using:

```text id="7y3z7e"
PRIMARY KEY + FOREIGN KEY
```

---

# One-to-Many Relationship

Example:

```text id="9h2l0i"
users → orders
```

---

# PHASE 5 — Constraints

# UNIQUE

Prevents duplicate values.

---

# NOT NULL

Value is mandatory.

---

# CHECK

Custom validation rules.

Example:

```sql id="knrj51"
CHECK(age >= 18)
```

---

# DEFAULT

Automatic fallback value.

Example:

```sql id="n5c7hk"
DEFAULT NOW()
```

---

# CASCADE

Automatic relational cleanup.

Example:

```text id="1qz5g3"
delete parent
→ delete children
```

---

# PHASE 6 — Core SQL Clauses

# SELECT

Choose columns to return.

---

# FROM

Choose source table.

---

# WHERE

Filters:

```text id="jlwmad"
rows
```

before grouping.

---

# ORDER BY

Sort rows.

---

# LIMIT

Restrict output size.

---

# OFFSET

Skip rows.

Used in pagination.

---

# DISTINCT

Remove duplicate rows.

---

# PHASE 7 — JOINS

# INNER JOIN

Returns:

```text id="jwlmae"
matching rows only
```

---

# LEFT JOIN

Returns:

```text id="jwlmaf"
all left rows
+
matching right rows
```

---

# RIGHT JOIN

Returns:

```text id="jwlmag"
all right rows
+
matching left rows
```

---

# FULL OUTER JOIN

Returns:

```text id="jwlmah"
all rows from both tables
```

---

# CROSS JOIN

Returns:

```text id="jwlmai"
cartesian product
```

Every row with every row.

---

# SELF JOIN

Table joins with itself.

Used for:

* manager hierarchy
* categories
* threaded comments

---

# Join Internal Mental Model

Conceptually:

```js id="jwlmaj"
for row in tableA:
    for row in tableB:
```

DB compares rows and creates combined rows.

---

# PHASE 8 — Aggregation

# GROUP BY

Groups rows into:

```text id="jwlmak"
buckets/categories
```

---

# Aggregate Functions

| Function | Purpose   |
| -------- | --------- |
| COUNT    | row count |
| SUM      | total     |
| AVG      | average   |
| MIN      | minimum   |
| MAX      | maximum   |

---

# HAVING

Filters:

```text id="jwlmal"
groups
```

after GROUP BY.

---

# WHERE vs HAVING

| WHERE        | HAVING         |
| ------------ | -------------- |
| filters rows | filters groups |

---

# GROUP BY Mental Model

```text id="jwlmam"
many rows
→ grouped bucket
→ summarized result
```

---

# PHASE 9 — Migrations & Seeding

# Migration

Version-controlled:

```text id="jwlman"
database schema changes
```

Examples:

* CREATE TABLE
* ALTER TABLE

---

# Seeding

Insert:

```text id="jwlmao"
initial/sample/default data
```

---

# Typical Structure

```text id="jwlmap"
migrations/
seeds/
```

---

# PHASE 10 — Stored Procedures / Functions

# Functions

Reusable database-side logic.

---

# RETURNS

Defines output type.

---

# RETURNS SETOF

Returns:

```text id="jwlmaq"
multiple rows
```

---

# RETURN QUERY

Used for returning query results.

---

# Variables

Defined using:

```sql id="jwlmar"
DECLARE
```

---

# Conditions

```sql id="jwlmas"
IF ... THEN
```

---

# Loops

```sql id="jwlmat"
FOR LOOP
```

---

# Important Insight

PostgreSQL optimized for:

```text id="jwlmau"
set-based SQL operations
```

NOT procedural row-by-row loops.

---

# PHASE 11 — Triggers

# Trigger

Automatic database event listener.

---

# Trigger Events

* INSERT
* UPDATE
* DELETE

---

# Trigger Function

Contains logic executed automatically.

---

# BEFORE Trigger

Runs before operation.

---

# AFTER Trigger

Runs after operation.

---

# NEW

Incoming row state.

---

# OLD

Previous row state.

---

# Common Trigger Use Cases

* updated_at automation
* audit logs
* analytics counters

---

# Trigger Mental Model

```text id="jwlmav"
DB event
   ↓
trigger fires
   ↓
function executes automatically
```

---

# PHASE 12 — SQL Query Execution Flow

Conceptual SQL execution order:

```text id="jwlmaw"
FROM
 ↓
JOIN
 ↓
WHERE
 ↓
GROUP BY
 ↓
HAVING
 ↓
SELECT
 ↓
ORDER BY
 ↓
LIMIT
```

---

# Important Insight

SQL is:

```text id="jwlmax"
data transformation pipeline
```

---

# PHASE 13 — Database Engineering Thinking

# Datatype Choice Matters

Impacts:

* storage
* RAM
* indexes
* performance

---

# Relational Databases

Relational DBs are:

```text id="jwlmay"
relationship management systems
```

not just storage systems.

---

# Constraints

Protect database integrity even if:

* backend fails
* developers make mistakes

---

# GROUP BY

Changes thinking from:

```text id="jwlmaz"
rows → buckets/groups
```

---

# Set-Based SQL

Best performance comes from:

```text id="jwlmb0"
set operations
```

instead of row-by-row processing.

---

# Golden Mental Models

## WHERE

```text id="jwlmb1"
filter rows
```

---

## GROUP BY

```text id="jwlmb2"
create buckets/groups
```

---

## HAVING

```text id="jwlmb3"
filter buckets/groups
```

---

## JOIN

```text id="jwlmb4"
combine related rows
```

---

## Trigger

```text id="jwlmb5"
automatic DB event listener
```

---

## Function

```text id="jwlmb6"
reusable DB-side logic
```

---

## Referential Integrity

```text id="jwlmb7"
relationships must stay valid
```

---

# Final One-Liner

SQL and PostgreSQL together form a relational data processing system that stores structured data, enforces relationships and integrity, and transforms data efficiently through declarative queries and database-side logic.

#Advanced SQL Concepts

# 🧠 Advanced SQL — Complete Notes (Phase 1)

# 📌 Why Advanced SQL Matters

Advanced SQL is heavily used in:

* Backend Engineering
* Analytics Systems
* Dashboards
* Reporting
* Fintech
* SaaS Platforms
* Data Pipelines
* Interviews
* Production Debugging

These concepts separate:

* junior developers
  from
* senior engineers

---

# 🧠 Advanced SQL Mental Model

Basic SQL:

```sql
SELECT * FROM users;
```

Advanced SQL:

```sql
Find top customers,
latest orders,
running totals,
city-wise rankings,
analytics reports,
fraud detection patterns
```

Advanced SQL focuses on:

* data relationships
* aggregation
* performance
* scalability
* analytics

---

# 📦 Sample Database

## users

| id | name    | city   |
| -- | ------- | ------ |
| 1  | Avinash | Pune   |
| 2  | Rahul   | Mumbai |
| 3  | Neha    | Pune   |

---

## orders

| id  | user_id | amount | status    | created_at |
| --- | ------- | ------ | --------- | ---------- |
| 101 | 1       | 500    | completed | 2026-01-01 |
| 102 | 1       | 700    | failed    | 2026-01-03 |
| 103 | 2       | 300    | completed | 2026-01-02 |
| 104 | 3       | 900    | completed | 2026-01-04 |

---

# 🔥 1. SUBQUERIES

# 🧠 Definition

A query inside another query.

```sql
SELECT ...
FROM (
    SELECT ...
)
```

SQL executes:

1. Inner query first
2. Then outer query

---

# 🧠 Real World Analogy

Imagine HR asks:

> “Employees whose salary is above company average.”

Database first calculates:

* company average salary

Then:

* compares each employee salary

This is subquery behavior.

---

# 🔥 Types of Subqueries

1. Scalar Subquery
2. Multi-row Subquery
3. Correlated Subquery

---

# ✅ Scalar Subquery

Returns:

* single row
* single column

Example:

```sql
SELECT AVG(amount)
FROM orders;
```

---

# ✅ Example — Orders Above Average

```sql
SELECT *
FROM orders
WHERE amount >
(
    SELECT AVG(amount)
    FROM orders
);
```

---

# 🧠 Execution Flow

Inner query:

```sql
SELECT AVG(amount)
FROM orders;
```

Suppose result:

```sql
600
```

Outer query becomes:

```sql
SELECT *
FROM orders
WHERE amount > 600;
```

---

# ✅ IN Subquery

Used for:

* matching values from another query

Example:

```sql
SELECT *
FROM users
WHERE id IN (
    SELECT user_id
    FROM orders
);
```

---

# 🧠 Execution

Inner query returns:

```sql
1
1
2
3
```

Outer query:

```sql
WHERE id IN (1,2,3)
```

---

# 🔥 Correlated Subquery

Most important subquery type.

---

# 🧠 Definition

Inner query depends on outer query row.

Meaning:

* subquery executes repeatedly
* once per outer row

---

# ✅ Example

Find users whose spending > 1000

```sql
SELECT *
FROM users u
WHERE (
    SELECT SUM(amount)
    FROM orders o
    WHERE o.user_id = u.id
) > 1000;
```

---

# 🧠 Internal Execution

For each user:

* database runs subquery again

Example:

```sql
user_id = 1
```

Subquery:

```sql
SELECT SUM(amount)
FROM orders
WHERE user_id = 1;
```

Result:

```sql
1200
```

Condition passes.

---

# ⚠️ Correlated Subquery Drawbacks

Can become expensive because:

* repeated execution
* large scans
* nested loops

Complexity may become:

```text
O(N²)
```

---

# ✅ Senior Optimization Approach

Senior engineers often replace correlated subqueries with:

* JOINs
* CTEs
* Window Functions

for better performance.

---

# 🔥 2. EXISTS

One of the most important optimization concepts.

---

# 🧠 Definition

Checks whether:

* matching row exists

Returns:

* TRUE
* FALSE

---

# ✅ Example

Users who placed at least one order.

```sql
SELECT *
FROM users u
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.user_id = u.id
);
```

---

# 🧠 Why SELECT 1?

Because EXISTS only checks:

```text
Does row exist?
```

Actual selected value does not matter.

These are equivalent:

```sql
SELECT 1
SELECT *
SELECT 'hello'
```

---

# 🧠 EXISTS Optimization

Database stops searching immediately after:

```text
first matching row
```

Very efficient.

---

# 🔥 EXISTS vs IN

---

# IN

```sql
SELECT *
FROM users
WHERE id IN (
    SELECT user_id
    FROM orders
);
```

---

# EXISTS

```sql
SELECT *
FROM users u
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.user_id = u.id
);
```

---

# 🧠 Difference

| IN                     | EXISTS                       |
| ---------------------- | ---------------------------- |
| Builds full set        | Stops early                  |
| Slower on huge data    | More scalable                |
| Better for small lists | Better for correlated checks |

---

# 🧠 Semi Join

EXISTS internally often becomes:

```text
SEMI JOIN
```

Meaning:

* only checks existence
* avoids unnecessary row duplication

Very important DB optimization concept.

---

# 🔥 3. CTEs (WITH)

Senior engineers heavily use CTEs.

---

# 🧠 Problem Without CTE

Nested queries become unreadable.

Example:

```sql
SELECT ...
FROM (
    SELECT ...
    FROM (
        SELECT ...
    )
)
```

Hard to:

* debug
* maintain
* optimize

---

# ✅ CTE Solution

```sql
WITH order_totals AS (
    SELECT user_id,
           SUM(amount) total
    FROM orders
    GROUP BY user_id
)

SELECT *
FROM order_totals;
```

---

# 🧠 Mental Model

CTE =

```text
Temporary named result set
```

Like variables in programming.

---

# ✅ Real Example

Users spending > 1000

```sql
WITH spending AS (
    SELECT user_id,
           SUM(amount) total
    FROM orders
    GROUP BY user_id
)

SELECT u.name,
       s.total
FROM users u
JOIN spending s
ON u.id = s.user_id
WHERE s.total > 1000;
```

---

# 🧠 Benefits of CTEs

* readable
* modular
* reusable
* maintainable
* easy debugging
* analytics friendly

---

# 🔥 Recursive CTE

Used for:

* tree structures
* hierarchies
* graph traversal

---

# ✅ Example

Employee hierarchy.

```sql
WITH RECURSIVE emp_tree AS (

    SELECT id,
           name,
           manager_id
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT e.id,
           e.name,
           e.manager_id
    FROM employees e
    JOIN emp_tree et
    ON e.manager_id = et.id
)

SELECT *
FROM emp_tree;
```

---

# 🧠 Real Use Cases

Recursive CTEs are used in:

* org charts
* folder trees
* comment threads
* category hierarchies
* social graphs

---

# 🔥 4. WINDOW FUNCTIONS

Most important advanced SQL topic.

This is where SQL becomes powerful.

---

# 🧠 Traditional GROUP BY Problem

Example:

```sql
SELECT city,
       SUM(amount)
FROM orders
GROUP BY city;
```

Problem:

* row-level details are lost

---

# 🧠 Window Functions Solution

Window functions:

* keep original rows
* AND calculate aggregates

---

# 🧠 Syntax

```sql
FUNCTION() OVER (
    PARTITION BY ...
    ORDER BY ...
)
```

---

# 🔥 ROW_NUMBER()

Assigns unique sequence.

---

# ✅ Example

```sql
SELECT *,
       ROW_NUMBER() OVER(
           ORDER BY amount DESC
       ) as rn
FROM orders;
```

---

# 🧠 Output

| amount | rn |
| ------ | -- |
| 900    | 1  |
| 700    | 2  |
| 500    | 3  |

---

# 🔥 RANK()

Handles ties.

```sql
RANK() OVER(
    ORDER BY amount DESC
)
```

---

# 🧠 Example

| amount | rank |
| ------ | ---- |
| 900    | 1    |
| 700    | 2    |
| 700    | 2    |
| 500    | 4    |

Notice:

* gap exists

---

# 🔥 DENSE_RANK()

No gaps.

---

# 🧠 Example

| amount | dense_rank |
| ------ | ---------- |
| 900    | 1          |
| 700    | 2          |
| 700    | 2          |
| 500    | 3          |

---

# 🔥 PARTITION BY

Most important concept.

---

# 🧠 Mental Model

```text
Create mini-groups without collapsing rows
```

---

# ✅ Example

Rank users inside each city.

```sql
SELECT *,
       RANK() OVER(
           PARTITION BY city
           ORDER BY amount DESC
       ) as city_rank
FROM orders o
JOIN users u
ON o.user_id = u.id;
```

---

# 🧠 Visualization

Pune:

```text
900 -> rank 1
500 -> rank 2
```

Mumbai:

```text
300 -> rank 1
```

---

# 🔥 Running Totals

Used in:

* finance
* dashboards
* revenue analytics

---

# ✅ Example

```sql
SELECT created_at,
       amount,
       SUM(amount) OVER(
           ORDER BY created_at
       ) as running_total
FROM orders;
```

---

# 🧠 Output

| date | amount | running_total |
| ---- | ------ | ------------- |
| Jan1 | 500    | 500           |
| Jan2 | 300    | 800           |
| Jan3 | 700    | 1500          |

---

# 🔥 Moving Average

Very important analytics concept.

---

# ✅ Example

```sql
SELECT created_at,
       amount,
       AVG(amount) OVER(
           ORDER BY created_at
           ROWS BETWEEN 2 PRECEDING
           AND CURRENT ROW
       ) as moving_avg
FROM orders;
```

---

# 🧠 Meaning

For each row:

* current row
* previous 2 rows
* calculate average

---

# 🧠 Window Function Use Cases

Used in:

* leaderboards
* latest record selection
* analytics
* deduplication
* rankings
* cohort analysis
* revenue reports
* fraud systems

---

# 🔥 Interview Questions

Very common questions:

1. Nth highest salary
2. Top N per department
3. Latest order per user
4. Duplicate records
5. Running totals
6. Consecutive days problem

---

# 🔥 Senior SQL Thinking

Junior engineer thinks:

```text
How to write query?
```

Senior engineer thinks:

```text
How database executes query internally?
```

---

# 🧠 Always Think About

* index usage
* full table scan
* sorting cost
* nested loops
* hash joins
* memory usage
* scalability
* execution plan

---

# 🔥 Important SQL Concepts To Learn Next

1. JOIN Deep Dive
2. Query Execution Plans
3. Indexing
4. Composite Indexes
5. Transactions
6. Isolation Levels
7. Locks & Deadlocks
8. Query Optimization
9. Partitioning
10. Sharding
11. OLTP vs OLAP
12. Database Internals

---

# 🚀 Key Takeaway

Master these 3:

* EXISTS
* CTEs
* Window Functions

and your SQL level jumps massively.

These concepts are heavily used in:

* backend engineering
* analytics
* system design
* production debugging
* real-world SaaS products
* senior interviews


# PostgreSQL Row Level Security (RLS) — Notes

## What is RLS?

Row Level Security (RLS) is a PostgreSQL feature that controls which rows a user can access in a table.

It acts like an automatic invisible `WHERE` clause enforced by the database itself.

---

# Core Idea

Without RLS:

```sql
SELECT * FROM orders;
```

returns all rows unless the developer manually filters data.

With RLS:

PostgreSQL automatically applies filtering rules internally.

Example internal behavior:

```sql
SELECT *
FROM orders
WHERE user_id = current_user_id;
```

---

# Why RLS is Important

RLS provides:

* Centralized authorization
* Better security
* Protection against accidental data leaks
* Cleaner backend code
* Strong multi-tenant isolation

---

# Traditional Authorization vs RLS

## Traditional Approach

Backend manually filters rows:

```sql
SELECT *
FROM orders
WHERE user_id = 101;
```

Risk:

* Developers may forget filters
* Security bugs can happen

---

## RLS Approach

Backend can safely execute:

```sql
SELECT * FROM orders;
```

PostgreSQL automatically filters rows based on policies.

---

# Basic RLS Setup

## Step 1 — Create Table

```sql
CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    user_id INT,
    product TEXT
);
```

---

## Step 2 — Insert Data

```sql
INSERT INTO orders(user_id, product)
VALUES
(101, 'iPhone'),
(102, 'Shoes'),
(101, 'MacBook');
```

---

## Step 3 — Enable RLS

```sql
ALTER TABLE orders
ENABLE ROW LEVEL SECURITY;
```

---

## Step 4 — Create Policy

```sql
CREATE POLICY orders_policy
ON orders
FOR SELECT
USING (
    user_id = current_setting('app.current_user_id', true)::INT
);
```

---

## Step 5 — Set Session Variable

```sql
SET app.current_user_id = '101';
```

---

## Step 6 — Query

```sql
SELECT * FROM orders;
```

Result:

Only rows belonging to user `101` are returned.

---

# Important Clauses

## USING

Controls which rows are visible for:

* SELECT
* UPDATE
* DELETE

Example:

```sql
USING (user_id = current_user_id)
```

---

## WITH CHECK

Controls which rows can be:

* INSERTED
* UPDATED

Example:

```sql
WITH CHECK (user_id = current_user_id)
```

---

# Types of Policies

## SELECT Policy

```sql
FOR SELECT
```

Controls read access.

---

## INSERT Policy

```sql
FOR INSERT
WITH CHECK (...)
```

Controls row creation.

---

## UPDATE Policy

```sql
FOR UPDATE
USING (...)
```

Controls updates.

---

## DELETE Policy

```sql
FOR DELETE
USING (...)
```

Controls deletion.

---

# Superuser Behavior

PostgreSQL superusers bypass RLS completely.

Example:

* `postgres` user ignores RLS policies.

This is why testing RLS with a superuser often returns all rows.

---

# Correct Production Practice

Applications should use a dedicated non-superuser role.

Example roles:

* postgres → admin only
* app_user → application queries
* readonly_user → analytics
* migration_user → schema migrations

---

# FORCE ROW LEVEL SECURITY

```sql
ALTER TABLE orders
FORCE ROW LEVEL SECURITY;
```

Forces table owners to obey RLS.

However:

* superusers still bypass RLS

---

# Connection Pooling Consideration

When using connection pools:

Use:

```sql
SET LOCAL
```

inside transactions.

Example:

```sql
BEGIN;

SET LOCAL app.current_user_id = '101';

SELECT * FROM orders;

COMMIT;
```

This prevents user context leakage between reused connections.

---

# Performance Considerations

RLS itself is not usually slow.

Performance mainly depends on:

* indexing
* policy complexity
* query structure

---

# Best Practices

## 1. Index Policy Columns

Example:

```sql
CREATE INDEX idx_orders_user_id
ON orders(user_id);
```

---

## 2. Keep Policies Simple

Good:

```sql
user_id = current_user_id
```

Avoid:

* heavy subqueries
* expensive functions
* complex joins

---

## 3. Use Dedicated App Roles

Never connect applications using superuser accounts.

---

## 4. Use RLS for Multi-Tenant SaaS

Excellent for:

* SaaS platforms
* CRM systems
* Healthcare apps
* Banking systems
* Enterprise products

---

# RLS in Modern Architectures

## Traditional Flow

```text
Frontend
   ↓
Backend API
   ↓
PostgreSQL + RLS
```

Backend sets session variables and PostgreSQL enforces access control.

---

## Supabase Style

```text
Frontend
   ↓
Supabase
   ↓
PostgreSQL + RLS
```

JWT claims are automatically mapped to RLS policies.

Example:

```sql
auth.uid() = user_id
```

---

# Key Mental Model

RLS is:

"Database-level automatic authorization."

It is primarily a security architecture feature, not just a performance optimization feature.

---

# Interview-Level Summary

RLS advantages:

* Strong security guarantees
* Centralized authorization
* Cleaner backend code
* Prevents accidental data leaks
* Excellent for multi-tenant systems

Tradeoffs:

* More database complexity
* Harder debugging
* Requires proper indexing and session handling


# 🧠 PHASE 2 — Indexing & Query Optimization

# 📌 Why This Phase Matters

This is actual backend engineering.

These concepts are used heavily in:

* scalable backend systems
* fintech systems
* SaaS products
* analytics platforms
* distributed systems
* production debugging
* database performance tuning

This phase teaches:

```text id="z6m1rk"
How the database THINKS internally
```

---

# 🧠 Biggest SQL Mindset Shift

Junior engineer:

```text id="p8k4tw"
Query is working.
```

Senior engineer:

```text id="n3v7xy"
How many rows scanned?
Index used?
Full table scan?
Sort expensive?
Memory spill?
Scalable?
```

---

# 🚀 Topics Covered

1. Indexing Deep Dive
2. Execution Plans
3. Query Optimization

---

# 🔥 1. INDEXING DEEP DIVE

# 🧠 What Problem Does Index Solve?

Suppose:

```text id="g5r8mn"
users table = 100 million rows
```

Query:

```sql id="v2p7xt"
SELECT *
FROM users
WHERE email = 'avinash@gmail.com';
```

Without index:

* database scans every row

This is:

```text id="m7t4qx"
Sequential Scan / Full Table Scan
```

Very expensive.

---

# 🧠 Real World Analogy

Without index:

```text id="r8n5kf"
Finding word manually in whole dictionary
```

With index:

```text id="h2x7mv"
Using alphabetical guide
```

---

# 🧠 What is Index?

Index is:

```text id="u9m3qp"
special optimized data structure
```

used for:

* faster searching
* avoiding full scans
* improving query speed

---

# ⚠️ Important Tradeoff

Indexes improve:
✅ Reads

Indexes hurt:
❌ Writes

Because:

* INSERT
* UPDATE
* DELETE

must also update indexes.

---

# 🔥 MOST IMPORTANT INDEX — B-TREE

Default index type in:

* PostgreSQL
* MySQL
* Oracle
* SQL Server

---

# 🧠 Why B-Tree?

Supports:

* equality search
* range queries
* sorting
* ordering

---

# 🧠 Mental Model

Suppose:

```text id="d4p8wr"
10 20 30 40 50 60 70
```

Instead of scanning sequentially:

```text id="c7x2nm"
10 → 20 → 30 → 40 ...
```

B-Tree jumps intelligently.

Like binary search.

---

# 🧠 Simplified B-Tree Structure

```text id="m5t1vp"
              40
           /      \
        20          60
      /   \       /    \
    10    30    50     70
```

Search for 50:

```text id="w8q4rx"
50 > 40 → right
50 < 60 → left
Found
```

Very efficient.

---

# 🚀 Create Index

```sql id="y6v2tp"
CREATE INDEX idx_users_email
ON users(email);
```

---

# 🧠 Internally Database Creates

```text id="j9m7nx"
sorted searchable structure
```

mapping:

```text id="q3r8tw"
email → row location
```

---

# 🚀 Query Without Index

```sql id="h7t5mq"
SELECT *
FROM users
WHERE email = 'a@gmail.com';
```

Execution plan:

```text id="p2n6vx"
Seq Scan on users
```

Meaning:

```text id="g4k9tm"
scan entire table
```

---

# 🚀 Query With Index

Execution plan:

```text id="b8x3rw"
Index Scan using idx_users_email
```

Huge speedup.

---

# 🔥 HASH INDEX

Optimized for:

```text id="t5q2mn"
exact equality lookup
```

Example:

```sql id="n8m4tv"
WHERE id = 5
```

---

# ⚠️ Hash Index Limitations

Does NOT support:

* range queries
* sorting
* ordering

---

# 🧠 Why B-Tree More Popular?

Because B-Tree supports:

* equality
* ranges
* sorting

all together.

---

# 🔥 COMPOSITE INDEX

Very important.

---

# 🧠 Problem

Query:

```sql id="v3r7tw"
SELECT *
FROM users
WHERE city = 'Pune'
AND age = 25;
```

---

# ❌ Separate Indexes

```sql id="m2k8qp"
INDEX(city)
INDEX(age)
```

may not be efficient enough.

---

# ✅ Better Solution

```sql id="x9v4tn"
CREATE INDEX idx_city_age
ON users(city, age);
```

---

# 🧠 Internal Sorting

Sorted:

1. first by city
2. then by age

---

# 🔥 MOST IMPORTANT RULE

Composite index works:

```text id="r7x2mq"
LEFT TO RIGHT
```

---

# Example

Index:

```sql id="f5p8vx"
(city, age)
```

Efficient for:

* city
* city + age

NOT efficient for:

* only age

---

# 🔥 COVERING INDEX

Advanced optimization.

---

# 🧠 Problem

Query:

```sql id="k6m1tw"
SELECT name
FROM users
WHERE email = 'a@gmail.com';
```

If index only has email:

* DB finds row using index
* then fetches table row for name

Extra IO.

---

# ✅ Covering Index

```sql id="z8v3qp"
CREATE INDEX idx_email_name
ON users(email, name);
```

Now query answered:

```text id="p7n4rx"
entirely from index
```

No table lookup needed.

Huge optimization.

---

# 🔥 PARTIAL INDEX

Very powerful optimization.

---

# 🧠 Problem

Suppose:

```text id="q2m8tv"
95% orders = completed
5% = failed
```

Queries mostly check:

```sql id="t4v7mq"
WHERE status = 'failed'
```

---

# ❌ Full Index Wasteful

Index becomes unnecessarily large.

---

# ✅ Partial Index

```sql id="g9r3tw"
CREATE INDEX idx_failed_orders
ON orders(status)
WHERE status = 'failed';
```

Benefits:

* smaller index
* faster lookup
* less memory

---

# 🔥 2. EXECUTION PLANS

Most important backend engineering skill.

---

# 🧠 Why Execution Plans Matter

Execution plans show:

```text id="n6x1vp"
How database executes query internally
```

---

# 🚀 EXPLAIN

```sql id="w3m8tn"
EXPLAIN
SELECT *
FROM users
WHERE email = 'a@gmail.com';
```

Shows:

```text id="r8q2mx"
planned execution strategy
```

---

# 🚀 EXPLAIN ANALYZE

```sql id="p5t7vn"
EXPLAIN ANALYZE
SELECT *
FROM users
WHERE email = 'a@gmail.com';
```

Actually executes query and shows:

* actual timing
* rows scanned
* costs
* execution details

---

# 🔥 COMMON EXECUTION OPERATIONS

---

# 1. SEQ SCAN

```text id="y2m9qx"
Sequential Scan
```

Meaning:

```text id="x5r3tv"
read every row
```

Usually bad for large tables.

---

# Example

```sql id="q7v1mp"
SELECT *
FROM users
WHERE city = 'Pune';
```

without index:

```text id="n4t8rx"
Seq Scan
```

---

# 2. INDEX SCAN

Uses index to fetch rows.

Very fast.

---

# Example

```text id="f3m7tw"
Index Scan using idx_users_city
```

---

# 3. NESTED LOOP JOIN

Very common join strategy.

---

# 🧠 Internal Logic

```text id="k9q2vn"
FOR each outer row
    scan inner rows
```

---

# Complexity

```text id="p8m4rx"
O(N × M)
```

Can become expensive.

---

# 4. HASH JOIN

Very important join optimization.

---

# 🧠 Flow

1. Build hash table
2. Perform fast lookups

---

# Visualization

```text id="x6t1mq"
orders hash map
→ quick matching
```

Often faster than nested loops.

---

# 5. MERGE JOIN

Used when:

* both datasets sorted

Efficient for:

* large sorted datasets

---

# 🔥 3. QUERY OPTIMIZATION

Real backend engineering starts here.

---

# 🧠 Why Queries Become Slow

Common reasons:

* full table scans
* missing indexes
* expensive sorting
* large joins
* repeated subqueries
* memory spill to disk

---

# 🚀 Optimization Rule 1 — Filter Early

BAD:

```text id="m3v8tn"
join huge tables
then filter
```

GOOD:

```text id="w9q2rx"
filter early
reduce rows quickly
```

---

# 🚀 Optimization Rule 2 — Avoid SELECT *

BAD:

```sql id="h5m1tv"
SELECT *
```

Problems:

* unnecessary IO
* larger network transfer
* prevents covering index optimization

---

# 🚀 Optimization Rule 3 — Index Frequently Filtered Columns

Good candidates:

* email
* user_id
* created_at
* status

---

# 🚀 Optimization Rule 4 — Avoid Functions on Indexed Columns

BAD:

```sql id="t2q7vn"
WHERE LOWER(email) = 'abc'
```

Can prevent index usage.

---

# 🚀 Optimization Rule 5 — Optimize Sorting

Sorting huge datasets:

```text id="r6m4tx"
very expensive
```

Can cause:

* high memory usage
* disk spill

Indexes may help avoid sorting.

---

# 🚀 Optimization Rule 6 — Replace Correlated Subqueries

BAD:

```text id="y7p1mq"
repeated subquery execution
```

BETTER:

```text id="v3n8rx"
GROUP BY + JOIN
```

---

# 🧠 Senior Backend Engineering Thinking

Always ask:

---

# How Many Rows Scanned?

```text id="f9m2tv"
10 rows?
10 million rows?
```

---

# Was Index Used?

```text id="n5q7rx"
Seq Scan or Index Scan?
```

---

# Was Sorting Expensive?

```text id="k4t1mq"
ORDER BY huge dataset?
```

---

# Which Join Algorithm Used?

```text id="w8m3vn"
Nested Loop?
Hash Join?
Merge Join?
```

---

# Memory Usage?

```text id="x2r6tp"
Disk spill?
Large partitions?
```

---

# 🚀 Important Engineering Goal

You should eventually think:

```text id="p6v9mx"
like a query planner
```

Not just:

```text id="q3m8tw"
like a SQL writer
```

---

# 🔥 Topics To Learn Next

1. B+ Tree Internals
2. Clustered vs Non-clustered Index
3. Query Planner Internals
4. PostgreSQL Internals
5. MVCC
6. Transactions
7. Locks & Deadlocks
8. Partitioning
9. Sharding
10. OLTP vs OLAP

---

# 🚀 Biggest Takeaway

SQL performance depends heavily on:

* indexes
* execution plans
* reducing scans
* reducing sorting
* reducing unnecessary work

Advanced backend engineers optimize:

```text id="r1x7mq"
how much work database performs
```

Not just:

```text id="t8m2vn"
whether query works
```

# 🧠 PHASE 3 — Transactions & Concurrency

# 📌 Why This Phase Matters

Transactions and concurrency are the foundation of:

* fintech systems
* UPI systems
* banking
* e-commerce
* inventory management
* ticket booking
* stock trading
* wallet systems
* distributed systems

Without proper transaction handling:

* money can disappear
* duplicate bookings can happen
* inventory may become negative
* users may see inconsistent data

This phase teaches:

```text id="r8m2tx"
how databases maintain correctness in multi-user systems
```

---

# 🧠 Core Problem

Suppose:

```text id="x4m7qp"
1000 users modify same data simultaneously
```

Questions:

* how to prevent corruption?
* how to avoid double booking?
* how to recover from crashes?
* how to keep data consistent?

Transactions solve this.

---

# 🚀 Topics Covered

1. Transactions
2. ACID Properties
3. Concurrency Problems
4. Isolation Levels
5. Locks
6. Deadlocks
7. Real-World Ticket Booking System

---

# 🔥 1. TRANSACTIONS

# 🧠 Definition

Transaction =

```text id="m5x9rv"
group of operations executed as one logical unit
```

Either:

* all succeed
  OR
* all fail

---

# 🧠 Real World Example

Bank Transfer:

```text id="p7m1tx"
Transfer ₹500 from Avinash to Rahul
```

Steps:

1. deduct from sender
2. add to receiver

Both operations must succeed together.

---

# ⚠️ Problem Without Transaction

Suppose:

* deduction succeeds
* server crashes before addition

Result:

```text id="q3x8mq"
money disappears
```

Disaster.

---

# 🚀 Basic Transaction Syntax

```sql id="f6m2tp"
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE id = 1;

UPDATE accounts
SET balance = balance + 500
WHERE id = 2;

COMMIT;
```

---

# 🧠 Meaning

```text id="t9x4mq"
Either both updates happen
or nothing happens
```

---

# 🚀 COMMIT

```sql id="v4m7rx"
COMMIT;
```

Makes changes:

```text id="k1x9tp"
permanent
```

---

# 🚀 ROLLBACK

```sql id="n8m3qx"
ROLLBACK;
```

Undo all changes inside transaction.

---

# 🧠 Transaction Mental Model

Think of transaction as:

```text id="w6x2mr"
temporary private workspace
```

Changes become visible only after:

```text id="p5m8tx"
COMMIT
```

---

# 🔥 Hands-On Example

## accounts

| id | name    | balance |
| -- | ------- | ------- |
| 1  | Avinash | 5000    |
| 2  | Rahul   | 2000    |

---

# Transfer ₹1000

```sql id="x7m1qp"
BEGIN;

UPDATE accounts
SET balance = balance - 1000
WHERE id = 1;

UPDATE accounts
SET balance = balance + 1000
WHERE id = 2;

COMMIT;
```

---

# Final Result

| name    | balance |
| ------- | ------- |
| Avinash | 4000    |
| Rahul   | 3000    |

---

# 🚀 Failure Example

```sql id="m3x8rv"
BEGIN;

UPDATE accounts
SET balance = balance - 1000
WHERE id = 1;

-- server crash

ROLLBACK;
```

Database restores original state.

---

# 🔥 2. ACID PROPERTIES

Most important database theory.

---

# A = Atomicity

Meaning:

```text id="t6m1qx"
All or Nothing
```

Either:

* complete transaction succeeds
  OR
* entire transaction fails

---

# Example

Bank transfer:

* deduction
* addition

Cannot partially happen.

---

# C = Consistency

Database should always remain:

```text id="w9x4mr"
valid and correct
```

---

# Example

Rule:

```text id="f2m7tp"
balance cannot be negative
```

Transaction violating rule should fail.

---

# I = Isolation

Transactions should not interfere.

---

# Example

Two users booking same seat simultaneously.

Isolation prevents corruption.

---

# D = Durability

After COMMIT:

```text id="q5x1mq"
data survives crash
```

Even after:

* power failure
* server restart
* DB crash

---

# 🧠 How Durability Achieved?

Using:

```text id="n4m8tx"
WAL (Write Ahead Log)
```

Database writes logs to disk before commit.

---

# 🔥 3. CONCURRENCY PROBLEMS

When multiple users access same data simultaneously.

---

# 🚀 Problem 1 — Dirty Read

# 🧠 Definition

Reading:

```text id="v7x2mr"
uncommitted data
```

---

# Example

Transaction A:

```sql id="k8m5qp"
BEGIN;

UPDATE accounts
SET balance = 0
WHERE id = 1;
```

Not committed yet.

---

# Transaction B Reads

Sees:

```text id="m1x9tq"
0
```

---

# Transaction A Rollbacks

Actual balance:

```text id="p6m3rx"
5000
```

Transaction B saw fake data.

This is:

```text id="x4m7tn"
Dirty Read
```

---

# 🚀 Problem 2 — Non-Repeatable Read

# 🧠 Definition

Same query returns:

```text id="t8x1mq"
different result inside same transaction
```

---

# Example

Transaction A:

```sql id="w3m9tp"
SELECT balance
FROM accounts
WHERE id = 1;
```

Result:

```text id="f7x2mr"
5000
```

---

# Transaction B Updates

```sql id="q4m8tx"
UPDATE accounts
SET balance = 7000
WHERE id = 1;
```

COMMIT.

---

# Transaction A Reads Again

Now:

```text id="n6m1qp"
7000
```

Different result.

---

# 🚀 Problem 3 — Phantom Read

# 🧠 Definition

Rows appear/disappear during transaction.

---

# Example

Transaction A:

```sql id="x9m4rv"
SELECT *
FROM orders
WHERE amount > 1000;
```

Result:

```text id="k5x7mq"
5 rows
```

---

# Transaction B Inserts Row

New matching order inserted.

---

# Transaction A Runs Again

Now:

```text id="w2m8tx"
6 rows
```

New phantom row appeared.

---

# 🔥 4. ISOLATION LEVELS

Isolation levels define:

```text id="m3x1qp"
how much transactions can see each other
```

---

# 🚀 1. READ UNCOMMITTED

Weakest isolation.

Allows:

* dirty reads

Fast but unsafe.

Rarely used.

---

# 🚀 2. READ COMMITTED

Most common default.

Prevents:

* dirty reads

Still allows:

* non-repeatable reads
* phantom reads

---

# 🚀 3. REPEATABLE READ

Prevents:

* dirty reads
* non-repeatable reads

Still possible:

* phantom reads

---

# 🚀 4. SERIALIZABLE

Strongest isolation.

Transactions behave:

```text id="p8m5tx"
as if executed one-by-one
```

Prevents:

* dirty reads
* non-repeatable reads
* phantom reads

But:

* slower
* more locking
* less concurrency

---

# 🧠 Isolation Level Tradeoff

| Isolation Level  | Safety  | Performance |
| ---------------- | ------- | ----------- |
| Read Uncommitted | Low     | Fast        |
| Read Committed   | Medium  | Good        |
| Repeatable Read  | High    | Slower      |
| Serializable     | Highest | Slowest     |

---

# 🔥 5. LOCKS

Locks prevent concurrent corruption.

---

# 🚀 Row Lock

Locks specific row.

---

# Example

```sql id="v6m2rq"
SELECT *
FROM accounts
WHERE id = 1
FOR UPDATE;
```

---

# Meaning

Other transactions cannot modify:

```text id="f9x4mt"
that row
```

until transaction completes.

---

# 🚀 Table Lock

Locks entire table.

Heavy and dangerous for scalability.

---

# 🚀 6. DEADLOCKS

Very important concept.

---

# 🧠 Definition

Transaction A waits for B.

Transaction B waits for A.

Infinite waiting.

---

# Example

Transaction A:

* locks Row 1
* wants Row 2

Transaction B:

* locks Row 2
* wants Row 1

Deadlock occurs.

---

# 🧠 What Database Does?

Database detects deadlock and kills one transaction automatically.

---

# 🚀 Deadlock Prevention

---

# ✅ Access rows in consistent order

Good practice:

```text id="n7x3mq"
always lock smaller ID first
```

---

# ✅ Keep transactions short

Long transactions:

```text id="q4m8tp"
hold locks longer
```

Increase deadlock risk.

---

# ✅ Lock minimum rows

Prefer:

```text id="x1m5rv"
row-level locking
```

Avoid:

```text id="w8x2mq"
table locking
```

---

# 🔥 7. REAL WORLD TICKET BOOKING SYSTEM

Best example for concurrency understanding.

---

# 🎟️ Scenario

Suppose:

```text id="m6x9tp"
Only 1 seat available → A1
```

1000 users click:

```text id="p3m7qx"
BOOK NOW
```

simultaneously.

---

# 🚀 WITHOUT LOCKS

All users run:

```sql id="t5x1mr"
SELECT booked
FROM seats
WHERE seat_id = 'A1';
```

All see:

```text id="f8m4tx"
false
```

Everyone thinks seat available.

Then all update:

```sql id="v2m9qp"
UPDATE seats
SET booked = true
WHERE seat_id = 'A1';
```

Result:

```text id="k7x3mq"
multiple bookings for same seat
```

Disaster.

---

# 🚀 WITH ROW LOCKS

Correct production query:

```sql id="n4m8tx"
BEGIN;

SELECT *
FROM seats
WHERE seat_id = 'A1'
FOR UPDATE;
```

---

# 🧠 What FOR UPDATE Does?

Creates:

```text id="x9m2rq"
row-level lock
```

Only one transaction can modify row at a time.

---

# 🚀 Internal Flow

---

# User 1 Arrives

Gets lock:

```text id="w5x7mq"
A1 locked
```

---

# User 2 Arrives

Database says:

```text id="f1m4tp"
WAIT
```

because row already locked.

---

# User 1 Books Seat

```sql id="p8x2mr"
UPDATE seats
SET booked = true
WHERE seat_id = 'A1';

COMMIT;
```

Lock released.

---

# User 2 Resumes

Now reads:

```text id="m3x9tq"
booked = true
```

Booking rejected.

---

# Final Result

| User   | Result  |
| ------ | ------- |
| User 1 | Success |
| User 2 | Failed  |

---

# 🔥 Temporary Seat Lock (5–10 Minutes)

Real systems do NOT keep DB transaction open for 10 minutes.

That would:

* destroy scalability
* hold locks too long
* increase deadlocks

---

# 🧠 Real Systems Use

```text id="q6m1rv"
soft reservation system
```

Usually implemented using:

* Redis
* reservation tables
* cache layer

---

# 🚀 Reservation Table Example

## seat_reservations

| seat_id | user_id | expires_at |
| ------- | ------- | ---------- |
| A1      | User347 | 10:35 PM   |

---

# Meaning

Seat temporarily reserved.

Not permanently booked yet.

---

# 🚀 Other Users Check Reservation

```sql id="x4m7tp"
SELECT *
FROM seat_reservations
WHERE seat_id = 'A1'
AND expires_at > NOW();
```

If found:

```text id="t8x2mq"
seat temporarily locked
```

Reject booking.

---

# 🚀 Payment Success Flow

Final permanent booking:

```sql id="v5m9rq"
BEGIN;

UPDATE seats
SET booked = true
WHERE seat_id = 'A1';

DELETE FROM seat_reservations
WHERE seat_id = 'A1';

COMMIT;
```

---

# 🚀 Expiration Handling

If user abandons payment:

* reservation expires
* cleanup removes reservation

---

# Example Cleanup Job

```sql id="f2m8tx"
DELETE FROM seat_reservations
WHERE expires_at < NOW();
```

---

# 🚀 Redis TTL Approach

Very common in production.

Redis key:

```text id="w7x3mq"
seat:A1
```

TTL:

```text id="m1x6tp"
10 minutes
```

After timeout:

```text id="p9m4rq"
auto deleted
```

Seat becomes available again.

---

# 🧠 Why Redis Used?

Redis:

* extremely fast
* in-memory
* supports TTL
* handles massive concurrency

Perfect for temporary locks.

---

# 🚀 Real Production Architecture

```text id="n5x2mq"
Users
   ↓
Backend Servers
   ↓
Redis Reservation Lock
   ↓
Payment
   ↓
Database Transaction
   ↓
Permanent Booking
```

---

# 🔥 Senior Backend Engineering Thinking

Always ask:

---

# What if 1 lakh users arrive simultaneously?

```text id="x8m4tp"
concurrency handling?
```

---

# What if server crashes mid-transaction?

```text id="q3x7mr"
rollback safety?
```

---

# What if same row updated simultaneously?

```text id="v6m1tx"
locking strategy?
```

---

# What isolation level required?

```text id="f9x5mq"
consistency vs performance tradeoff?
```

---

# What deadlocks possible?

```text id="w2m8rp"
lock ordering?
```

---

# 🚀 Key Takeaway

Transactions + locking + isolation are the foundation of:

* consistency
* concurrency safety
* real-world scalable backend systems

Advanced backend engineers think deeply about:

```text id="k7x1mq"
how multiple users modify same data safely
```

Not just:

```text id="n4m9tx"
whether query works
```

# 🚀 PHASE 4 — PostgreSQL Internals (Database-Aware Engineer Notes)

# 🎯 Goal

Most developers know:

```sql
SELECT * FROM users;
```

Database-aware engineers know:

* Where is the row physically stored?
* How does PostgreSQL handle concurrent updates?
* How does PostgreSQL recover after a crash?
* Why does database size grow over time?
* Why are some queries fast and others slow?
* How does PostgreSQL use RAM?

This phase teaches how PostgreSQL actually works internally.

---

# PostgreSQL Internal Architecture

Whenever a query runs:

```sql
SELECT * FROM users WHERE id = 1;
```

PostgreSQL roughly follows:

```text
Query
 ↓
Parser
 ↓
Planner
 ↓
Executor
 ↓
Buffer Cache
 ↓
Disk Pages
```

For writes:

```text
UPDATE Query
 ↓
WAL Logging
 ↓
MVCC Row Version Creation
 ↓
Commit
 ↓
Vacuum Cleanup Later
```

---

# 🔥 1. MVCC (Multi-Version Concurrency Control)

## What Problem Does MVCC Solve?

Imagine:

* 1000 users reading data
* 1000 users updating data

at the same time.

Without MVCC:

```text
Readers block writers
Writers block readers
```

System becomes slow.

---

## PostgreSQL Solution

Instead of modifying an existing row directly:

PostgreSQL creates a NEW VERSION of the row.

---

## Example

Current row:

| id | balance |
| -- | ------- |
| 1  | 5000    |

Query:

```sql
UPDATE accounts
SET balance = 7000
WHERE id = 1;
```

Most developers think:

```text
5000
 ↓
7000
```

Old value replaced.

This is NOT how PostgreSQL works.

---

## What Actually Happens

PostgreSQL creates:

```text
Version 1
balance = 5000

Version 2
balance = 7000
```

Both versions temporarily exist.

---

# Why Create Multiple Versions?

Imagine:

### Transaction A

Already reading:

```sql
SELECT balance
FROM accounts;
```

and sees:

```text
5000
```

---

### Transaction B

Updates:

```sql
UPDATE accounts
SET balance = 7000;
```

---

If PostgreSQL instantly replaced the row:

Transaction A would suddenly see different data.

That would break consistency.

---

Instead PostgreSQL says:

```text
Old transaction:
See old version

New transaction:
See new version
```

This is called:

```text
Snapshot Isolation
```

---

# Snapshot Concept

Every transaction gets its own view of the database.

Example:

---

Time 1:

```text
Balance = 5000
```

---

Time 2:

Update creates:

```text
V1 = 5000
V2 = 7000
```

---

Time 3:

Old transaction still sees:

```text
5000
```

---

Time 4:

New transaction sees:

```text
7000
```

---

# Benefits of MVCC

* Readers don't block writers
* Writers don't block readers
* High concurrency
* Better throughput
* Better user experience

Used heavily in:

* SaaS platforms
* Banking systems
* E-commerce
* Analytics systems

---

# Important Side Effect

MVCC creates old row versions.

These old versions consume storage.

They are called:

```text
Dead Tuples
```

---

# 🔥 2. VACUUM & AUTOVACUUM

## Why Vacuum Exists

Because MVCC creates new row versions.

Imagine updating a row 100 times.

Internally:

```text
5000
5100
5200
5300
...
7000
```

Many old versions remain.

Most are no longer useful.

---

# Dead Tuples

Old row versions become:

```text
Dead Tuples
```

Example:

```text
5000 ❌
5100 ❌
5200 ❌
5300 ❌
7000 ✅
```

Only latest version matters.

---

# What Vacuum Does

Vacuum cleans dead tuples.

Think of Vacuum as:

```text
Database Cleaner
```

Its job:

```text
Find dead tuples
Remove them
Reuse storage space
```

---

# Manual Vacuum

```sql
VACUUM accounts;
```

---

# Autovacuum

PostgreSQL automatically runs:

```text
Autovacuum Workers
```

in the background.

This is one of PostgreSQL's most important maintenance systems.

---

# Without Vacuum

Problems:

```text
Huge tables
Huge indexes
Slow queries
Storage waste
Table bloat
```

---

# VACUUM FULL

```sql
VACUUM FULL accounts;
```

This physically shrinks the table.

However:

* expensive
* requires stronger locks
* used carefully in production

---

# 🔥 3. WAL (Write Ahead Logging)

## What Problem Does WAL Solve?

Imagine:

```sql
UPDATE accounts
SET balance = 7000;
```

Suddenly:

```text
Power failure
Server crash
```

How can PostgreSQL recover?

---

# PostgreSQL Solution

Before modifying actual data:

PostgreSQL first writes a record into:

```text
WAL
```

---

# WAL Example

Before update:

```text
Balance = 5000
```

WAL entry:

```text
Account 1
5000 → 7000
```

saved first.

Only then does PostgreSQL modify actual data.

---

# Why Called Write Ahead Log?

Because:

```text
Write Log First
Write Data Later
```

---

# WAL Flow

```text
UPDATE Query
 ↓
Write WAL Record
 ↓
Flush WAL
 ↓
Update Memory Pages
 ↓
Commit
```

---

# Crash Recovery

Suppose crash occurs.

After restart:

PostgreSQL reads WAL and replays operations.

This process is called:

```text
Crash Recovery
```

---

# WAL Is Used For

* Durability
* Crash recovery
* Replication
* Point-in-time recovery
* High availability

---

# Real World Analogy

Imagine a bank clerk.

Before changing account balance:

```text
Write transaction in ledger
Then update account
```

Ledger = WAL

---

# 🔥 4. BUFFER CACHE

## Problem

Disk is slow.

Very slow.

RAM is much faster.

---

# PostgreSQL Solution

Uses:

```text
Shared Buffer Cache
```

stored in memory.

---

# Example

Query:

```sql
SELECT *
FROM accounts
WHERE id = 1;
```

---

# First Execution

PostgreSQL checks:

```text
Is page already in memory?
```

No.

So:

```text
Disk
 ↓
RAM
```

Page loaded.

---

# Second Execution

Now page already exists in memory.

PostgreSQL reads:

```text
RAM
```

directly.

No disk access.

---

# Cache Hit

When data is found in memory:

```text
Cache Hit
```

---

# Cache Miss

When PostgreSQL must read from disk:

```text
Cache Miss
```

---

# Why Engineers Care

Good database performance often means:

```text
High Cache Hit Ratio
```

because RAM is dramatically faster than disk.

---

# 🔥 5. DISK PAGES

## Common Misconception

Developers think:

```text
Database stores rows directly
```

Not exactly.

---

# Reality

PostgreSQL stores data inside:

```text
Pages
```

Typically:

```text
8 KB each
```

---

# Mental Model

```text
Table
 ├─ Page 1
 ├─ Page 2
 ├─ Page 3
 ├─ Page 4
```

Each page contains many rows.

---

# Why Pages?

Disks operate efficiently in blocks.

Reading one row at a time would be inefficient.

Instead:

```text
Read entire page
```

---

# Example

Query:

```sql
SELECT *
FROM users
WHERE id = 10;
```

PostgreSQL loads:

```text
Page containing row 10
```

not just the single row.

---

# Sequential Scan

Reads:

```text
Page 1
Page 2
Page 3
Page 4
...
```

one after another.

---

# Index Scan

Uses index to jump directly to:

```text
Relevant pages
```

avoiding unnecessary reads.

---

# Why Pages Matter

Understanding pages helps explain:

* Disk IO
* Index performance
* Query optimization
* Table bloat
* Cache behavior

---

# Complete UPDATE Flow

Suppose:

```sql
UPDATE accounts
SET balance = 7000
WHERE id = 1;
```

Internally PostgreSQL performs:

---

## Step 1

Find target row.

---

## Step 2

Load page into Buffer Cache.

```text
Disk
 ↓
RAM
```

---

## Step 3

Write WAL record.

```text
5000 → 7000
```

---

## Step 4

Create NEW MVCC row version.

```text
V1 = 5000
V2 = 7000
```

---

## Step 5

Commit transaction.

---

## Step 6

Old row becomes dead tuple.

---

## Step 7

Autovacuum cleans old version later.

---

# Real-World Importance

## Fintech

Needs:

* WAL
* Durability
* Crash Recovery
* Transaction Safety

---

## SaaS Platforms

Need:

* MVCC
* High Concurrency
* Fast Reads

---

## Analytics Systems

Need:

* Efficient Buffer Cache Usage
* Optimized Disk Access

---

## Large Databases

Need:

* Vacuum Monitoring
* Autovacuum Tuning
* Bloat Prevention

---

# Senior Engineer Thinking

When a database becomes slow, ask:

### Why is table size increasing?

```text
Dead tuples?
Vacuum issue?
```

### Why is query slow?

```text
Cache miss?
Too much disk IO?
Sequential scan?
```

### Why are updates expensive?

```text
MVCC creating many row versions?
```

### Can system recover from crash?

```text
WAL durability?
```

### Can thousands of users use it simultaneously?

```text
MVCC snapshots?
```

---

# Ultimate Mental Model

Whenever PostgreSQL updates a row:

```text
Find Page
 ↓
Load Page into Memory
 ↓
Write WAL Record
 ↓
Create New Row Version (MVCC)
 ↓
Commit
 ↓
Old Version Becomes Dead Tuple
 ↓
Autovacuum Cleans Later
```

That single flow explains most of PostgreSQL's internal architecture.


# 🚀 PHASE 5 — Database Scaling

# 🎯 Goal

A single PostgreSQL database works great initially.

However, as traffic and data grow, new bottlenecks appear:

* Too many reads
* Too many writes
* Huge tables
* Massive datasets
* Too many connections

Phase 5 teaches how real-world systems scale databases.

Examples:

* Instagram
* Uber
* Amazon
* Netflix
* LinkedIn
* Airbnb

---

# 🧠 The Most Important Scaling Principle

Every scaling technique solves a specific bottleneck.

| Problem                       | Solution           |
| ----------------------------- | ------------------ |
| Too many reads                | Replication        |
| Huge tables                   | Partitioning       |
| Too much data for one machine | Sharding           |
| Too many DB connections       | Connection Pooling |

A senior engineer's job is identifying the bottleneck before selecting the solution.

---

# 🔥 1. REPLICATION

# Problem

Suppose we have:

```text id="g1k2m3"
1 PostgreSQL Server
```

Architecture:

```text id="a1b2c3"
Application
    ↓
PostgreSQL
```

Users:

```text id="d4e5f6"
100,000
```

Most traffic is:

```sql id="q1w2e3"
SELECT * FROM users WHERE id = 1;
SELECT * FROM posts WHERE user_id = 1;
SELECT * FROM comments WHERE post_id = 100;
```

These are READ queries.

---

# Problem

Database CPU becomes overloaded.

Example:

```text id="r4t5y6"
100,000 reads/sec
```

Single database struggles.

---

# Solution

Replication.

---

# Architecture

```text id="u7i8o9"
                 Primary
                    │
          ┌─────────┴─────────┐
          │                   │
      Replica1           Replica2
```

---

# Primary Database

Handles:

```sql id="p1a2s3"
INSERT
UPDATE
DELETE
```

All writes.

---

# Replica Databases

Handle:

```sql id="d4f5g6"
SELECT
```

All reads.

---

# Example

User creates post:

```sql id="h7j8k9"
INSERT INTO posts(...)
```

Goes to:

```text id="l1z2x3"
Primary
```

---

User views profile:

```sql id="c4v5b6"
SELECT *
FROM users
WHERE id = 1;
```

Goes to:

```text id="n7m8q9"
Replica
```

---

# How Replication Works

Remember WAL from Phase 4.

Primary writes:

```text id="w1e2r3"
WAL Record
```

Replicas continuously read WAL.

Example:

```text id="t4y5u6"
Primary
   ↓ WAL
Replica1
Replica2
```

Replicas replay the same changes.

---

# Replication Lag

Very important interview topic.

---

Example:

User updates profile photo.

```sql id="i7o8p9"
UPDATE users
SET profile_photo = 'new.jpg';
```

Primary updated immediately.

Replica updated:

```text id="a9s8d7"
200 ms later
```

---

User refreshes profile immediately.

Request goes to replica.

May still see:

```text id="f6g5h4"
old profile photo
```

This is:

```text id="j3k2l1"
Replication Lag
```

---

# Benefits

✅ Scale reads

✅ Better availability

✅ Reporting queries on replicas

✅ Reduced load on primary

---

# Limitations

❌ Doesn't scale writes

❌ Replication lag

❌ More infrastructure

---

# Mental Model

```text id="z1x2c3"
Same Data
Multiple Servers
```

---

# 🔥 2. PARTITIONING

# Problem

Suppose:

```text id="v4b5n6"
orders table
```

contains:

```text id="m7q8w9"
1 Billion Rows
```

Query:

```sql id="e1r2t3"
SELECT *
FROM orders
WHERE created_at >= '2026-01-01';
```

Even with indexes:

Table becomes huge.

---

# Solution

Partitioning.

---

# Definition

Partitioning means:

```text id="y4u5i6"
Split one large table
into multiple smaller tables
```

inside the same database.

---

# Example

Instead of:

```text id="o7p8a9"
orders
```

Create:

```text id="s1d2f3"
orders_2024
orders_2025
orders_2026
```

---

# Architecture

```text id="g4h5j6"
orders
   │
   ├── orders_2024
   ├── orders_2025
   └── orders_2026
```

---

# Query Example

```sql id="k7l8z9"
SELECT *
FROM orders
WHERE created_at >= '2026-01-01';
```

PostgreSQL can skip:

```text id="x1c2v3"
orders_2024
orders_2025
```

and read only:

```text id="b4n5m6"
orders_2026
```

This optimization is called:

```text id="q7w8e9"
Partition Pruning
```

---

# Types of Partitioning

---

## Range Partitioning

Most common.

Example:

```text id="r1t2y3"
2024
2025
2026
```

Used for:

* Orders
* Transactions
* Events
* Logs

---

## List Partitioning

Example:

```text id="u4i5o6"
India
USA
UK
```

Used for:

* Country
* Region
* Status

---

## Hash Partitioning

Example:

```text id="p7a8s9"
hash(user_id)%4
```

Used for:

* Even distribution

---

# Benefits

✅ Faster queries

✅ Smaller indexes

✅ Easier archival

✅ Better maintenance

---

# Limitations

❌ Still one database

❌ Still one machine

❌ Doesn't solve storage limits

---

# Mental Model

```text id="d1f2g3"
Same Database
Smaller Tables
```

---

# 🔥 3. SHARDING

# Problem

Suppose:

```text id="h4j5k6"
50 TB data
```

Single server:

```text id="l7z8x9"
Disk = 20 TB
```

Data no longer fits.

---

# Important

Partitioning is NOT enough.

Why?

Because:

```text id="c1v2b3"
All partitions still live
on the same server
```

Storage problem remains.

---

# Solution

Sharding.

---

# Definition

Sharding means:

```text id="n4m5q6"
Split data across
multiple database servers
```

---

# Example

Users table:

```text id="w7e8r9"
500 Million Users
```

---

# Shard 1

```text id="t1y2u3"
Users 1 → 100M
```

---

# Shard 2

```text id="i4o5p6"
Users 100M → 200M
```

---

# Shard 3

```text id="a7s8d9"
Users 200M → 300M
```

---

# Architecture

```text id="f1g2h3"
             Router
                │
      ┌─────────┼─────────┐
      │         │         │
   Shard1    Shard2    Shard3
```

---

# Query Example

User:

```text id="j4k5l6"
user_id = 250,000,000
```

Router determines:

```text id="z7x8c9"
Shard3
```

Only Shard3 queried.

---

# Common Sharding Strategies

---

## Range-Based Sharding

```text id="v1b2n3"
1-1000
1001-2000
```

Simple.

Can create hotspots.

---

## Hash-Based Sharding

```text id="m4q5w6"
hash(user_id)%N
```

Most common.

Better distribution.

---

# Benefits

✅ Scale storage

✅ Scale writes

✅ Scale horizontally

---

# Challenges

---

## Cross-Shard Joins

Example:

```text id="e7r8t9"
User in Shard1
Orders in Shard5
```

Joins become difficult.

---

## Rebalancing

Adding new shard:

```text id="y1u2i3"
Move existing data
```

Can be expensive.

---

## Operational Complexity

Much higher than partitioning.

---

# Mental Model

```text id="o4p5a6"
Different Data
Different Servers
```

---

# Partitioning vs Sharding

| Feature                    | Partitioning | Sharding  |
| -------------------------- | ------------ | --------- |
| Same Database              | Yes          | No        |
| Same Server                | Usually Yes  | No        |
| Improves Query Performance | Yes          | Sometimes |
| Solves Storage Limits      | No           | Yes       |
| Scales Writes              | Limited      | Yes       |
| Complexity                 | Low          | High      |

---

# Rule of Thumb

Usually:

```text id="s7d8f9"
Partition First
Shard Later
```

---

# 🔥 4. CONNECTION POOLING

# Problem

PostgreSQL connections are expensive.

---

Suppose:

```text id="g1h2j3"
10,000 users
```

Each request:

```text id="k4l5z6"
Open connection
Run query
Close connection
```

Very expensive.

---

# Why?

Every connection consumes:

* Memory
* CPU
* Context Switching
* PostgreSQL Resources

---

# Solution

Connection Pool.

---

# Architecture

Without pool:

```text id="x7c8v9"
10,000 Requests
        ↓
10,000 Connections
        ↓
PostgreSQL
```

---

With pool:

```text id="b1n2m3"
10,000 Requests
        ↓
 Connection Pool
        ↓
100 Connections
        ↓
PostgreSQL
```

---

# How It Works

Request arrives.

Pool:

```text id="q4w5e6"
Borrow connection
Execute query
Return connection
```

Connection reused.

---

# Popular Tool

Most popular PostgreSQL pooler:

PgBouncer

Architecture:

```text id="r7t8y9"
Application
    ↓
PgBouncer
    ↓
PostgreSQL
```

---

# Pool Exhaustion

Suppose:

```text id="u1i2o3"
Pool Size = 100
```

---

101st request arrives.

No connection available.

Request waits.

---

If wait exceeds timeout:

```text id="p4a5s6"
Connection Timeout
```

This is:

```text id="d7f8g9"
Pool Exhaustion
```

---

# Common Causes

* Slow queries
* Long transactions
* Small pool size
* Connection leaks

---

# Benefits

✅ Fewer DB connections

✅ Better performance

✅ Lower memory usage

✅ More stable database

---

# Mental Model

Restaurant analogy:

```text id="h1j2k3"
100 Customers
50 Tables
```

First 50 sit.

Remaining wait.

When table becomes free:

Next customer sits.

Connection pool works exactly the same way.

---

# Complete Scaling Journey

```text id="l4z5x6"
100 Users
↓
Single PostgreSQL

100K Users
↓
Replication

1M Users
↓
Partitioning

10M Users
↓
Connection Pooling

50M Users
↓
Sharding

100M+ Users
↓
Distributed Systems
```

---

# Senior Engineer Decision Framework

When database becomes slow, ask:

### Too many reads?

```text id="c7v8b9"
Replication
```

---

### Huge tables?

```text id="n1m2q3"
Partitioning
```

---

### Data doesn't fit on one machine?

```text id="w4e5r6"
Sharding
```

---

### Too many active connections?

```text id="t7y8u9"
Connection Pooling
```

---

# Ultimate Takeaway

Database scaling is not about memorizing technologies.

It is about identifying:

```text id="i1o2p3"
What is the current bottleneck?
```

Then applying the appropriate solution:

```text id="a4s5d6"
Reads → Replication

Huge Tables → Partitioning

Storage/Writes → Sharding

Connections → Pooling
```

That mindset is what separates a developer from a systems engineer.

# 🚀 PHASE 6 — Real Production Engineering

# 🎯 Goal

Until now, we've learned:

* SQL
* Indexes
* Transactions
* PostgreSQL Internals
* Scaling

However, real production incidents usually happen because of:

```text id="a1"
N+1 queries
Unsafe migrations
Accidental deletes
Missing audit trails
Slow search
```

Phase 6 teaches how production systems are built safely.

---

# 🧠 Production Engineer Mindset

Junior Engineer asks:

```text id="a2"
Does the query work?
```

Senior Engineer asks:

```text id="a3"
Will it still work with 10 million users?
Can it be recovered?
Can it be audited?
Can it be migrated safely?
```

---

# PHASE 6 ROADMAP

---

# 21. ORM Internals

Learn:

* ORM Architecture
* Lazy Loading
* Eager Loading
* N+1 Problem

---

# 22. Migration Strategies

Learn:

* Schema Changes
* Safe Migrations
* Zero Downtime Thinking

---

# 23. Soft Deletes

Learn:

* Production Deletion Strategy
* Recovery
* Data Retention

---

# 24. Audit Systems

Learn:

* Change Tracking
* Compliance
* History

---

# 25. Full Text Search

Learn:

* Search Internals
* PostgreSQL Search
* Search Indexing

---

# 🔥 21. ORM INTERNALS

---

# What Is ORM?

ORM = Object Relational Mapper

It converts:

```text id="a4"
Objects
```

into

```text id="a5"
SQL Queries
```

---

# Example

Instead of:

```sql id="a6"
SELECT *
FROM users;
```

You write:

```js id="a7"
User.findMany()
```

ORM generates SQL automatically.

---

# Popular ORMs

* Prisma
* Sequelize
* TypeORM
* Hibernate

---

# Example Data

## users

| id | name    |
| -- | ------- |
| 1  | Avinash |
| 2  | Rahul   |

---

## posts

| id  | user_id | title |
| --- | ------- | ----- |
| 101 | 1       | React |
| 102 | 1       | Node  |
| 103 | 2       | SQL   |

---

# Problem — Need Users With Posts

Frontend requests:

```text id="a8"
Give all users and their posts
```

---

# Lazy Loading

Example:

```js id="a9"
const users = await User.findMany();

for (const user of users) {
   const posts = await user.posts();
}
```

---

# Actual Queries Generated

Query 1

```sql id="a10"
SELECT *
FROM users;
```

Returns:

```text id="a11"
2 users
```

---

Query 2

```sql id="a12"
SELECT *
FROM posts
WHERE user_id = 1;
```

---

Query 3

```sql id="a13"
SELECT *
FROM posts
WHERE user_id = 2;
```

---

# Total Queries

```text id="a14"
1 + N
```

---

# N+1 Problem

Formula:

```text id="a15"
1 query for parent

N queries for children
```

---

# Real Disaster

Suppose:

```text id="a16"
1000 users
```

Generated:

```text id="a17"
1001 queries
```

---

If each query takes:

```text id="a18"
5ms
```

Then:

```text id="a19"
1001 × 5

= 5005 ms
```

Over 5 seconds.

---

# Why N+1 Is Dangerous

Problems:

```text id="a20"
High DB load
High latency
Connection exhaustion
CPU waste
```

---

# Solution — Eager Loading

Instead:

```js id="a21"
User.findMany({
   include: {
      posts: true
   }
})
```

---

ORM generates:

```sql id="a22"
SELECT *
FROM users u
LEFT JOIN posts p
ON u.id = p.user_id;
```

---

Now:

```text id="a23"
Single Query
```

instead of:

```text id="a24"
1001 Queries
```

---

# Lazy vs Eager Loading

| Lazy Loading      | Eager Loading     |
| ----------------- | ----------------- |
| Load later        | Load immediately  |
| Less initial data | More initial data |
| Risk of N+1       | Avoids N+1        |
| Sometimes faster  | Sometimes heavier |

---

# Senior Engineer Rule

Always inspect:

```text id="a25"
Generated SQL
```

Never blindly trust ORM.

---

# 🔥 22. MIGRATION STRATEGIES

---

# What Is Migration?

Migration means:

```text id="a26"
Changing database schema
```

Examples:

* New column
* New table
* New index
* New constraints

---

# Example

Need phone number.

Current:

| id | name    |
| -- | ------- |
| 1  | Avinash |

---

Migration:

```sql id="a27"
ALTER TABLE users
ADD COLUMN phone TEXT;
```

---

# Why Migrations Are Dangerous

Development:

```text id="a28"
100 rows
```

Production:

```text id="a29"
50 million rows
```

---

# Unsafe Migration

```sql id="a30"
ALTER TABLE users
ADD COLUMN phone TEXT NOT NULL;
```

May cause:

```text id="a31"
Long lock
Slow queries
Downtime
```

---

# Production Safe Migration Strategy

---

# Step 1

Add nullable column.

```sql id="a32"
ALTER TABLE users
ADD COLUMN phone TEXT;
```

---

# Step 2

Deploy application.

New users start writing phone.

---

# Step 3

Backfill old rows gradually.

Example:

```sql id="a33"
UPDATE users
SET phone='NA'
WHERE phone IS NULL
LIMIT 1000;
```

Repeated in batches.

---

# Step 4

Add constraint later.

```sql id="a34"
ALTER TABLE users
ALTER COLUMN phone
SET NOT NULL;
```

---

# Migration Principle

```text id="a35"
Never make huge changes in one shot.
```

---

# 🔥 23. SOFT DELETE

---

# Problem

User requests:

```text id="a36"
Delete my account
```

---

# Hard Delete

```sql id="a37"
DELETE FROM users
WHERE id = 1;
```

---

Result:

```text id="a38"
Data permanently removed
```

---

# Problem

User later says:

```text id="a39"
Restore my account
```

Impossible.

---

# Soft Delete Strategy

Add column:

```sql id="a40"
deleted_at TIMESTAMP
```

---

Table

| id | name    | deleted_at |
| -- | ------- | ---------- |
| 1  | Avinash | NULL       |

---

Delete

```sql id="a41"
UPDATE users
SET deleted_at = NOW()
WHERE id = 1;
```

---

Result

| id | name    | deleted_at |
| -- | ------- | ---------- |
| 1  | Avinash | 2026-06-01 |

---

User hidden.

Not removed.

---

# Query Pattern

Always:

```sql id="a42"
SELECT *
FROM users
WHERE deleted_at IS NULL;
```

---

# Restore

```sql id="a43"
UPDATE users
SET deleted_at = NULL
WHERE id = 1;
```

---

# Benefits

✅ Recovery

✅ Compliance

✅ Auditability

✅ Safer operations

---

# Real World Usage

Used by:

* SaaS platforms
* Banking systems
* E-commerce
* CRM software

---

# 🔥 24. AUDIT SYSTEMS

---

# Problem

Question:

```text id="a44"
Who changed this record?
```

---

Without audit:

```text id="a45"
No answer
```

---

# Example

User:

| id | salary |
| -- | ------ |
| 1  | 100000 |

---

Update:

```sql id="a46"
UPDATE users
SET salary = 500000
WHERE id = 1;
```

---

Questions:

```text id="a47"
Who updated it?
When?
What was old value?
```

---

# Audit Table

## user_audit

| id | user_id | action | old_value | new_value | changed_by | changed_at |

---

Example Record

| user_id | action | old_value | new_value |
| ------- | ------ | --------- | --------- |
| 1       | UPDATE | 100000    | 500000    |

---

# Audit Event Flow

Before:

```text id="a48"
salary = 100000
```

After:

```text id="a49"
salary = 500000
```

Audit:

```text id="a50"
100000 → 500000
```

stored forever.

---

# Implementation Approaches

---

# Application Layer

Application manually inserts audit records.

---

# Database Trigger

Automatic.

Example:

```sql id="a51"
CREATE TRIGGER ...
```

Every update automatically logged.

---

# Real World Uses

Banking:

```text id="a52"
Balance changes
```

---

Healthcare:

```text id="a53"
Patient records
```

---

Finance:

```text id="a54"
Invoices
```

---

Compliance:

```text id="a55"
Regulatory requirements
```

---

# 🔥 25. FULL TEXT SEARCH

---

# Problem

Users want search.

Example:

Search:

```text id="a56"
React
```

---

# Beginner Query

```sql id="a57"
SELECT *
FROM posts
WHERE title LIKE '%React%';
```

---

# Why This Becomes Slow

Suppose:

```text id="a58"
100 million posts
```

Database scans huge amounts of data.

---

# PostgreSQL Full Text Search

Instead of scanning every row:

Build searchable index.

---

# Example Data

| id | title             |
| -- | ----------------- |
| 1  | Learn React       |
| 2  | React Query       |
| 3  | PostgreSQL Basics |

---

# Search Vector

```sql id="a59"
ALTER TABLE posts
ADD COLUMN search_vector tsvector;
```

---

Populate

```sql id="a60"
UPDATE posts
SET search_vector =
to_tsvector(title);
```

---

# Search Query

```sql id="a61"
SELECT *
FROM posts
WHERE search_vector @@
to_tsquery('react');
```

---

# Benefits

✅ Faster search

✅ Ranked results

✅ Better matching

---

# Word Normalization

Search:

```text id="a62"
running
```

Can match:

```text id="a63"
run
runs
running
```

---

# Search Index

Very important.

```sql id="a64"
CREATE INDEX idx_search
ON posts
USING GIN(search_vector);
```

---

# PostgreSQL Search vs Elasticsearch

PostgreSQL Search:

Good for:

* Blog search
* SaaS search
* Internal tools

---

Elasticsearch / OpenSearch

Needed when:

* Search is core business feature
* Massive scale
* Advanced ranking

---

# 🚀 Senior Engineer Checklist

Whenever building production systems ask:

---

# ORM

```text id="a65"
Any N+1 queries?
Generated SQL efficient?
```

---

# Migrations

```text id="a66"
Can this lock production?
Can this cause downtime?
```

---

# Deletes

```text id="a67"
Should this be soft delete?
```

---

# Auditing

```text id="a68"
Can we track changes later?
```

---

# Search

```text id="a69"
Will LIKE still work at scale?
```

---

# Ultimate Takeaway

Production engineering is not about making software work.

It is about making software:

```text id="a70"
Safe
Recoverable
Auditable
Scalable
Maintainable
```

The biggest production issues often come from:

```text id="a71"
N+1 queries
Unsafe migrations
Hard deletes
Missing audit logs
Slow search
```

Mastering these concepts is what separates a backend developer from a production-ready backend engineer.

# 🚀 PHASE 7 — Distributed Systems + Databases

# 🎯 Goal

Up to Phase 6, most examples assumed:

```text id="p1"
One Application
One Database
One Transaction
```

Life was simple.

If something failed:

```sql id="p2"
ROLLBACK;
```

and everything returned to a consistent state.

---

At scale, companies move to:

```text id="p3"
Multiple Services
Multiple Databases
Multiple Regions
```

Examples:

```text id="p4"
Order Service
Payment Service
Inventory Service
Notification Service
```

Now things become difficult.

Questions appear:

```text id="p5"
What if network breaks?

What if one service succeeds and another fails?

How fresh should data be?

How do we keep history forever?

How do we optimize reads and writes separately?
```

Phase 7 answers these questions.

---

# 🌍 THE DISTRIBUTED SYSTEMS PROBLEM

Imagine Amazon.

User buys an iPhone.

Required operations:

```text id="p6"
Reserve Inventory

Charge Card

Create Order

Send Email
```

---

In a monolith:

```sql id="p7"
BEGIN;

Reserve Inventory

Charge Card

Create Order

COMMIT;
```

Easy.

---

In microservices:

```text id="p8"
Inventory Service

Payment Service

Order Service

Notification Service
```

Each has:

```text id="p9"
Own Database
```

Now there is no single transaction.

This is where distributed systems begin.

---

# 🔥 26. CAP THEOREM

One of the most famous distributed systems concepts.

---

# The Setup

Imagine:

```text id="p10"
Mumbai Server

Delhi Server
```

Both store user balances.

---

Initially:

Mumbai:

```text id="p11"
Balance = ₹1000
```

Delhi:

```text id="p12"
Balance = ₹1000
```

---

Suddenly:

```text id="p13"
Network Cable Breaks
```

Servers cannot communicate.

---

This is called:

```text id="p14"
Partition
```

The P in CAP.

---

# CAP Components

CAP stands for:

```text id="p15"
Consistency

Availability

Partition Tolerance
```

---

# Consistency (C)

Every server sees the same data.

---

Example:

Mumbai updates balance:

```text id="p16"
₹1000 → ₹500
```

---

Consistency means:

```text id="p17"
Delhi must also show ₹500
```

No stale data.

---

# Availability (A)

System always responds.

---

Even if network problems exist.

---

Example:

User asks:

```text id="p18"
What is my balance?
```

System must answer.

---

# Partition Tolerance (P)

Network failures happen.

System must continue operating.

---

# CAP Theorem

When a partition occurs:

```text id="p19"
You must choose:

Consistency

OR

Availability
```

You cannot guarantee both.

---

# CP System

Choose:

```text id="p20"
Consistency + Partition Tolerance
```

---

Scenario:

Mumbai updated:

```text id="p21"
₹500
```

Delhi cannot verify.

---

Delhi responds:

```text id="p22"
Service Unavailable
```

---

Data remains correct.

System less available.

---

Examples:

* Banking
* Financial Systems
* Traditional PostgreSQL Clusters

---

# AP System

Choose:

```text id="p23"
Availability + Partition Tolerance
```

---

Delhi responds:

```text id="p24"
₹1000
```

Even if outdated.

---

System always responds.

Data may be temporarily stale.

---

Examples:

* Social Media
* DNS
* Large Internet Systems

---

# CAP Mental Model

When network breaks:

```text id="p25"
Correct Data

OR

Always Available
```

Choose one.

---

# 🔥 27. CONSISTENCY MODELS

CAP introduced consistency.

Now question becomes:

```text id="p26"
How quickly should updates become visible?
```

---

# Strong Consistency

After a write:

Everyone immediately sees latest data.

---

Example:

User updates profile photo.

---

Immediately:

```text id="p27"
Mumbai sees new photo

Delhi sees new photo

US sees new photo
```

---

Feels like:

```text id="p28"
Single Database
```

---

Benefits:

✅ Always correct

---

Costs:

❌ Higher latency

❌ More coordination

---

# Eventual Consistency

After a write:

Some servers update immediately.

Others update later.

---

Example:

Profile photo updated.

---

Mumbai:

```text id="p29"
New photo
```

---

Delhi:

```text id="p30"
Old photo
```

for a few seconds.

---

Eventually:

```text id="p31"
All servers agree
```

---

Benefits:

✅ Fast

✅ Highly available

---

Costs:

❌ Temporary stale reads

---

# Real Example

Instagram Like Count.

You like a post.

You see:

```text id="p32"
101 Likes
```

Friend sees:

```text id="p33"
100 Likes
```

for a few seconds.

Normal.

---

# Read-After-Write Consistency

Common middle ground.

---

Guarantee:

```text id="p34"
Writer immediately sees own update
```

Others may see it later.

---

Example:

You update profile.

Refresh page.

You see new profile.

Other users may not yet.

---

# Consistency Spectrum

```text id="p35"
Strong

↓

Read After Write

↓

Eventual
```

---

# 🔥 28. DISTRIBUTED TRANSACTIONS

# The Problem

Imagine:

```text id="p36"
Order Service

Inventory Service

Payment Service
```

Each owns its own database.

---

Order Flow:

```text id="p37"
Reserve Inventory

Charge Card

Create Order
```

---

# Failure Scenario

Inventory:

```text id="p38"
Success
```

---

Payment:

```text id="p39"
Success
```

---

Order Creation:

```text id="p40"
Failure
```

---

Final State:

```text id="p41"
Inventory Reserved

Money Charged

Order Missing
```

Bad.

---

# Traditional Solution: Two Phase Commit (2PC)

Coordinator asks:

```text id="p42"
Can everyone commit?
```

---

Services reply:

```text id="p43"
Yes
```

---

Coordinator:

```text id="p44"
Commit
```

---

Problems:

```text id="p45"
Slow

Blocking

Poor Scalability
```

Rarely used in modern systems.

---

# Modern Solution: Saga Pattern

Instead of rollback:

Use compensating actions.

---

Flow:

```text id="p46"
Reserve Inventory

Charge Card

Create Order
```

---

Order creation fails.

---

Compensation:

```text id="p47"
Refund Card

Release Inventory
```

---

System returns to valid state.

---

# Mental Model

Traditional Transaction:

```text id="p48"
ROLLBACK
```

---

Saga:

```text id="p49"
UNDO
```

using compensating transactions.

---

# Choreography Saga

No central controller.

---

Services communicate using events.

Example:

```text id="p50"
Order Created
```

↓

Inventory Service

↓

Inventory Reserved

↓

Payment Service

↓

Payment Completed

---

Each service reacts to events.

---

# Orchestration Saga

Central coordinator exists.

---

Architecture:

```text id="p51"
Coordinator

↓

Inventory

↓

Payment

↓

Order
```

---

Coordinator decides next step.

If failure occurs:

Coordinator triggers compensations.

---

# Real Examples

* Amazon Orders
* Hotel Booking
* Flight Reservation
* Ticket Booking

---

# 🔥 29. EVENT SOURCING

# Traditional Database

Store current state.

---

Example:

| Account | Balance |
| ------- | ------- |
| 1       | 5000    |

---

Question:

```text id="p52"
How did balance become 5000?
```

Unknown.

---

# Event Sourcing

Store every event.

---

Events:

| Event        |
| ------------ |
| Deposit 1000 |
| Deposit 2000 |
| Withdraw 500 |
| Salary 2500  |

---

Current balance:

```text id="p53"
1000
+2000
-500
+2500
=
5000
```

---

# Traditional Database

Stores:

```text id="p54"
Current State
```

---

# Event Sourcing

Stores:

```text id="p55"
State Changes
```

---

# Benefits

Complete history.

---

Can replay events.

---

Can rebuild system state.

---

Great for:

* Banking
* Auditing
* Compliance
* Financial Systems

---

# Example Event Table

| id | event_type | amount |
| -- | ---------- | ------ |
| 1  | DEPOSIT    | 1000   |
| 2  | DEPOSIT    | 2000   |
| 3  | WITHDRAW   | 500    |

---

# Event Store

Think of it as:

```text id="p56"
Immutable Log
```

Events are never modified.

Only appended.

---

# Challenges

Storage grows.

---

Complexity increases.

---

Requires projections/read models.

---

# 🔥 30. CQRS

# Full Form

Command Query Responsibility Segregation

---

# Problem

Reads and writes often have different requirements.

---

Example:

Instagram.

---

Writes:

```text id="p57"
Create Post

Like Post

Comment
```

---

Reads:

```text id="p58"
View Feed

Search Posts

View Profile
```

---

Traffic:

```text id="p59"
Writes = 1,000/sec

Reads = 100,000/sec
```

Huge difference.

---

# Traditional Architecture

```text id="p60"
Same Database

Same Model

Same Queries
```

for both reads and writes.

---

# CQRS Solution

Separate read model and write model.

---

Architecture:

```text id="p61"
Write Side

↓

Events

↓

Read Side
```

---

# Command Side

Handles:

```text id="p62"
Create

Update

Delete
```

---

Focus:

```text id="p63"
Correctness
```

---

# Query Side

Handles:

```text id="p64"
Read Operations
```

---

Focus:

```text id="p65"
Speed
```

---

# Example

User creates post.

---

Write DB:

```text id="p66"
Store Post
```

---

Emit Event:

```text id="p67"
Post Created
```

---

Read Model Updated.

---

Users viewing feed hit:

```text id="p68"
Read Database
```

instead of write database.

---

# Benefits

✅ Fast reads

✅ Independent scaling

✅ Optimized models

---

# Tradeoffs

❌ More complexity

❌ Eventual consistency

❌ More infrastructure

---

# CQRS + Event Sourcing

Frequently used together.

---

Flow:

```text id="p69"
Command

↓

Event Store

↓

Read Model

↓

Queries
```

---

# Example

Bank Account:

Deposit Command

↓

Deposit Event

↓

Balance Projection

↓

Account Query

---

# PHASE 7 BIG PICTURE

All concepts solve different distributed-system problems.

---

# CAP

Answers:

```text id="p70"
What happens when network breaks?
```

---

# Consistency Models

Answers:

```text id="p71"
How fresh must data be?
```

---

# Distributed Transactions

Answers:

```text id="p72"
How do multiple services stay consistent?
```

---

# Event Sourcing

Answers:

```text id="p73"
How do we keep complete history?
```

---

# CQRS

Answers:

```text id="p74"
How do we optimize reads and writes independently?
```

---

# Evolution of System Design

```text id="p75"
Single Database
        ↓
Replication
        ↓
Sharding
        ↓
Microservices
        ↓
CAP Tradeoffs
        ↓
Consistency Models
        ↓
Saga Pattern
        ↓
Event Sourcing
        ↓
CQRS
```

---

# Senior Engineer Takeaway

Distributed systems are not about finding perfect solutions.

They are about choosing the right tradeoffs.

The most important realization is:

```text id="p76"
In distributed systems,

Failures are normal,

Network problems are normal,

Temporary inconsistency is normal.
```

Good systems are designed to recover gracefully, remain available when possible, and keep business data consistent over time.
