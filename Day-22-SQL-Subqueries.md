# DAY 22 — SQL: SUBQUERIES

## Topics Covered

- Introduction to subqueries
- Inner query and outer query
- Subqueries in WHERE clause
- Subqueries in FROM clause
- Comparing values using subqueries
- Finding above-average employees
- Finding expensive products
- Using subqueries for data analysis

---

## 1. Introduction

A subquery is a SQL query written inside another SQL query.

It is used when one query needs the result of another query to perform a task.

A subquery generally contains:

- Inner Query: Executes to produce a result.
- Outer Query: Uses the result of the inner query.

## 2. Sample Dataset — Employees

| employee_id | name | salary |
|---|---|---:|
| 1 | Akash | 25000 |
| 2 | Ravi | 40000 |
| 3 | Priya | 30000 |
| 4 | Sneha | 50000 |

## 3. Subquery in WHERE Clause

A subquery inside WHERE is used to filter records based on the result of another query.

### Syntax

```sql
SELECT columns
FROM table_name
WHERE column_name operator (
    SELECT column_name
    FROM table_name
);
```

### Example 1 — Find Employees Earning Above Average Salary

```sql
SELECT *
FROM Employees
WHERE salary > (
    SELECT AVG(salary)
    FROM Employees
);
```

### Explanation

1. Inner query calculates the average salary.
2. Average salary = ₹36,250.
3. Outer query selects employees earning more than ₹36,250.

### Expected Output

| employee_id | name | salary |
|---|---|---:|
| 2 | Ravi | 40000 |
| 4 | Sneha | 50000 |

### Example 2 — Find Products Costing More Than Average Price

```sql
SELECT *
FROM Products
WHERE price > (
    SELECT AVG(price)
    FROM Products
);
```

This query returns products whose prices are greater than the average product price.

## 4. Subquery in FROM Clause

A subquery inside FROM creates a temporary result that can be used like a table.

It is also called a derived table.

### Syntax

```sql
SELECT columns
FROM (
    SELECT columns
    FROM table_name
) AS temporary_table;
```

### Example — Find Departments with Average Salary Above ₹30,000

```sql
SELECT *
FROM (
    SELECT department,
           AVG(salary) AS average_salary
    FROM Employees
    GROUP BY department
) AS dept_summary
WHERE average_salary > 30000;
```

### Explanation

1. Inner query groups employees by department.
2. It calculates the average salary for each department.
3. The result is treated as a temporary table.
4. Outer query selects departments with average salary above ₹30,000.

**Note:** A FROM subquery requires an alias in MySQL.

## 5. WHERE Subquery vs FROM Subquery

| Feature | WHERE Subquery | FROM Subquery |
|---|---|---|
| Purpose | Filters records | Creates a derived table |
| Usage | Conditions | Intermediate results |
| Common example | Above-average salary | Department-wise average |

## 6. Practical Business Examples

Subqueries are useful for answering business questions such as:

- Which employees earn more than average salary?
- Which products are more expensive than average?
- Which customers have placed orders?
- Which products have prices above a selected benchmark?
- Which departments have higher average salaries?

## 7. Practice Questions

### Beginner Level

1. Find employees earning more than average salary.
2. Find products costing less than average price.

### Intermediate Level

3. Find employees earning the maximum salary using a subquery.
4. Find products whose price is both greater than ₹5,000 and greater than the average product price.
5. Use a FROM subquery to calculate average salary department-wise.

## 8. Key Takeaways

- A subquery is a query inside another query.
- The inner query provides a result to the outer query.
- WHERE subqueries help filter records.
- FROM subqueries create derived tables.
- Subqueries are useful for comparisons and business analysis.

## Completion Checklist

- [ ] Understood subqueries
- [ ] Practised inner and outer queries
- [ ] Used subqueries in WHERE
- [ ] Used subqueries in FROM
- [ ] Practised above-average comparisons
- [ ] Completed SQL practice questions

**Day 22 SQL — Completed / In Progress**
