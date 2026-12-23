<div align="center">

# Retail Sales Analysis SQL Project

### Retail Analytics · PostgreSQL · SQL · Data Cleaning · Exploratory Data Analysis

![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/Language-SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Analysis](https://img.shields.io/badge/Focus-Data%20Analysis-2E8B57?style=for-the-badge)
![GitHub](https://img.shields.io/badge/Platform-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

**An SQL-based retail sales analysis project** focused on exploring transaction data, checking data quality, and answering business questions to understand sales performance, customer purchasing patterns, and sales trends.

[Overview](#project-overview) · [Objectives](#objectives) · [Dataset](#dataset) · [Repository Structure](#repository-structure) · [SQL Analysis Pipeline](#sql-analysis-pipeline) · [Business Questions](#data-analysis--findings) · [Findings](#findings) · [How to Use](#how-to-use)

</div>

---

## Project Overview

**Project Title:** Retail Sales Analysis  
**Project Level:** Beginner  
**Database:** `p1_retail_db`  
**Database Table:** `retail_sales`

This project demonstrates SQL skills and techniques commonly used by data analysts to explore, clean, and analyze retail sales data. It covers database and table creation, data exploration, missing-value checks, data cleaning, and business-focused SQL analysis using PostgreSQL.

The analysis uses transaction-level retail data to investigate sales by product category, customer demographics, transaction value, monthly performance, and time-of-day shifts.

## Objectives

1. **Set Up the Retail Sales Database:** Create the `p1_retail_db` database and the `retail_sales` table.
2. **Explore the Dataset:** Examine the number of transactions, unique customers, and available product categories.
3. **Perform Data Cleaning:** Identify records with missing values and remove incomplete records from the analysis table.
4. **Conduct Business Analysis:** Use SQL queries to answer 10 business questions about sales, customers, categories, and transaction patterns.
5. **Derive Business Insights:** Summarize customer purchasing patterns, high-value transactions, and sales trends.

## Dataset

The project uses the `Retail_Sales_Dataset.csv` file available in this repository.

| Attribute | Description |
|---|---|
| Dataset file | `Retail_Sales_Dataset.csv` |
| Analysis table | `retail_sales` |
| Transaction ID | Unique identifier for each transaction |
| Sale date and time | Date and time of the transaction |
| Customer ID | Identifier for the customer |
| Gender and age | Customer demographic information |
| Category | Product category |
| Quantity | Number of units sold |
| Price per unit | Selling price of one unit |
| COGS | Cost of goods sold |
| Total sale | Total transaction sales amount |

The dataset is analysed using the columns listed above. No row count or additional dataset statistics are stated here because they are not documented in the current project README.

## Repository Structure

```text
Retail_sales_SQL_Analysis/
│
├── README.md                    # Project documentation
├── Retail_Sales_Analysis.sql    # Database setup, cleaning and analysis queries
└── Retail_Sales_Dataset.csv     # Retail sales dataset
```

## SQL Analysis Pipeline

The SQL work is organized into the following stages:

| Stage | Process | Purpose |
|---|---|---|
| 1 | Database Setup | Create the `p1_retail_db` database and `retail_sales` table. |
| 2 | Data Exploration | Review total records, unique customers, and distinct product categories. |
| 3 | Data Quality Check | Identify records containing missing values in important columns. |
| 4 | Data Cleaning | Delete records with missing values from the analysis table. |
| 5 | Business Analysis | Execute 10 SQL queries to answer retail business questions. |
| 6 | Findings | Summarize sales, customer, category, and transaction-time observations. |

---

### 1. Database Setup

- **Database Creation**: The project starts by creating a database named `p1_retail_db`.
- **Table Creation**: A table named `retail_sales` is created to store the sales data. The table structure includes columns for transaction ID, sale date, sale time, customer ID, gender, age, product category, quantity sold, price per unit, cost of goods sold (COGS), and total sale amount.

```sql
CREATE DATABASE p1_retail_db;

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

### 2. Data Exploration & Cleaning

- **Record Count**: Determine the total number of records in the dataset.
- **Customer Count**: Find out how many unique customers are in the dataset.
- **Category Count**: Identify all unique product categories in the dataset.
- **Null Value Check**: Check for any null values in the dataset and delete records with missing data.

```sql
SELECT COUNT(*) FROM retail_sales;
SELECT COUNT(DISTINCT customer_id) FROM retail_sales;
SELECT DISTINCT category FROM retail_sales;

SELECT * FROM retail_sales
WHERE 
    sale_date IS NULL OR sale_time IS NULL OR customer_id IS NULL OR 
    gender IS NULL OR age IS NULL OR category IS NULL OR 
    quantity IS NULL OR price_per_unit IS NULL OR cogs IS NULL;

DELETE FROM retail_sales
WHERE 
    sale_date IS NULL OR sale_time IS NULL OR customer_id IS NULL OR 
    gender IS NULL OR age IS NULL OR category IS NULL OR 
    quantity IS NULL OR price_per_unit IS NULL OR cogs IS NULL;
```

### 3. Data Analysis & Findings

The following SQL queries were developed to answer specific business questions:

1. **Write a SQL query to retrieve all columns for sales made on '2022-11-05**:
```sql
SELECT *
FROM retail_sales
WHERE sale_date = '2022-11-05';
```

2. **Retrieve all transactions in the 'Clothing' category with a quantity of at least 4 in November 2022:**
```sql
SELECT 
  *
FROM retail_sales
WHERE 
    category = 'Clothing'
    AND 
    TO_CHAR(sale_date, 'YYYY-MM') = '2022-11'
    AND
    quantity >= 4
```

3. **Write a SQL query to calculate the total sales (total_sale) for each category.**:
```sql
SELECT 
    category,
    SUM(total_sale) as net_sale,
    COUNT(*) as total_orders
FROM retail_sales
GROUP BY 1
```

4. **Write a SQL query to find the average age of customers who purchased items from the 'Beauty' category.**:
```sql
SELECT
    ROUND(AVG(age), 2) as avg_age
FROM retail_sales
WHERE category = 'Beauty'
```

5. **Write a SQL query to find all transactions where the total_sale is greater than 1000.**:
```sql
SELECT * FROM retail_sales
WHERE total_sale > 1000
```

6. **Write a SQL query to find the total number of transactions (transaction_id) made by each gender in each category.**:
```sql
SELECT 
    category,
    gender,
    COUNT(*) as total_trans
FROM retail_sales
GROUP 
    BY 
    category,
    gender
ORDER BY 1
```

7. **Write a SQL query to calculate the average sale for each month. Find out best selling month in each year**:
```sql
SELECT 
       year,
       month,
    avg_sale
FROM 
(    
SELECT 
    EXTRACT(YEAR FROM sale_date) as year,
    EXTRACT(MONTH FROM sale_date) as month,
    AVG(total_sale) as avg_sale,
    RANK() OVER(PARTITION BY EXTRACT(YEAR FROM sale_date) ORDER BY AVG(total_sale) DESC) as rank
FROM retail_sales
GROUP BY 1, 2
) as t1
WHERE rank = 1
```

8. **Write a SQL query to find the top 5 customers based on the highest total sales **:
```sql
SELECT 
    customer_id,
    SUM(total_sale) as total_sales
FROM retail_sales
GROUP BY 1
ORDER BY 2 DESC
LIMIT 5
```

9. **Write a SQL query to find the number of unique customers who purchased items from each category.**:
```sql
SELECT 
    category,    
    COUNT(DISTINCT customer_id) as cnt_unique_cs
FROM retail_sales
GROUP BY category
```

10. **Write a SQL query to create each shift and number of orders (Example Morning <12, Afternoon Between 12 & 17, Evening >17)**:
```sql
WITH hourly_sale
AS
(
SELECT *,
    CASE
        WHEN EXTRACT(HOUR FROM sale_time) < 12 THEN 'Morning'
        WHEN EXTRACT(HOUR FROM sale_time) BETWEEN 12 AND 17 THEN 'Afternoon'
        ELSE 'Evening'
    END as shift
FROM retail_sales
)
SELECT 
    shift,
    COUNT(*) as total_orders    
FROM hourly_sale
GROUP BY shift
```

## Findings

- **Customer Demographics**: The dataset includes customers from various age groups, with sales distributed across different categories such as Clothing and Beauty.
- **High-Value Transactions**: Several transactions had a total sale amount greater than 1000, indicating premium purchases.
- **Sales Trends**: Monthly analysis shows variations in sales, helping identify peak seasons.
- **Customer Insights**: The analysis identifies the top-spending customers and the most popular product categories.

## Reports

- **Sales Summary**: A detailed report summarizing total sales, customer demographics, and category performance.
- **Trend Analysis**: Insights into sales trends across different months and shifts.
- **Customer Insights**: Reports on top customers and unique customer counts per category.

## Conclusion

This project serves as a comprehensive introduction to SQL for data analysts, covering database setup, data cleaning, exploratory data analysis, and business-driven SQL queries. The findings from this project can help drive business decisions by understanding sales patterns, customer behavior, and product performance.

## How to Use

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/gokulthash/Retail_sales_SQL_Analysis.git
   ```
2. **Open PostgreSQL:** Use PostgreSQL with pgAdmin or another SQL client.
3. **Create the Database:** Run the database creation statement in `Retail_Sales_Analysis.sql` to create `p1_retail_db`.
4. **Load the Dataset:** Import `Retail_Sales_Dataset.csv` into the `retail_sales` table, ensuring the column order and data types match the table definition in the SQL script.
5. **Run the SQL Script:** Execute the remaining statements in `Retail_Sales_Analysis.sql` to perform data exploration, cleaning, and business analysis.
6. **Explore the Results:** Review the query outputs and modify the queries to investigate additional retail sales questions.

## Author

This project is part of a SQL and data analytics portfolio, demonstrating foundational PostgreSQL skills in database setup, data cleaning, exploratory analysis, and answering business questions with SQL.

