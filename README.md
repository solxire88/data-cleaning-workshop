## Overview

This dataset represents **customer purchase behavior** for an e-commerce business that sells electronics (smartphones, laptops, tablets, headphones).  
It is designed for a **data cleaning & preprocessing workshop**, but written as if it came from a real company.

It contains customer demographic information, purchase history, preferences, behavioral metrics, and a binary target:  
**`will_buy_next_month`** — whether the customer is expected to make a purchase in the next 30 days.



|Column  | Type  | Description |  
|--|--| -- |
| customer_id | string  | Unique customer identifier |
| name| string  | Customer full name|
| email | string  | Customer email address |
| signup_date | date  | Date the customer joined the platform |
| last_purchase_date | date  | Most recent purchase date|
| last_purchase_amount| float  | Value of the last purchase in USD |
| country | categorical  | Customer country (`USA`, `France`, `Germany`, `Spain`, `Italy`) |
| satisfaction_level | categorical  | Customer's reported satisfaction (`Very Low`, `Low`, `Medium`, `High`) |
| product_pref| categorical  | Customer’s preferred product type |
| promo_code | string | Promo code used at last purchase |
| comments| string  | Free-form feedback |
| will_buy_next_month | boolean / target | Whether the customer is expected to buy next month |


