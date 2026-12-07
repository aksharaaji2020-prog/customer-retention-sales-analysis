# Customer Retention & Sales Analysis Dashboard

## 📌 Project Overview

This project analyzes customer sales and retention data to help answer a business question:

> **Customer retention has fallen — when, where, and why is this happening?**

The project combines **Excel dashboarding** and **MySQL analysis** to identify sales trends, customer retention patterns, regional performance, and high-value customers.

## 🎯 Objectives

- Analyze overall sales and revenue performance
- Track monthly revenue trends
- Compare revenue across regions and product categories
- Measure customer retention
- Identify regions with stronger or weaker retention
- Identify high-value customers
- Perform SQL-based business analysis

## 🛠️ Tools Used

- **Microsoft Excel** — data analysis, PivotTables, PivotCharts and dashboard
- **MySQL** — SQL-based data analysis
- **GitHub** — project documentation and version control

## 📊 Dashboard

The Excel dashboard includes:

- Total Revenue
- Total Orders
- Total Customers
- Average Order Value
- Customer Retention %
- Revenue by Region
- Revenue by Category
- Monthly Revenue Trend
- Customer Retention by Region
- Customer Retention Overview

## 🔎 Key Analysis

The SQL analysis covers:

- Aggregations using `SUM()`, `COUNT()` and `AVG()`
- `GROUP BY` and `HAVING`
- Sorting and filtering
- Customer-level analysis
- Common Table Expressions (CTEs)
- Window functions such as `RANK()` and `LAG()`
- Monthly revenue growth analysis
- High-value customer identification
  
  📈 Statistical Analysis

Statistical techniques were applied to analyse order values and explore relationships between delivery time and customer ratings.

1. Descriptive Statistics

The following measures were calculated for order values:

- Count
- Mean
- Median
- Mode
- Minimum and Maximum
- Range
- Variance
- Standard Deviation

2. Quartile and Outlier Analysis

- Calculated the first quartile (Q1) and third quartile (Q3).
- Calculated the Interquartile Range (IQR).
- Applied the 1.5 × IQR method to identify potential high-value orders.
- Used conditional formatting to highlight potential outliers.

3. Correlation Analysis

Correlation was calculated between delivery time and customer ratings.

The correlation coefficient was -0.1551, indicating a very weak negative linear relationship between delivery time and customer ratings in the dataset. This suggests that longer delivery times are slightly associated with lower ratings, although the relationship is weak and does not establish causation.

## 📁 Project Files

```text
customer-retention-sales-analysis/
│
├── Customer_Retention_Sales_Dashboard_GitHub_Ready_Final.xlsx
├── customer_retention_sales_1000_orders.csv
├── customer_retention_analysis.sql
└── README.md
```

## 💡 Business Insights

The analysis can be used to understand:

- Which regions generate the most revenue
- Which product categories contribute the most sales
- How revenue changes month by month
- Which regions have stronger customer retention
- Which customers contribute the most revenue
- Where management may need to focus retention efforts

## 📚 Learning Outcome

This project was created as a practical portfolio project to apply **Excel, SQL, data analysis, and business analytics** concepts to a realistic customer-retention problem.

## ⚠️ Dataset Note

This is a synthetic dataset created for portfolio and learning purposes. It should not be treated as real company data.
