# Day 3 - Database Design

## Objective
Design a relational database for an Online Shopping System using PostgreSQL.

## Tables
- Users
- Products
- Orders

## Relationships
- One User can place many Orders.
- One Product can appear in many Orders.

## Primary Keys
- user_id
- product_id
- order_id

## Foreign Keys
- orders.user_id → users.user_id
- orders.product_id → products.product_id

## Files Included
- schema.sql
- seed.sql
- er-diagram.png

