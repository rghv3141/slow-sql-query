# slow-sql-query

## OBJECTIVE

The objective of this assignment was to optimize a slow SQL query by:

- Analyzing the original execution plan using EXPLAIN
- Adding appropriate indexes
- Comparing the execution plans before and after optimization
- Explaining why the optimizer selected a different execution strategy

## Database-Overview

The database models a simple e-commerce system consisting of three tables:

- customers – Stores customer information.
- orders – Stores orders placed by customers.
- order_items – Stores the individual products contained within each order.

## Original Query
```text
SELECT
    c.country_code,
    c.full_name,
    c.email,
    c.account_tier,
    SUM(o.total_amount) AS total_spend,
    COUNT(DISTINCT o.order_id) AS order_count
FROM customers c
JOIN orders o
    ON o.customer_id = c.customer_id
JOIN order_items oi
    ON oi.order_id = o.order_id
WHERE
    c.is_active = 1
    AND c.account_tier >= 2
    AND o.status = 'delivered'
    AND o.placed_at >= DATE_SUB(NOW(), INTERVAL 12 MONTH)
GROUP BY
    c.country_code,
    c.customer_id,
    c.full_name,
    c.email,
    c.account_tier
ORDER BY
    c.country_code ASC,
    total_spend DESC;
```
## Indexes Added
```
ALTER TABLE customers
ADD INDEX idx_customers_active_tier_country
(is_active, account_tier, country_code);

ALTER TABLE orders
ADD INDEX idx_orders_customer_status_date
(customer_id, status, placed_at, total_amount);

ALTER TABLE order_items
ADD INDEX idx_order_items_order
(order_id);
```
## Execution Plan Before Optimization
| Table |	Type | Key	| Rows	| Extra |
|-------|------|------|-------|-------|
|order_items|	ALL| NULL	| 975229|	Using temporary; Using filesort|
|orders	|eq_ref	|PRIMARY|	1	|Using where|
|customers|	eq_ref	|PRIMARY|	1	|Using where|
