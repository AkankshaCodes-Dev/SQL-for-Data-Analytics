# Day 23 – SQL: Common Table Expressions (CTEs)

## 1. What is a CTE?

CTE stands for Common Table Expression.

A CTE is a temporary result set created using the `WITH` keyword. It makes complex SQL queries easier to read, understand and organize.

### 2. Basic Syntax

```sql
WITH cte_name AS (
    SELECT column1, column2
    FROM table_name
)
SELECT *
FROM cte_name;
```

### 3. Example 1 – Employees with Salary Greater Than 40,000

```sql
WITH HighSalary AS (
    SELECT *
    FROM Employees
    WHERE salary > 40000
)
SELECT *
FROM HighSalary;
```

### 4. Example 2 – Total Salary by Department

```sql
WITH DepartmentTotal AS (
    SELECT
        department,
        SUM(salary) AS total_salary
    FROM Employees
    GROUP BY department
)
SELECT *
FROM DepartmentTotal;
```

**Expected result:**

| Department | Total Salary |
|---|---:|
| IT | 155000 |
| HR | 35000 |
| Sales | 40000 |

### 5. Example 3 – Departments with Average Salary Greater Than 40,000

```sql
WITH DepartmentAverage AS (
    SELECT
        department,
        AVG(salary) AS avg_salary
    FROM Employees
    GROUP BY department
)
SELECT *
FROM DepartmentAverage
WHERE avg_salary > 40000;
```

### 6. Multiple CTEs

```sql
WITH DepartmentTotal AS (
    SELECT department, SUM(salary) AS total_salary
    FROM Employees
    GROUP BY department
),
HighPayDepartments AS (
    SELECT *
    FROM DepartmentTotal
    WHERE total_salary > 40000
)
SELECT *
FROM HighPayDepartments;
```

### 7. CTE vs Subquery

| Subquery | CTE |
|---|---|
| Written inside another query | Starts with WITH |
| Can be difficult to read when nested | Easier to organize |
| Useful for smaller queries | Useful for breaking complex queries into steps |

### 8. Practice Questions

1. Find employees whose salary is greater than 40,000 using a CTE.
2. Find the total salary of each department using a CTE.
3. Find departments whose average salary is greater than 40,000.

### 9. Key Takeaways

- CTE stands for Common Table Expression.
- The `WITH` clause creates a CTE.
- CTEs improve query readability.
- CTEs can be used with `GROUP BY`, `SUM()` and `AVG()`.
- Multiple CTEs can be used in one SQL statement.

**Day 23 – SQL Learning Completed**
