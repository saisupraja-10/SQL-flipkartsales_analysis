Flipkart Sales Analysis – SQL Project
📌 Project Overview

This project is a SQL-based data analysis system built around a simplified Flipkart-like e-commerce schema. The database helps track customers, products, sales, shipping, and payments.

It is designed to:

Store and analyze customer purchase behavior

Monitor product sales and profitability

Manage shipping and delivery tracking

Record payment transactions and statuses

🗂 Database Schema

The schema consists of five main tables:

1. customers

Primary Key (PK): customer_id

Attributes: customer_name, state

2. products

Primary Key (PK): product_id

Attributes: product_name, price, cogs, category, brand

3. sales

Primary Key (PK): order_id

Foreign Keys (FK):

customer_id → customers(customer_id)

product_id → products(product_id)

Attributes: order_date, order_status, quantity, price_per_unit

4. shippings

Primary Key (PK): shipping_id

Foreign Key (FK):

order_id → sales(order_id)

Attributes: shipping_date, return_date, shipping_providers, delivery_status

5. payments

Primary Key (PK): payment_id

Foreign Key (FK):

order_id → sales(order_id)

Attributes: payment_date, payment_status

🔗 Relationships

customers → sales:

One customer can place many orders

1 : N relationship

products → sales:

One product can appear in many sales

1 : N relationship

sales → shippings:

Each order has one shipping record

1 : 1 relationship

sales → payments:

Each order has one payment record

1 : 1 relationship
