# E-Commerce Data Cleaning & EDA 📊

This project demonstrates a full data cleaning and exploratory data analysis (EDA) pipeline using Python. The goal was to take a "dirty" e-commerce dataset and transform it into a reliable source for business insights.

##  Dataset Overview
The dataset (`ecom_data.csv`) consists of **103 transactions** with the following columns:
* **ID:** Unique transaction identifier.
* **Customer_Name & Product:** Transactional text data.
* **Order_Date:** Date of purchase.
* **Category:** Product classification (contained 8 missing values).
* **Quantity & Price:** Numeric values (initially stored as strings/objects).
* **Status:** Order fulfillment status (Delivered, Cancelled, Returned).
* **Total:** Calculated order value (contained 14 missing values).

##  Data Challenges & Solutions

### 1. Handling Missing Values (Imputation)
* **The Issue:** 14 rows had a `NaN` value in the `Total` column.
* **The Solution:** Instead of deleting data, I used the logic `Total = Quantity * Price` to fill the gaps, preserving 100% of the dataset's rows.

### 2. Data Type Correction
* **The Issue:** `Price` and `Quantity` were imported as "Objects" (strings), preventing any mathematical analysis.
* **The Solution:** Stripped whitespace and special characters, then converted columns to `float64` and `int64`.

### 3. String Sanitization
* **The Issue:** Leading/trailing spaces in column names (e.g., `" Product"`) caused errors, and inconsistent casing in categories led to fragmented grouping.
* **The Solution:** Applied `.str.strip()` and `.str.title()` across all categorical columns to ensure clean "Group By" operations.

##  Key Insights from Analysis
* **Top Category:** Based on order volume, **Books** emerged as the leading category, followed by Electronics.
* **Operational Health:** Visual analysis of order statuses confirms a high fulfillment success rate, with the majority of orders marked as "Delivered."
* **Data Integrity:** Improved the usable data percentage from 86% to 100% through the reconstruction of missing values.

* **Technology:** Pandas, Matplotlib, Seaborn

