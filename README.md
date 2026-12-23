![Olist Store Analytics header](header.svg)

 [![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
 ![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
 [![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
 ![DAX](https://img.shields.io/badge/DAX-0a1628?style=for-the-badge)
 ![Power Query](https://img.shields.io/badge/Power_Query-12263f?style=for-the-badge)
 ![Data Modeling](https://img.shields.io/badge/Data_Modeling-e8b949?style=for-the-badge)

 **Best Technical Project - 2nd INCO Academy Capstone Project Championship (Europe & Middle East)**
 

---

## The project

Olist is a Brazilian online marketplace. This project takes its real public dataset from raw CSVs to a complete, interactive Power BI report: cleaning and modeling the data, building the measures, and designing a four-page dashboard that answers real business questions about sales, customers, logistics and products.

- **$14M** total sales analyzed
- **113K** orders, **96K** customers, **3K** sellers
- **27** states and **4,118** cities covered
- **$154.10** average order value, **24.88%** YoY growth

## At a glance

![Olist dashboard at a glance](insights.svg)

## How it was built

1. **Python and SQL** - took Olist's public CSVs through a Python and SQL pipeline into PostgreSQL: loaded the raw tables (orders, order items, customers, sellers, products, payments, reviews, geolocation), fixed types and removed inconsistencies.
2. **Power Query** - shaped the cleaned tables for analysis, appending and merging sources and preparing the date, customer, product and geography dimensions.
3. **Data modeling** - a star schema connecting fact orders to customer, product, seller, date and geography dimensions.
4. **DAX** - the KPI layer: total sales, orders, AOV, YoY %, freight revenue, delivery days, review averages and more.
5. **Dashboard design** - a four-page report with a consistent Olist-branded theme and cross-filtering throughout.

## What the analysis found

- **Growth**: sales grew **24.88%** year over year, at an average order value of **$154.10**.
- **Where the money is**: **Sao Paulo (SP)** is the largest state market at **$5.0M** of the $14M total.
- **How customers pay**: **credit card** carries **73.92%** of payments.
- **Delivery**: an average of **6 days** from purchase to delivery, on **$2.25M** of freight revenue.

## The dashboard in motion

![Animated preview of the dashboard](demo.gif)

*An animated pass through every page - each one is broken down in detail below.*

## The dashboard, page by page

### 1. Overview - Summary & Overall Performance

![Overview - Summary and Overall Performance](dash-overview.jpg)

The headline page: total sales ($14M), total orders (113K), average order value ($154.10) and YoY growth (24.88%), with yearly sales and AOV trends, sales by year, and order cancellations by month. Month and payment-type slicers filter the whole page.

### 2. Customer - Customer Profiling & Revenue Breakdown

![Customer - Customer Profiling and Revenue Breakdown](dash-2.jpg)

Who buys on Olist: 96K customers across 27 states and 4,118 cities. Sales distribution by state (SP leads at $5.0M), average spend per order by state, and the top individual customers by total sales. City and payment-type slicers included.

### 3. Logistics - Logistics & Delivery Performance

![Logistics - Logistics and Delivery Performance](dash-3.jpg)

The delivery engine: 3K sellers, an average of 6 delivery days and $2.25M freight revenue. Shows how shipping-cost bands affect order volume and how average delivery days vary by state.

### 4. Product - Product Quality & Payment Behavior

![Product - Product Quality and Payment Behavior](dash-4.jpg)

What sells and how people pay: 33K products in 73 categories with an average review of 4. Top categories by sales, customer payment preferences (credit card dominates at 73.92%), and average spend by installment group.

## Recognition

![Best Technical Project - 2nd INCO Academy Capstone Project Championship](award-certificate.jpg)

 *Best Technical Project - 2nd INCO Academy Capstone Project Championship, July 2026*
 

## Full case study

The complete 15-page project write-up, from brief to data model to design decisions:

📄 **[Open the full case study (PDF)](https://mohammad-khairy.github.io/portfolio/media/37-olist-case-study.pdf)**

## Dataset

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle) - real commercial data, anonymized, covering ~100K orders from 2016 to 2018.

---

 
 Mohammad Khairy - Data Analyst & BI Developer 
 Portfolio ·
 LinkedIn ·
 mohammadkhairy321@gmail.com 
 
