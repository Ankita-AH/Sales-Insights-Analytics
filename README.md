# Sales Insights Data Analysis Project

## Database Setup

The project database is provided in the **`db_dump.sql`** file.

### Steps to Import the Database

1. Download the `db_dump.sql` file.
2. Open MySQL Workbench (or your preferred MySQL client).
3. Create a new database (optional).
4. Import the `db_dump.sql` file into your MySQL server.

---

# Data Analysis Using SQL

## 1. Display All Customer Records

```sql
SELECT *
FROM customers;
```

## 2. Display the Total Number of Customers

```sql
SELECT COUNT(*)
FROM customers;
```

## 3. Display All Transactions from the Chennai Market

> **Market Code:** `Mark001`

```sql
SELECT *
FROM transactions
WHERE market_code = 'Mark001';
```

## 4. Display Distinct Product Codes Sold in Chennai

```sql
SELECT DISTINCT product_code
FROM transactions
WHERE market_code = 'Mark001';
```

## 5. Display Transactions Made in US Dollars

```sql
SELECT *
FROM transactions
WHERE currency = 'USD';
```

## 6. Display Transactions from the Year 2020

```sql
SELECT
    transactions.*,
    date.*
FROM transactions
INNER JOIN date
    ON transactions.order_date = date.date
WHERE date.year = 2020;
```

## 7. Calculate Total Revenue in 2020

```sql
SELECT SUM(transactions.sales_amount) AS total_revenue
FROM transactions
INNER JOIN date
    ON transactions.order_date = date.date
WHERE date.year = 2020
  AND (
        transactions.currency = 'INR\r'
        OR transactions.currency = 'USD\r'
      );
```

## 8. Calculate Total Revenue in January 2020

```sql
SELECT SUM(transactions.sales_amount) AS total_revenue
FROM transactions
INNER JOIN date
    ON transactions.order_date = date.date
WHERE date.year = 2020
  AND date.month_name = 'January'
  AND (
        transactions.currency = 'INR\r'
        OR transactions.currency = 'USD\r'
      );
```

## 9. Calculate Total Revenue in Chennai (2020)

```sql
SELECT SUM(transactions.sales_amount) AS total_revenue
FROM transactions
INNER JOIN date
    ON transactions.order_date = date.date
WHERE date.year = 2020
  AND transactions.market_code = 'Mark001';
```

---

# Data Analysis Using Power BI

## Create a Normalized Sales Amount Column

Since the dataset contains both **INR** and **USD** transactions, create a new column in **Power Query** to convert all USD sales into INR for consistent analysis.

### Power Query Formula

```powerquery
= Table.AddColumn(
    #"Filtered Rows",
    "norm_amount",
    each if [currency] = "USD"
        or [currency] = "USD#(cr)"
    then [sales_amount] * 75
    else [sales_amount],
    type any
)
```

---

# Project Workflow

1. Import the provided SQL database.
2. Explore and analyse the dataset using SQL queries.
3. Connect the MySQL database to Power BI.
4. Create the `norm_amount` column in Power Query.
5. Build interactive dashboards to analyse sales performance and generate business insights.
