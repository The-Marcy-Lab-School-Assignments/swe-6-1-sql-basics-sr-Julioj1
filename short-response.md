# Short Response: SQL Basics

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a database? Why do we use one instead of storing data in a JavaScript array on your server?

**Your answer:**

A **database** is a system designed to store, organize, and manage data in a structured and persistent way, so it can be efficiently retrieved, updated, and maintained over time.

Instead of just holding data in memory (like a JavaScript array), a database stores data outside of your application, usually on disk or in cloud infrastructure.

## Question 2

What is a primary key? Why does every table need one?

**Your answer:**

A **primary key** is a column used to uniquely identify every record in a table. It acts as a unique "fingerprint" for each row, ensuring that no two rows are identical and that every piece of data is addressable.

## Question 3

In one sentence, describe what this query does in plain English:

```sql
SELECT * FROM books WHERE genre = 'fiction' ORDER BY year DESC LIMIT 5;
```

Aim for something like: _"It returns the 5 most recently published fiction books."_

**Your answer:**

This query returns the five most recently published fiction books from the database in a descending order by year.

## Question 4

Why is it dangerous to run `DELETE FROM books` without a `WHERE` clause? What does it actually do?

**Your answer:**

Running DELETE FROM books without a WHERE clause is **dangerous** because it **immediately** and **permanently** removes every single row from the books table while leaving the empty table structure intact. It is a high-risk operation that can cause total data loss.

## Question 5

What is the difference between `ORDER BY` and `LIMIT`? Could you use one without the other? Give an example to support your answer.

**Your answer:**

ORDER BY sorts query results in ascending or descending order, while LIMIT restricts the total number of rows returned.

Example: SELECT Name, Salary FROM Employees ORDER BY Salary DESC; - This orders the entire table.

SELECT Name, Salary FROM Employees LIMIT 3; - Returns 3 random employees.

SELECT Name, Salary FROM Employees ORDER BY Salary DESC LIMIT 3 - This gives you the top 3 most paid employees.
