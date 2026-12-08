IKEA Gifting – Customer Analytics

An end-to-end data analytics project using SQL, Python, and Power BI.

About the Project

This project focuses on analysing customer and sales data for a fictional e-commerce business called IKEA Gifting, inspired by a retail gifting and home decor business.

The main aim was to understand customer purchasing behaviour, identify valuable customers, analyse sales performance, and group customers based on their buying patterns.

I worked on this project from the beginning, starting with data cleaning in SQL, followed by customer analysis using Python, and finally creating an interactive dashboard in Power BI.

Business Problem

The business needs a better understanding of its customers and their purchasing behaviour. Without proper customer analysis, it becomes difficult to identify valuable customers, recognise customers who may stop purchasing, and plan suitable retention strategies.

Through this project, I wanted to explore how data can help answer these questions.

What I Worked On

1. Imported and combined the retail datasets using SQL Server.
2. Cleaned the data by handling duplicates, missing values, and data type issues.
3. Used SQL queries to explore and validate the data.
4. Performed RFM analysis using Python and Pandas.
5. Grouped customers into segments based on their Recency, Frequency, and Monetary scores.
6. Created a churn indicator based on customer inactivity of more than 90 days.
7. Prepared the final dataset and built an interactive Power BI dashboard.

Tools Used

Tool                Purpose

SQL Server/SSMS     Data cleaning, transformation, and exploration
Python              Customer analysis and RFM segmentation
Pandas              Data manipulation and calculations
Excel               Final analysis dataset
Power BI            Dashboard and data visualisation

RFM Analysis

RFM stands for:

Recency: How recently a customer made a purchase.
Frequency: How often a customer made purchases.
Monetary: How much a customer spent.

Based on these three measures, customers were assigned scores and grouped into six segments:

Champions
Loyal
At Risk
New
Needs Attention
Lost

I also created a churn indicator using a 90-day inactivity threshold.

Power BI Dashboard

The dashboard contains three pages:

1. Home: Project introduction and navigation.
2. Business Overview: Sales, customer, revenue, and churn analysis.
3. RFM Analysis: Customer segment performance and RFM insights.

The report also includes interactive filters and bookmark-based navigation to make exploring the data easier.


Dataset

The project uses the Online Retail II dataset from the UCI Machine Learning Repository. It contains anonymised transaction records from a UK-based online retailer.

Dataset: [UCI – Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

Acknowledgement

I referred to [Mansi Goel's IKEA project](https://github.com/the-mansi-goel/IKEA) while learning and building this project.

This is my own learning and portfolio implementation. IKEA Gifting is a fictional business name and this project is not affiliated with the actual IKEA company.


Thanks for checking out my project!

By Himanshi Ghangas (Aspiring Data Analyst)
