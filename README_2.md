# Olist E-Commerce Analytics Dashboard (Power BI)

An end-to-end Power BI dashboard on the public **Olist Brazilian E-Commerce dataset**: **99,441 orders** from 2016–2018 across 9 relational tables. It answers one business question:

> **How is delivery performance affecting customer satisfaction and revenue, and where are the problems concentrated?**

## Dashboard

### Executive Overview
Total revenue, orders, average review score, and on-time delivery rate, plus revenue over time, orders by state, and the distribution of review scores.

![Executive Overview](images/executive_overview.png)

### Delivery Performance
Average delivery days, late delivery rate, and revenue at risk, broken down by customer state.

![Delivery Performance](images/delivery_performance.png)

### Seller Scorecard
Late delivery rate and average review score by seller, to find the sellers driving poor reviews.

![Seller Scorecard](images/seller_scorecard.png)

## Key Findings

| Metric | Value |
|---|---|
| Total revenue | R$13.6M |
| Total orders | 99,441 |
| On-time delivery rate | **92.1%** |
| Average delivery time | 12.5 days |
| Average review score | 4.09 / 5 |
| Revenue at risk (orders reviewed 1–2 stars) | **R$2.26M** |

- **Late deliveries hurt reviews.** Orders that arrived late averaged **2.57 stars**, compared with **4.21** for on-time orders.
- **The problems are regional.** São Paulo, the largest market (~42K orders), runs only 5.7% late. Northeastern states are far worse: Alagoas is late on **23%** of orders (avg 24.5 days), and Maranhão on **19%** (avg 21.5 days).
- **Rio de Janeiro is the biggest opportunity.** It's the second-largest market (~12.9K orders) but is late on **12.9%** of orders, more than double São Paulo's rate.
- **Revenue at risk:** about **R$2.26M** of revenue came from orders with 1–2 star reviews.

## Data Model

The model centers on the `orders` table, with related tables for customers, order items, payments, reviews, products, sellers, and a product category translation table (Portuguese → English).

| Relationship | Type |
|---|---|
| `customers` → `orders` (customer_id) | 1:1 |
| `order_items` → `orders` (order_id) | many:1 |
| `order_payments` → `orders` (order_id) | many:1 |
| `order_reviews` → `orders` (order_id) | many:1 |
| `order_items` → `products` (product_id) | many:1 |
| `order_items` → `sellers` (seller_id) | many:1 |
| `products` → `product_category_translation` | many:1 |

## DAX Measures

All measures are in [`measures.dax`](measures.dax). The core ones:

```dax
Late Deliveries =
CALCULATE(
    COUNTROWS(orders),
    orders[order_delivered_customer_date] > orders[order_estimated_delivery_date]
)

Late Delivery Rate = DIVIDE([Late Deliveries], [Total Orders])

On-Time Delivery Rate = 1 - [Late Delivery Rate]

Revenue at Risk =
CALCULATE(
    SUM(order_items[price]),
    order_reviews[review_score] <= 2
)
```

## Tools

Power BI Desktop · DAX · Power Query · Data modeling

## Data Source

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle). Values are in Brazilian reais (R$).
