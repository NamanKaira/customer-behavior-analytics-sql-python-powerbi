Customer Behavior Analytics – End-to-End Business Intelligence Project
📌 Project Overview

This project is an end-to-end customer behavior analytics solution built using Python, PostgreSQL, SQL, and Power BI.
It simulates a real-world retail analytics workflow where raw customer purchase data is cleaned, transformed, modeled, and analyzed to extract actionable business insights.

The goal of the project is to understand customer purchasing behavior, subscription trends, discount effectiveness, product performance, and customer segmentation to support data-driven marketing and revenue optimization strategies.

🧩 Business Objectives

Analyze customer purchase behavior and revenue drivers

Evaluate subscription and discount impact on customer spending

Identify top-performing products and high-value customer segments

Segment customers based on loyalty and purchase frequency

Support marketing, pricing, and retention strategies using analytics

📊 About the Dataset

Records: 3,900+ customer transactions

Domain: Retail / E-commerce

Key Features:

Customer demographics

Product categories and items

Purchase amount and review ratings

Subscription and discount indicators

Purchase frequency and loyalty attributes

🔧 Tools & Technologies
Tool	Usage
Python (Pandas)	Data cleaning, feature engineering
PostgreSQL	Analytical database
SQL	Business analysis, KPI modeling
Power BI	Dashboard visualization
DAX	KPI calculations
SQLAlchemy	Database connectivity
🛠 Data Cleaning & Feature Engineering

Performed using Python (Pandas):

Handled missing values using median imputation by category

Standardized column naming and data formats

Created Age Groups using quartile segmentation

Converted purchase frequency into numeric purchase_frequency_days

Removed redundant and correlated columns

Engineered analytics-ready dataset

🗄 Database Modeling

Loaded cleaned data into PostgreSQL using SQLAlchemy

Created an analytics-ready relational table

Enabled SQL-based business analysis and reporting

📈 Business Analysis (SQL)

Key analytical questions answered:

Revenue by gender

Impact of discounts on high-value purchases

Subscription vs non-subscription spending comparison

Top products by average review rating

Discount usage percentage by product

Customer segmentation (New / Returning / Loyal)

Revenue contribution by age groups

Repeat buyer subscription behavior

📊 Power BI Dashboard

An interactive dashboard was built to visualize:

Revenue by age group and gender

Subscription and discount impact

Top product performance

Customer segmentation distribution

Purchase behavior trends

💡 Key Insights

Subscribed customers contribute significantly higher revenue

Discounted purchases drive higher conversion but reduce margin efficiency

Loyal customers represent the highest predicted lifetime value

Certain age groups and categories dominate total revenue

Product-level discount dependency varies widely
