# 🛍️ Customer Shopping Behavior Analysis

## 📌 Project Overview
This project focuses on analyzing customer shopping behavior using a dataset containing 3,900 purchase records. The analysis helps understand customer preferences, purchasing patterns, spending habits, subscription behavior, and discount usage.

The project uses Python for data cleaning and exploratory data analysis, PostgreSQL for SQL-based business analysis, and Power BI for data visualization.

## 🛠️ Tools & Technologies
- Python
- Pandas
- PostgreSQL
- SQL
- Power BI
- Jupyter Notebook

## 📂 Dataset
- **Total Records:** 3,900
- **Total Columns:** 18
- **Missing Values:** 37 missing values in Review Rating

The dataset contains information about customer demographics, products purchased, purchase amounts, discounts, subscriptions, shipping types, ratings, and purchase frequency.

## 🔄 Project Workflow

### 1. Data Cleaning & Exploratory Data Analysis (Python)
- Loaded and explored the dataset using Pandas.
- Checked for missing values and duplicates.
- Handled missing values in the Review Rating column using the median rating of each product category.
- Renamed column names into snake_case.
- Created age_group and purchase_frequency_days columns.
- Removed redundant columns.
- Prepared and loaded cleaned data into PostgreSQL.

### 2. SQL Analysis (PostgreSQL)
Performed SQL queries to answer business questions:

- Revenue comparison by gender.
- Identified customers who used discounts and spent above the average purchase amount.
- Found top 5 products based on average review ratings.
- Compared average purchase amounts by shipping type.
- Analyzed subscriber and non-subscriber spending.
- Identified products with the highest discount usage.
- Segmented customers into New, Returning and Loyal.
- Found the top 3 most purchased products in each category.
- Analyzed repeat buyers and subscription status.
- Analyzed revenue contribution by age group.

### 3. Power BI Dashboard
Created an interactive dashboard to visualize customer shopping behavior and key metrics.

The dashboard includes:
- Total Customers
- Average Purchase Amount
- Average Review Rating
- Revenue by Category
- Sales by Category
- Revenue by Age Group
- Sales by Age Group
- Subscription Status

## 📊 Key Insights
- Male customers generated higher total revenue than female customers.
- Express shipping customers had a higher average purchase amount than Standard shipping customers.
- Loyal customers represented the largest customer segment.
- Young Adult customers contributed the highest revenue among the age groups analyzed.
- Hats, Sneakers, Coats, Sweaters and Pants were among the products with the highest discount rates.
- Non-subscribers generated higher total revenue than subscribers in the analyzed dataset.

## 💡 Business Recommendations
- Encourage customers to subscribe by offering exclusive benefits.
- Introduce loyalty rewards to retain repeat customers.
- Review discount strategies to improve profitability.
- Promote highly rated and popular products.
- Target marketing campaigns toward high-revenue customer segments.

## 🎯 Project Objective
The objective of this project is to analyze customer shopping behavior and generate meaningful insights that help businesses improve marketing strategies, customer retention, product sales and data-driven decision-making.

## 👨‍💻 Author
Created as a Data Analysis Project using Python, SQL and Power BI.
