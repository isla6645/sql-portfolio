# 01 — Advanced T-SQL: Window Functions, Pivoting & Grouping Sets

Ten advanced T-SQL queries against a SQL Server sales database. **Individual work** submitted as part of a 6-person group's HW7 assignment ("Beyond the Fundamentals of Querying") for CSCI 331 at CUNY Queens College.

## Schema context

Queries run against a normalized e-commerce schema:
- `Sales` — Customer, Order, OrderDetail
- `HumanResources` — Employee
- `Production` — referenced for joins

## Techniques demonstrated

| # | Technique | T-SQL Features |
|---|---|---|
| 1 | Ranking customer orders by value | `RANK()`, `DENSE_RANK()` with `PARTITION BY` |
| 2 | Sequential ordering per employee | `ROW_NUMBER() OVER(PARTITION BY ... ORDER BY ...)` |
| 3 | Running total of monthly sales | Windowed `SUM() OVER(ORDER BY ... ROWS BETWEEN UNBOUNDED PRECEDING)` |
| 4 | Order-over-order delta per customer | `LAG()`, `LEAD()` for time-series differencing |
| 5 | Pivot order counts by year | `PIVOT` operator (rows → columns) |
| 6 | Unpivot back to long format | `UNPIVOT` operator (columns → rows) |
| 7 | Multi-dimensional totals | `GROUPING SETS` for selective subtotals |
| 8 | Time hierarchy subtotals | `ROLLUP` over year / quarter / month |
| 9 | Pivoting customer totals by employee | `PIVOT` with aggregated quantities |
| 10 | All-subset aggregation | `CUBE` with `GROUPING_ID()` for subtotal labeling |

## Files

- `Individual_GroupNumber5_HW7_NadiaIslam.ipynb` — Jupyter notebook with the 10 queries, each accompanied by a written explanation of the outer query, logic, and result

## Running the queries

The notebook uses Jupyter's `%%sql` magic.

```bash
pip install jupysql sqlalchemy pyodbc
```

Then point the `%sql` connection at a SQL Server instance containing the sales schema and execute cells in order.
