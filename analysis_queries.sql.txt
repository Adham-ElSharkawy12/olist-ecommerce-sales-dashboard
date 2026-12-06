-- Olist e-commerce analysis
-- Dataset: Brazilian E-Commerce Public Dataset by Olist (Kaggle)
-- Engine:  SQLite (DB Browser for SQLite)
-- Eight business questions, one query each, plus the supporting counts.

-- ---------------------------------------------------------------------------
-- Q1. How does revenue move month over month?
-- ---------------------------------------------------------------------------
SELECT strftime('%Y-%m', o.order_purchase_timestamp) AS month,
       ROUND(SUM(i.price), 2) AS revenue
FROM olist_orders_dataset o
JOIN olist_order_items_dataset i ON o.order_id = i.order_id
WHERE o.order_status = 'delivered'
GROUP BY month
ORDER BY month;

-- Supporting: grand total of item sales, all statuses
SELECT ROUND(SUM(price), 2) AS total_revenue
FROM olist_order_items_dataset;


-- ---------------------------------------------------------------------------
-- Q2. Which product categories bring in the most revenue?
-- ---------------------------------------------------------------------------
SELECT t.product_category_name_english AS category,
       ROUND(SUM(i.price), 2) AS revenue
FROM olist_order_items_dataset i
JOIN olist_products_dataset p
  ON i.product_id = p.product_id
JOIN product_category_name_translation t
  ON p.product_category_name = t.product_category_name
GROUP BY category
ORDER BY revenue DESC
LIMIT 10;

-- Supporting: what share of revenue the top 5 categories carry
SELECT ROUND(SUM(cat_revenue), 2) AS top5_revenue
FROM (
  SELECT t.product_category_name_english AS category,
         SUM(i.price) AS cat_revenue
  FROM olist_order_items_dataset i
  JOIN olist_products_dataset p ON i.product_id = p.product_id
  JOIN product_category_name_translation t ON p.product_category_name = t.product_category_name
  GROUP BY category
  ORDER BY cat_revenue DESC
  LIMIT 5
);


-- ---------------------------------------------------------------------------
-- Q3. How long does delivery take, and how often is it late?
-- julianday() turns the text timestamps into numbers of days.
-- ---------------------------------------------------------------------------
SELECT ROUND(AVG(julianday(order_delivered_customer_date)
                 - julianday(order_purchase_timestamp)), 2) AS avg_delivery_days
FROM olist_orders_dataset
WHERE order_status = 'delivered';

SELECT COUNT(*) AS delivered_orders,
       SUM(CASE WHEN order_delivered_customer_date > order_estimated_delivery_date
                THEN 1 ELSE 0 END) AS late_orders,
       ROUND(100.0 * SUM(CASE WHEN order_delivered_customer_date > order_estimated_delivery_date
                              THEN 1 ELSE 0 END) / COUNT(*), 1) AS late_pct
FROM olist_orders_dataset
WHERE order_status = 'delivered';


-- ---------------------------------------------------------------------------
-- Q4. How do customers pay?
-- 100.0 forces decimal division; 100 would floor the percentage to an integer.
-- ---------------------------------------------------------------------------
SELECT payment_type,
       COUNT(*) AS payments,
       ROUND(100.0 * COUNT(*) / (SELECT COUNT(*) FROM olist_order_payments_dataset), 1) AS pct
FROM olist_order_payments_dataset
GROUP BY payment_type
ORDER BY payments DESC;


-- ---------------------------------------------------------------------------
-- Q5. How many customers come back?
-- customer_id is one per order; customer_unique_id is the actual person.
-- ---------------------------------------------------------------------------
SELECT customer_unique_id, COUNT(*) AS orders
FROM olist_customers_dataset
GROUP BY customer_unique_id
HAVING COUNT(*) > 1;

SELECT COUNT(DISTINCT customer_unique_id) AS unique_customers
FROM olist_customers_dataset;


-- ---------------------------------------------------------------------------
-- Q6. Where are the orders coming from?
-- ---------------------------------------------------------------------------
SELECT customer_state, COUNT(*) AS orders
FROM olist_customers_dataset
GROUP BY customer_state
ORDER BY orders DESC
LIMIT 10;


-- ---------------------------------------------------------------------------
-- Q7. Do late deliveries hurt review scores?
-- ---------------------------------------------------------------------------
SELECT CASE WHEN o.order_delivered_customer_date > o.order_estimated_delivery_date
            THEN 'late' ELSE 'on time' END AS delivery,
       COUNT(*) AS orders,
       ROUND(AVG(r.review_score), 2) AS avg_review
FROM olist_orders_dataset o
JOIN olist_order_reviews_dataset r ON o.order_id = r.order_id
WHERE o.order_status = 'delivered'
  -- same window as the dashboard, and only orders that actually have a delivery date
  AND o.order_delivered_customer_date IS NOT NULL
  AND o.order_delivered_customer_date <> ''
  AND o.order_purchase_timestamp >= '2017-01-01'
  AND o.order_purchase_timestamp < '2018-09-01'
GROUP BY delivery;


-- ---------------------------------------------------------------------------
-- Q8. Month-over-month revenue change, using a CTE and a window function.
-- LAG() reaches back to the previous row, so no self-join is needed.
-- ---------------------------------------------------------------------------
WITH monthly AS (
  SELECT strftime('%Y-%m', o.order_purchase_timestamp) AS month,
         SUM(i.price) AS revenue
  FROM olist_orders_dataset o
  JOIN olist_order_items_dataset i ON o.order_id = i.order_id
  GROUP BY month
)
SELECT month,
       revenue,
       revenue - LAG(revenue) OVER (ORDER BY month) AS mom_change
FROM monthly
ORDER BY month;
