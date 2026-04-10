CREATE DATABASE ecommerce_db;
USE ecommerce_db;

----------------------------------
-- CUSTOMERS TABLE

CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name VARCHAR(50),
    city VARCHAR(50)
);

-----------------------------------
-- PRODUCTS TABLE

CREATE TABLE products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(50),
    category VARCHAR(50),
    price DECIMAL(10,2)
);


-------------------------------------
-- ORDERS

CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    order_date DATE,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
-------------------------------------

-- ORDER ITEMS

CREATE TABLE order_items (
    order_item_id INT PRIMARY KEY,
    order_id INT,
    product_id INT,
    quantity INT,
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);



-----------------------------------------

-- PAYMENTS

CREATE TABLE payments (
    payment_id INT PRIMARY KEY,
    order_id INT,
    payment_mode VARCHAR(20),
    amount DECIMAL(10,2),
    FOREIGN KEY (order_id) REFERENCES orders(order_id)
);


------------------------------------------------

INSERT INTO customers VALUES
(1,'Amit','Mumbai'), (2,'Neha','Delhi'), (3,'Rahul','Pune'),
(4,'Sneha','Nagpur'), (5,'Arjun','Bangalore'),
(6,'Priya','Chennai'), (7,'Vikas','Hyderabad'),
(8,'Anjali','Kolkata'), (9,'Rohit','Jaipur'),
(10,'Kiran','Lucknow'),
(11,'Simran','Delhi'), (12,'Kabir','Mumbai'),
(13,'Meena','Pune'), (14,'Raj','Nagpur'),
(15,'Pooja','Bangalore'),
(16,'Aakash','Chennai'), (17,'Nisha','Hyderabad'),
(18,'Manoj','Kolkata'), (19,'Tina','Jaipur'),
(20,'Varun','Lucknow');

----------------------------------------------------

INSERT INTO products VALUES
(1,'Laptop','Electronics',60000),
(2,'Phone','Electronics',30000),
(3,'Shoes','Fashion',2000),
(4,'Watch','Accessories',5000),
(5,'Bag','Fashion',1500),
(6,'Headphones','Electronics',2500),
(7,'T-shirt','Fashion',800),
(8,'Jeans','Fashion',1200),
(9,'Tablet','Electronics',20000),
(10,'Camera','Electronics',45000),
(11,'Perfume','Beauty',3000),
(12,'Sunglasses','Accessories',1500),
(13,'Keyboard','Electronics',1000),
(14,'Mouse','Electronics',700),
(15,'Charger','Electronics',500);

--------------------------------------------------------

INSERT INTO orders VALUES
(1,1,'2025-01-01'), (2,2,'2025-01-02'), (3,3,'2025-01-03'),
(4,4,'2025-01-04'), (5,5,'2025-01-05'),(6,6,'2025-01-06'), (7,7,'2025-01-07'),
(8,8,'2025-01-08'), (9,9,'2025-01-09'),
(13,13,'2025-01-13'), (14,14,'2025-01-14'),
(15,15,'2025-01-15'),(16,16,'2025-01-16'), (17,17,'2025-01-17'),
(18,18,'2025-01-18'), (19,19,'2025-01-19'),
(20,20,'2025-01-20'),(21,1,'2025-01-21'), (22,2,'2025-01-22'),
(23,3,'2025-01-23'), (24,4,'2025-01-24'),
(25,5,'2025-01-25'),(26,6,'2025-01-26'), (27,7,'2025-01-27'),
(28,8,'2025-01-28'), (29,9,'2025-01-29'),(30,10,'2025-01-30'),
(31,11,'2025-02-01'), (32,12,'2025-02-02'),(33,13,'2025-02-03'), (34,14,'2025-02-04'),
(35,15,'2025-02-05'),(36,16,'2025-02-06'), (37,17,'2025-02-07'),
(38,18,'2025-02-08'), (39,19,'2025-02-09'),(40,20,'2025-02-10');

---------------------------------------------------------

