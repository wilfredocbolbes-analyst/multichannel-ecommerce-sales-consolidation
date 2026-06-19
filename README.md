# Multi-Channel E-Commerce Sales Consolidation (SQL Integration)

## 📌 Project Overview
This project demonstrates how a Data Analyst can use SQL to solve multi-channel data fragmentation. It builds a robust data integration pipeline that normalizes and consolidates disjointed weekly sales reports from **Amazon**, **Noon**, and **TikTok Shop** into a single, unified database schema for master executive reporting.

## 🛠️ The Business Challenge (Real-World Client Issue)
As e-commerce brands scale across multiple platforms to maximize reach, their data becomes heavily siloed. The client (operating across Amazon, Noon, and TikTok Shop) was spending hours every Monday manually downloading CSVs, matching columns, and trying to calculate total **Gross Merchandise Value (GMV)** and unit sales. 

Because each platform names its columns differently (e.g., Amazon uses `sales_amount`, Noon uses `net_sales_local`, and TikTok Shop uses `customer_payment`), automated cross-platform analysis in Excel was constantly breaking, hiding critical insights on which marketplace was driving the best ROI.

## 💡 The Technical Solution (Data Normalization via SQL)
I created a unified Master View using **SQL UNION ALL** and strict data normalization principles. This pipeline re-maps disparate column structures, aligns dates into a standard format, and injects a hardcoded `marketplace_source` identifier so leadership can instantly filter performance.

### The SQL Consolidation Query:
```sql
-- Creating a unified view for Executive Master Reporting
CREATE VIEW master_sales_reporting AS

-- 1. Extracting and Normalizing Amazon FBA Data
SELECT 
    order_id AS transactional_id,
    purchase_date AS order_date,
    sku AS product_sku,
    quantity_purchased AS units_sold,
    sales_amount AS gross_revenue,
    'Amazon FBA' AS marketplace_source
FROM raw_amazon_sales

UNION ALL

-- 2. Extracting and Normalizing Noon Marketplace Data
SELECT 
    noon_order_number AS transactional_id,
    order_placed_at AS order_date,
    partner_sku AS product_sku,
    qty AS units_sold,
    net_sales_local AS gross_revenue,
    'Noon' AS marketplace_source
FROM raw_noon_sales

UNION ALL

-- 3. Extracting and Normalizing TikTok Shop Data
SELECT 
    tt_order_id AS transactional_id,
    DATE(created_time) AS order_date,
    seller_sku AS product_sku,
    quantity AS units_sold,
    customer_payment AS gross_revenue,
    'TikTok Shop' AS marketplace_source
FROM raw_tiktok_sales;
