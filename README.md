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

## Analysis

The optimizer started with the order_items table and performed a full table scan (type = ALL). Since no usable index existed on order_items.order_id, nearly one million rows had to be examined before joining to the orders and customers tables.

The Extra column showed both Using temporary and Using filesort, indicating additional work was required for grouping and sorting.

## Execution Plan After Optimization
|Table	|Type|	Key|	Rows|	Extra|
|-------|----|-----|--------|--------|
|customers|	ALL|	NULL|	50030|	Using where; Using temporary; Using filesort|
|orders|	ref|	idx_orders_customer_status_date|	1|	Using where; Using index|
|order_items	|ref	|idx_order_items_order|	3|	Using index|

## Analysis of Changes
### Customers
The optimizer continued to perform a full table scan (type = ALL) on the customers table. Although the composite index idx_customers_active_tier_country was available, the optimizer estimated that scanning approximately 50,000 rows was more efficient than using the index because the predicates is_active = 1 and account_tier >= 2 were not sufficiently selective for this dataset.

### Orders

The optimizer switched to using the composite index `idx_orders_customer_status_date`.

**Before**

- Accessed through the primary key after scanning another table.

**After**

- type = ref
- key = idx_orders_customer_status_date
- Extra = Using where; Using index

This allowed the optimizer to efficiently locate matching orders based on the customer, status, and order date while satisfying the query directly from the index for the referenced columns.

### Order Items

The optimization eliminated the full table scan on order_items.

**Before**

- type = ALL
- key = NULL
- approximately 975,229 rows examined

**After**

- type = ref
- key = idx_order_items_order
- approximately 3 rows examined for each matching order

The index on order_items(order_id) allowed the optimizer to perform indexed lookups instead of scanning the entire table.

## Optimizer Behavior

Before optimization, the execution plan began with the largest table (`order_items`) and performed a full scan before joining to orders and customers.

After adding the indexes, the optimizer was able to use indexed lookups for both `orders` and `order_items`. This significantly reduced the amount of work required during the join operations and lowered the overall execution time.

Although the optimizer did not use the index on customers, it made that decision based on the estimated cost of the available access paths.

## Performance
|Stage	| Runtime|
|-------|--------|
|Before optimization|	~783 ms|
|After optimization	|~223 ms|