INSERT INTO order_items VALUES
(1,1,1,1),(2,1,3,2),(3,2,2,1),(4,2,4,1),
(5,3,5,3),(6,3,6,1),(7,4,7,2),(8,4,8,1),
(9,5,9,1),(10,5,10,1),(11,6,11,2),(12,6,12,1),
(13,7,13,1),(14,7,14,2),(15,8,15,3),(16,8,1,1),
(17,9,2,2),(18,9,3,1),(19,10,4,1),(20,10,5,2),
(21,11,6,1),(22,11,7,2),(23,12,8,1),(24,12,9,1),
(25,13,10,1),(26,13,11,2),(27,14,12,1),(28,14,13,1),
(29,15,14,2),(30,15,15,3),(31,16,1,1),(32,16,2,1),
(33,17,3,2),(34,17,4,1),(35,18,5,2),(36,18,6,1),
(37,19,7,2),(38,19,8,1),(39,20,9,1),(40,20,10,1),
(41,21,11,2),(42,21,12,1),(43,22,13,1),(44,22,14,2),
(45,23,15,3),(46,23,1,1),(47,24,2,2),(48,24,3,1),
(49,25,4,1),(50,25,5,2),(51,26,6,1),(52,26,7,2),
(53,27,8,1),(54,27,9,1),(55,28,10,1),(56,28,11,2),
(57,29,12,1),(58,29,13,1),(59,30,14,2),(60,30,15,3),
(61,31,1,1),(62,32,2,1),(63,33,3,2),(64,34,4,1),
(65,35,5,2),(66,36,6,1),(67,37,7,2),(68,38,8,1),
(69,39,9,1),(70,40,10,1);

--------------------------------------------------------

INSERT INTO payments VALUES
(1,1,'UPI',64000),(2,2,'Card',35000),
(3,3,'Cash',7500),(4,4,'UPI',2800),
(5,5,'Card',65000),(6,6,'UPI',8000),
(7,7,'Cash',2000),(8,8,'UPI',61000),
(9,9,'Card',35000),(10,10,'Cash',7000),
(11,11,'UPI',5000),(12,12,'Card',21000),
(13,13,'Cash',45000),(14,14,'UPI',3000),
(15,15,'Card',7000),(16,16,'UPI',60000),
(17,17,'Cash',4000),(18,18,'UPI',9000),
(19,19,'Card',3000),(20,20,'Cash',45000),
(21,21,'UPI',8000),(22,22,'Card',2000),
(23,23,'Cash',15000),(24,24,'UPI',35000),
(25,25,'Card',7000),(26,26,'UPI',6000),
(27,27,'Cash',12000),(28,28,'UPI',25000),
(29,29,'Card',3000),(30,30,'Cash',2000),
(31,31,'UPI',60000),(32,32,'Card',30000),
(33,33,'Cash',4000),(34,34,'UPI',5000),
(35,35,'Card',7000),(36,36,'UPI',2000),
(37,37,'Cash',1500),(38,38,'UPI',1200),
(39,39,'Card',20000),(40,40,'Cash',45000);

-------------------------------------------------------

-- DQL (DATA QUERY LANGUAGE)
SELECT * FROM CUSTOMERS;
SELECT * FROM ORDERS;
SELECT * FROM ORDER_ITEMS;
SELECT * FROM PAYMENTS;
SELECT * FROM PRODUCTS;

---------------------------------------------------------

-- BUISNESS PROBLEMS

-- Get all orders with customer names

SELECT
o.order_id,
o.customer_id,
o.order_date,
c.customer_id,
c.name
FROM orders o
INNER JOIN customers c ON
o.customer_id=c.customer_id;

-----------------------------------------------------

-- Show product names in each order
SELECT
o.order_id, p.product_id, p.product_name
FROM orders o
INNER JOIN order_items oi ON
o.order_id=oi.order_id
INNER JOIN products p ON
oi.product_id=p.product_id;

---------------------------------------------
-- List all payments with customer details
SELECT
p.payment_id, p.order_id,p.payment_mode, o.order_id,o.customer_id,c.customer_id,c.name
FROM payments p
LEFT JOIN orders o ON
p.order_id=o.order_id
LEFT JOIN customers c ON
c.customer_id=o.customer_id;

------------------------------------------------------------------

-- Total amount spent by each customer

SELECT
c.customer_id, c.name, SUM(p.amount) as TotalAmountSpent  
FROM customers c
LEFT JOIN orders o ON
c.customer_id=o.order_id
LEFT JOIN payments p ON
o.order_id=p.order_id
GROUP BY c.name, c.customer_id;

