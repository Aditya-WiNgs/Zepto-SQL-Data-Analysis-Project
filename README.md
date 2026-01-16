# Zepto SQL Data Analysis Project

## 📌 Overview
This project analyzes product-level data from Zepto (an online grocery delivery platform) using SQL. The analysis helps understand product pricing, discounts, inventory status, category-wise distribution, and stock weight calculations.

The project is designed to showcase strong SQL fundamentals and practical data analysis skills for real-world business scenarios.

---

## 🛠️ Tools & Technologies
- SQL (PostgreSQL / MySQL compatible)
- Relational Database Concepts

---

## 📂 Dataset Description
The dataset contains information related to grocery products, including:
- Product ID (SKU)
- Category
- Product Name
- MRP
- Discount Percentage
- Discounted Selling Price
- Available Quantity
- Weight (in grams)
- Stock Status (In / Out of Stock)

---

## 📊 Key Analysis Performed

### 1️⃣ Data Setup
- Created a structured table for Zepto product data
- Defined appropriate data types and constraints

### 2️⃣ Product & Category Analysis
- Identified distinct product categories
- Found duplicate product names
- Counted products per category

### 3️⃣ Pricing & Discount Analysis
- Compared MRP vs discounted selling price
- Identified products with high discounts
- Calculated discount percentages

### 4️⃣ Inventory Analysis
- Checked out-of-stock vs in-stock products
- Calculated total inventory weight per category
- Analyzed available quantities across products

### 5️⃣ Product Classification
- Grouped products into:
  - **Low** (< 1000g)
  - **Medium** (1000g – 5000g)
  - **Bulk** (> 5000g)

---

## 📈 Sample SQL Queries

```sql
-- Categorizing products based on weight
SELECT DISTINCT name, weightInGms,
CASE 
    WHEN weightInGms < 1000 THEN 'Low'
    WHEN weightInGms < 5000 THEN 'Medium'
    ELSE 'Bulk'
END AS weight_category
FROM zepto;
🎯 Key Insights

Inventory weight varies significantly across categories

Some products appear multiple times with different SKUs

Bulk items contribute heavily to total inventory weight

Discounts play a major role in pricing strategy

🚀 Conclusion

This project demonstrates how SQL can be used to analyze retail and inventory data efficiently. It highlights essential SQL skills such as aggregation, filtering, grouping, conditional logic, and real-world data interpretation.

👤 Author

Aditya Anil Yadav
Aspiring Data Analyst||SQL DEVELOPER
