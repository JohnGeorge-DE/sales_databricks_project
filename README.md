# sales_databricks_project
# Sales Data Engineering Pipeline

## Overview

This project demonstrates an end-to-end Batch Data Engineering Pipeline built using Databricks Community Edition. The pipeline follows the Medallion Architecture (Bronze, Silver, and Gold) to ingest, clean, transform, and analyze sales data before visualizing business insights in Power BI.

---

## Tech Stack

- Databricks Community Edition
- PySpark
- SQL
- Delta Lake
- Power BI

---

## Project Architecture

Raw CSV Data
        │
        ▼
Bronze Layer
- Load raw data
- Store as Delta Table

        │
        ▼
Silver Layer
- Handle null values
- Remove duplicates
- Standardize city names
- Convert data types
- Standardize date formats
- Data cleaning

        │
        ▼
Gold Layer
- Business KPIs
- Aggregations
- Analytical Views

        │
        ▼
Power BI Dashboard

---

## Bronze Layer

- Loaded raw sales dataset
- Stored data in Delta format
- Preserved original data

---

## Silver Layer

Performed data cleaning and transformation including:

- Removing duplicate records
- Handling missing values
- Standardizing city names
- Converting Quantity to Integer
- Standardizing date formats
- Converting data types
- Improving overall data quality

---

## Gold Layer

Created analytical SQL Views including:

- Total Revenue
- Total Orders
- Total Customers
- Total Products
- Sales by City
- Sales by Category
- Top Products
- Top Customers
- Daily Sales
- Payment Method Analysis
- Order Status Analysis
- Best Selling Products

---

## Power BI Dashboard

The dashboard includes:

- KPI Cards
- Revenue by City
- Revenue by Category
- Daily Revenue Trend
- Top Products
- Payment Method Distribution
- Order Status Distribution
- Customer Analysis

---

## Dataset Columns

- Order_ID
- Order_Date
- Customer_Name
- City
- Product
- Category
- Price
- Quantity
- Payment_Method
- Order_Status

---

## Author

John George

Mechanical Engineering Student | Aspiring Data Engineer