---------------------------------------------------------
-- Find orders with multiple products
SELECT order_id, COUNT(product_id) as ProductCount 
FROM order_items 
GROUP BY order_id 
HAVING COUNT(product_id)>1;

---------------------------------------------------------
-- Show customers who never ordered anything
SELECT c.customer_id, c.name
FROM customers c
LEFT JOIN orders o ON
c.customer_id=o.customer_id
WHERE o.order_id IS NULL;


------------------------------------------------------------------------
-- -----------------------------AGGREGATE FUNCTIONS -------------------------------------

-- Total number of orders
SELECT COUNT(order_id) FROM orders;

-- Total revenue generated
SELECT SUM(amount) FROM payments;

-- Average order value
SELECT AVG(amount) FROM payments;

-- Highest payment made
SELECT MAX(amount) FROM payments;

-- Lowest priced product
SELECT MIN(amount) FROM payments;

----------------------------------------------------------------------
-- Total amount spent by each customer
SELECT c.customer_id, c.name, SUM(amount) as TotalSpent
FROM customers c
LEFT JOIN orders o ON
c.customer_id=o.customer_id
LEFT JOIN payments p ON
o.order_id=p.order_id
GROUP BY c.customer_id, c.name;

-----------------------------------------------------------------------
-- Number of orders per customer
SELECT 	c.customer_id, c.name, COUNT(order_id) as NumberOfOrders FROM customers c
LEFT JOIN orders o ON
c.customer_id=o.customer_id
GROUP BY c.customer_id, c.name;

--------------------------------------------------------------------
-- Total quantity of products sold per product
SELECT p.product_id, p.product_name, SUM(quantity) as TotalQuantitySold 
FROM products p
LEFT JOIN order_items oi ON
p.product_id=oi.product_id
GROUP BY p.product_id, p.product_name;

----------------------------------------------------------------------
 -- Revenue generated per product category
 SELECT p.category, SUM(oi.quantity*p.price) as TotalRevenue FROM products p
 LEFT JOIN order_items oi ON
 p.product_id=oi.product_id
 GROUP BY p.category;
 
 ---------------------------------------------------------------------
-- Average spending per customer
SELECT c.customer_id,c.name, AVG(OrderTotal) as AverageSpending FROM customers c
LEFT JOIN
	(SELECT o.order_id, o.customer_id, SUM(p.amount) AS OrderTotal 
	FROM orders o
	INNER JOIN payments p ON
	o.order_id=p.order_id
	GROUP BY o.order_id,o.customer_id)as s
ON c.customer_id=s.customer_id
GROUP BY c.customer_id,c.name;

-----------------------------------------------------------------------------------------------
-- Top 5 customers by total spending
SELECT c.customer_id, c.name, SUM(oi.quantity*p.price) as TotalSpent
FROM customers c 
INNER JOIN orders o ON
c.customer_id=o.customer_id
INNER JOIN order_items oi ON
 oi.order_id=o.order_id
 INNER JOIN products p ON
 p.product_id=oi.product_id
 GROUP BY c.customer_id, c.name
 ORDER BY SUM(oi.quantity*p.price) DESC
 LIMIT 5;

 ----------------------------------------------------------------------------------------------
 -- Customers who spent more than 50,000
SELECT c.customer_id, c.name, SUM(oi.quantity*p.price) as TotalSpent
FROM customers c 
INNER JOIN orders o ON
c.customer_id=o.customer_id
INNER JOIN order_items oi ON
 oi.order_id=o.order_id
 INNER JOIN products p ON
 p.product_id=oi.product_id
 GROUP BY c.customer_id, c.name
 HAVING TotalSpent>50000;
 --------------------------------------------------------------------------------------------
  -- Average order value per city
SELECT c.city,AVG(TotalValue) FROM customers c
INNER JOIN
	(SELECT o.order_id, o.customer_id,SUM(oi.quantity*p.price) as TotalValue
	FROM orders o
	INNER JOIN order_items oi ON
	o.order_id=oi.order_id
	INNER JOIN products p ON
	oi.product_id=p.product_id
	GROUP BY o.order_id, o.customer_id) t
ON c.customer_id=t.customer_id
GROUP BY c.city;

----------------------------------------------------------------------------------------------
