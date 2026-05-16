# MYSQL-project-01
# Retail Sales Analysis SQL Project

USE retail_project1;
-- 1. Database Setup

CREATE TABLE retail_sales (
    transactions_id INT PRIMARY KEY,
    sale_date DATE,
    sale_time TIME,
    customer_id INT,
    gender VARCHAR(15),
    age INT,
    category VARCHAR(35),
    quantity INT,
    price_per_unit FLOAT,
    cogs FLOAT,
    total_sale FLOAT
);

--  Data Exploration & Cleaning

SELECT 
    *
FROM
    retail_sales
WHERE
    total_sale IS NULL OR cogs IS NULL
        OR price_per_unit IS NULL
        OR quantity IS NULL
        OR category IS NULL
        OR age IS NULL
        OR gender IS NULL
        OR customer_id IS NULL
        OR sale_time IS NULL
        OR sale_date IS NULL
        OR transactions_id IS NULL
;




-- Find all missing transaction IDs
SELECT id AS missing_transaction_id
FROM (
    SELECT a.transactions_id + 1 AS id
    FROM retail_sales a
    LEFT JOIN retail_sales b 
        ON a.transactions_id + 1 = b.transactions_id
    WHERE b.transactions_id IS NULL
    AND a.transactions_id < (SELECT MAX(transactions_id) FROM retail_sales)
) AS missing_ids
ORDER BY missing_transaction_id;


-- *Write a SQL query to retrieve all columns for sales made on '2022-11-05**:

select * FROM retail_sales 
WHERE sale_date = '2022-11-05';

-- **Write a SQL query to retrieve all transactions where the category is 'Clothing' and the quantity sold is more than 4 in the month of Nov-2022**:


SELECT *
FROM retail_sales
WHERE category = 'Clothing'
  AND quantity >= 4
  AND DATE_FORMAT(sale_date,'%Y-%m') = '2022-11';
  
  

-- *Write a SQL query to calculate the total sales (total_sale) for each category.**:
SELECT DISTINCT category FROM retail_sales;


select category,SUM(total_sale) FROM retail_sales 
GROUP BY category;



-- Write a SQL query to find the average age of customers who purchased items from the 'Beauty' category
SELECT AVG(age) AS AVG_AGE FROM retail_sales 
WHERE category = 'Beauty';

SELECT ROUMD AVG_AGE FROM retail_sales WHERE category = 'beauty';

-- Write a SQL query to find all transactions where the total_sale is greater than 1000.

SELECT * FROM retail_sales
 WHERE total_sale >'1000';


-- Write a SQL query to find the total number of transactions (transaction_id) made by each gender in each category.**:



SELECT 
    gender,
    category,
    COUNT(transactions_id) AS total_transactions
FROM retail_sales
GROUP BY gender, category
ORDER BY total_transactions ASC;

-- Write a SQL query to calculate the average sale for each month. Find out best selling month in each year**

SELECT 
    YEAR(sale_date) AS year,
    MONTH(sale_date) AS month,
    AVG(total_sale) AS avg_sale,
    SUM(total_sale) AS total_sales
FROM retail_sales
GROUP BY YEAR(sale_date), MONTH(sale_date)
ORDER BY year, total_sales DESC;

-- Write a SQL query to find the top 5 customers based on the highest total sales **
SELECT 
    customer_id AS top_5customer,
    total_sale AS highest_sales
FROM retail_sales
ORDER BY highest_sales DESC
LIMIT 5;



SELECT 
customer_id AS top_5customer,
total_sale AS highest_sales
FROM retail_sales
ORDER BY highest_sales DESC;


-- Write a SQL query to find the number of unique customers who purchased items from each category

SELECT DISTINCT customer_id FROM retail_sales;


SELECT 
    category,
    COUNT(DISTINCT customer_id) AS unique_customers
FROM retail_sales
GROUP BY category;


-- Write a SQL query to create each shift and number of orders (Example Morning <12, Afternoon Between 12 & 17, Evening >17)



SELECT 
    CASE
        WHEN HOUR(sale_time) < 12 THEN 'Morning'
        WHEN HOUR(sale_time) BETWEEN 12 AND 17 THEN 'Afternoon'
        ELSE 'Evening'
    END AS shift,
    
    COUNT(*) AS number_of_orders
FROM retail_sales
GROUP BY shift;


-- END OF PROJECT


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

1. **Clone the Repository**: Clone this project repository from GitHub.
2. **Set Up the Database**: Run the SQL scripts provided in the `database_setup.sql` file to create and populate the database.
3. **Run the Queries**: Use the SQL queries provided in the `analysis_queries.sql` file to perform your analysis.
4. **Explore and Modify**: Feel free to modify the queries to explore different aspects of the dataset or answer additional business questions.


- **LinkedIn**: [Connect with me professionally](www.linkedin.com/in/abhijeet-kishan)


Thank you for your support, and I look forward to connecting with you!
