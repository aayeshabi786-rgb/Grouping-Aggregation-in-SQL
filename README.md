# Grouping-Aggregation-in-SQL

**Grouping & Aggregation** are used to **summarize data** by applying aggregate functions (`SUM`, `COUNT`, `AVG`, etc.) on groups of rows instead of individual rows.
## 1️⃣ GROUP BY
### What it does
GROUP BY` **groups rows with the same values** in specified columns so aggregate functions can be applied.
### Syntax

```sql
SELECT column_name, AGG_FUNCTION(column)
FROM table_name
GROUP BY column_name;
```

### Example

Total sales by product:

```sql
SELECT product_id, SUM(amount) AS total_sales
FROM sales
GROUP BY product_id;
```

📌 **Key Rules**

* Every selected column must be either:

  * In `GROUP BY`, or
  * Inside an aggregate function
* Executes **after WHERE**, **before HAVING**

---

## 2️⃣ HAVING

### What it does

`HAVING` **filters grouped data**.
`WHERE` cannot filter aggregates — that’s why `HAVING` exists.

### Syntax

```sql
SELECT column, AGG_FUNCTION(column)
FROM table
GROUP BY column
HAVING condition;
```

### Example

Products with total sales greater than 1,00,000:

```sql
SELECT product_id, SUM(amount) AS total_sales
FROM sales
GROUP BY product_id
HAVING SUM(amount) > 100000;
```

### WHERE vs HAVING

| Clause | Filters                    |
| ------ | -------------------------- |
| WHERE  | Rows (before grouping)     |
| HAVING | Groups (after aggregation) |

💬 **Interview line**

> “WHERE filters rows, HAVING filters aggregated results.”

---

## 3️⃣ ROLLUP

### What it does

`ROLLUP` generates **hierarchical subtotals + grand totals**.

### Syntax

```sql
GROUP BY ROLLUP (column1, column2)
```

### Example

Sales by year and month with subtotals:

```sql
SELECT year, month, SUM(amount) AS total_sales
FROM sales
GROUP BY ROLLUP (year, month);
```

📌 **Output includes**

* Month totals
* Year totals
* Grand total

✅ Best for **summary reports**

---

## 4️⃣ CUBE

### What it does

`CUBE` generates **all possible combinations of groupings**.

### Syntax

```sql
GROUP BY CUBE (column1, column2)
```

### Example

Sales summary by region and product:

```sql
SELECT region, product, SUM(amount) AS total_sales
FROM sales
GROUP BY CUBE (region, product);
```

📌 **Includes**

* Region + Product
* Region only
* Product only
* Grand total

⚠️ Produces **more rows** than ROLLUP.

---

## ROLLUP vs CUBE

| Feature             | ROLLUP  | CUBE   |
| ------------------- | ------- | ------ |
| Hierarchical totals | ✅ Yes   | ❌ No   |
| All combinations    | ❌ No    | ✅ Yes  |
| Output size         | Smaller | Larger |

---

## 5️⃣ PIVOT

### What it does

`PIVOT` **converts rows into columns**.

### Syntax (SQL Server / Oracle style)

```sql
PIVOT (
    AGG_FUNCTION(column)
    FOR column IN (value1, value2, ...)
)
```

### Example

Monthly sales as columns:

```sql
SELECT *
FROM (
    SELECT month, amount FROM sales
) src
PIVOT (
    SUM(amount)
    FOR month IN ('Jan', 'Feb', 'Mar')
) p;
```

📌 Used in:

* Dashboards
* Crosstab reports
* Excel-style views

---

## 6️⃣ UNPIVOT

### What it does

`UNPIVOT` **converts columns back into rows**.

### Syntax

```sql
UNPIVOT (
    column FOR new_column IN (col1, col2, col3)
)
```

### Example

Convert monthly columns into rows:

```sql
SELECT *
FROM sales_pivot
UNPIVOT (
    amount FOR month IN (Jan, Feb, Mar)
) u;
```

✅ Useful for:

* Normalizing data
* Preparing data for analysis

---

* Using `WHERE` with aggregates ❌
* Missing columns in `GROUP BY`
* Using `CUBE` on large datasets unintentionally
* Expecting PIVOT to work same across all databases

---

