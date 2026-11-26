# Retail Sales Analysis Using SQL

A data analysis project using **PostgreSQL** to explore retail transactions, analyze customer purchasing behavior, and identify sales trends through SQL queries.

## Project Overview

This project focuses on analyzing retail sales data to answer business-oriented questions and extract meaningful insights.

Using SQL, I performed data exploration, data cleaning, aggregation, and time-based analysis to understand sales performance across different product categories, customer demographics, and purchasing periods.

The project demonstrates practical SQL skills, including filtering, grouping, aggregate functions, Common Table Expressions (CTEs), subqueries, and window functions.

## Objectives

- Explore and understand retail transaction data.
- Identify and handle missing values.
- Analyze sales performance across product categories.
- Examine customer purchasing patterns and spending behavior.
- Identify top customers based on total sales.
- Analyze monthly sales trends and high-performing months.
- Understand customer purchasing activity across different time periods.
- Apply SQL concepts to solve practical business questions.

## Technology Stack

| Technology | Purpose |
|---|---|
| PostgreSQL | Database management and querying |
| SQL | Data exploration and analysis |
| CSV | Dataset storage and import |

## Dataset Description

The project uses a retail sales dataset containing approximately 2,000 transaction records.

The dataset includes the following fields:

| Column | Description |
|---|---|
| transactions_id | Unique transaction identifier |
| sale_date | Date of transaction |
| sale_time | Time of transaction |
| customer_id | Customer identifier |
| gender | Customer gender |
| age | Customer age |
| category | Product category |
| quantity | Quantity purchased |
| price_per_unit | Price per unit |
| cogs | Cost of goods sold |
| total_sale | Total transaction amount |

**Note:** The supplied CSV has a column named `quantiy` (a spelling variation). Map or rename it to `quantity` when importing into the PostgreSQL table.

## Project Structure

```text
retail-sales-sql-analysis/
│
├── README.md
├── postgres.session.sql
├── SQL - Retail Sales Analysis_utf.csv
└── .gitignore
```

## Database Setup

Create a database in PostgreSQL and execute the following SQL statement to create the retail sales table.

```sql
CREATE TABLE retail_sales
(
    transactions_id INT PRIMARY KEY,
    sale_date DATE,
    sale_time TIME,
    customer_id INT,
    gender VARCHAR(10),
    age INT,
    category VARCHAR(35),
    quantity INT,
    price_per_unit FLOAT,
    cogs FLOAT,
    total_sale FLOAT
);
```

Import the supplied CSV file into the `retail_sales` table using pgAdmin or PostgreSQL's import functionality.

Ensure that the CSV's `quantiy` column is mapped to the table's `quantity` column.

## Analysis Performed

### 1. Data Exploration

Explored the dataset to understand its structure and transaction records.

```sql
SELECT * FROM retail_sales;
```

Examined the total number of transactions, unique customers, and product categories.

```sql
SELECT COUNT(*) AS total_sales
FROM retail_sales;

SELECT COUNT(DISTINCT customer_id) AS total_customers
FROM retail_sales;

SELECT COUNT(DISTINCT category) AS total_categories
FROM retail_sales;
```

### 2. Data Cleaning

Identified records containing missing values across important columns.

```sql
SELECT *
FROM retail_sales
WHERE
    sale_date IS NULL
    OR sale_time IS NULL
    OR customer_id IS NULL
    OR gender IS NULL
    OR age IS NULL
    OR category IS NULL
    OR quantity IS NULL
    OR price_per_unit IS NULL
    OR cogs IS NULL;
```

The project also includes a DELETE query to remove records with missing values. Review the affected records before executing destructive operations.

### 3. Sales Analysis

Analyzed sales performance across product categories using aggregate functions.

```sql
SELECT
    category,
    SUM(total_sale) AS total_sales_amount
FROM retail_sales
GROUP BY category;
```

Retrieved transactions above a specified sales value.

```sql
SELECT *
FROM retail_sales
WHERE total_sale > 1000;
```

