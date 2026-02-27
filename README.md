# E-Commerce-Sales-Analysis-Using-SQL
# E-Commerce Sales Analysis using SQL (PostgreSQL)

## Project Overview
This project focuses on analyzing an E-commerce dataset using SQL to extract meaningful business insights.  
The goal is to practice real-world SQL concepts such as data cleaning, table joins, aggregation, and business analysis.

The dataset was imported into PostgreSQL and multiple SQL queries were written to analyze sales performance, customer distribution, and revenue trends.

---

## Dataset Source
Dataset downloaded from Kaggle:
Brazilian E-Commerce Public Dataset (Olist)

https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

The dataset contains multiple relational tables such as:
- Orders
- Customers
- Order Items
- Payments
- Products

---

## Tools & Technologies Used
- SQL  
- PostgreSQL  
- pgAdmin  
- GitHub  

---

## Database Tables Used

### 1. Orders
Contains order-level information including order ID and purchase timestamp.

### 2. Customers
Contains customer location details such as city and state.

### 3. Order Items
Contains product-level order information including price and freight value.

### 4. Payments
Contains payment details for each order.

---

## SQL Concepts Applied
- SELECT statements  
- WHERE filtering  
- GROUP BY  
- ORDER BY  
- Aggregate Functions (SUM, COUNT, AVG)  
- INNER JOIN  
- Multi-table JOIN  
- Date Functions  
- Data Cleaning (NULL handling)

---

## Business Questions Solved

1. What is the total revenue generated?
2. How many total orders are placed?
3. What is the monthly order trend?
4. Which states generate the highest number of orders?
5. Which states generate the highest revenue?
6. What is the average order value?

---

## Sample SQL Queries

-- Creating Tables

CREATE TABLE orders (
order_id TEXT PRIMARY KEY,
customer_id TEXT,
order_status TEXT,
order_purchase_timestamp TIMESTAMP
);


CREATE TABLE customers (
customer_id TEXT PRIMARY KEY,
customer_unique_id TEXT,
customer_city TEXT,
customer_state TEXT
);

CREATE TABLE order_items (
order_id TEXT,
order_item_id INT,
product_id TEXT,
seller_id TEXT,
price FLOAT,
freight_value FLOAT
);

CREATE TABLE payments (
order_id TEXT,
payment_sequential INT,
payment_type TEXT,
payment_installments INT,
payment_value FLOAT
);

SELECT * FROM orders;
SELECT * FROM customers;
SELECT * FROM payments;
SELECT * FROM order_items;

-- Check Null Values
SELECT * FROM orders

WHERE order_purchase_timestamp IS NULL;

-- Business Analysis Queries

SELECT SUM(payment_value) as Total_Revenue
FROM payments


SELECT COUNT(order_id) as total_orders
FROM orders;

SELECT DATE_TRUNC('month',order_purchase_timestamp) as month,
count(order_id) as total_orders
from orders
GROUP BY month
ORDER BY month DESC

SELECT c.customer_state,
COUNT(o.order_id) as total_orders
from orders o
join customers c
on o.customer_id = c.customer_id
GROUP BY c.customer_state
ORDER BY total_orders DESC


SELECT 
c.customer_state,
SUM(p.payment_value) AS revenue
FROM customers c
JOIN orders o 
ON c.customer_id = o.customer_id
JOIN payments p
ON o.order_id = p.order_id
GROUP BY c.customer_state
ORDER BY revenue DESC;


SELECT AVG(payment_value) as 
avg_order_value
FROM payments








```sql
SELECT SUM(payment_value) AS total_revenue
FROM payments;