### 4. Customer Analysis

Analyzed transaction counts by gender and product category.

```sql
SELECT
    gender,
    category,
    COUNT(transactions_id) AS total_transactions
FROM retail_sales
GROUP BY gender, category;
```

Identified the top five customers based on total spending.

```sql
SELECT
    customer_id,
    SUM(total_sale) AS total_spending
FROM retail_sales
GROUP BY customer_id
ORDER BY total_spending DESC
LIMIT 5;
```

Analyzed unique customers and quantities across product categories.

```sql
SELECT
    category,
    COUNT(DISTINCT customer_id) AS unique_customers,
    SUM(quantity) AS total_quantity
FROM retail_sales
GROUP BY category;
```

### 5. Time-Based Analysis

Calculated average sales for each month and identified the highest-average-sales month in each year using the RANK() window function.

```sql
SELECT year, month, avg_sale
FROM
(
    SELECT
        EXTRACT(YEAR FROM sale_date) AS year,
        EXTRACT(MONTH FROM sale_date) AS month,
        AVG(total_sale) AS avg_sale,
        RANK() OVER (
            PARTITION BY EXTRACT(YEAR FROM sale_date)
            ORDER BY AVG(total_sale) DESC
        ) AS rank
    FROM retail_sales
    GROUP BY 1, 2
) AS ranked_sales
WHERE rank = 1;
```

Categorized transactions into Morning, Afternoon, and Evening shifts using a Common Table Expression (CTE).

```sql
WITH hour_based_sales AS
(
    SELECT *,
        CASE
            WHEN EXTRACT(HOUR FROM sale_time) < 12
                THEN 'Morning'
            WHEN EXTRACT(HOUR FROM sale_time) BETWEEN 12 AND 17
                THEN 'Afternoon'
            ELSE 'Evening'
        END AS shift
    FROM retail_sales
)
SELECT
    shift,
    COUNT(*) AS total_orders
FROM hour_based_sales
GROUP BY shift;
```

## Key SQL Concepts Demonstrated

- SELECT, WHERE, ORDER BY
- GROUP BY and HAVING
- Aggregate functions: SUM(), AVG(), COUNT()
- DISTINCT and filtering
- Subqueries
- Common Table Expressions (CTEs)
- CASE statements
- Window functions: RANK()
- Date and time extraction using EXTRACT()
- Customer and category-level analysis

## Key Findings and Analysis Areas

The analysis focuses on:

- Category-wise sales performance.
- Customer purchasing patterns across different product categories.
- Identification of high-spending customers.
- Monthly average sales comparisons.
- Best-performing months within each year.
- Distribution of transactions across Morning, Afternoon, and Evening shifts.

These queries provide a foundation for understanding retail sales patterns and customer behavior.

## How to Run the Project

1. Install PostgreSQL.
2. Create a database for the retail sales analysis.
3. Create the `retail_sales` table using the SQL schema provided above.
4. Import the supplied CSV dataset, mapping `quantiy` to `quantity`.
5. Open `postgres.session.sql` in pgAdmin or another PostgreSQL SQL editor.
6. Execute the queries individually to explore the data and reproduce the analysis.

## Conclusion

This project provided practical experience in using PostgreSQL to analyze retail transaction data and answer business-oriented questions.

By applying aggregation, filtering, CTEs, subqueries, and window functions, I developed a better understanding of how SQL can be used to transform raw transactional data into useful analytical information.

The project strengthened my SQL problem-solving skills and provided hands-on experience with data exploration, customer analysis, and sales performance analysis.

## Acknowledgments

Special thanks to [Najir H.](https://github.com/najirh) for providing the retail sales dataset and practice questions that inspired this project.

The SQL solutions, analysis, documentation, and project implementation are presented as my independent learning work.

## Author

**Gopimohan Mukherjee**

GitHub: [YOUR_GITHUB_PROFILE](https://github.com/YOUR_USERNAME)
