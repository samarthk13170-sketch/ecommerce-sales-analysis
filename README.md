# E-Commerce Sales Data Analysis

## Project Overview

This project performs an exploratory data analysis (EDA) of an online retail dataset using Python. It analyzes transaction records to understand sales performance, customer purchasing behavior, product performance, and revenue trends.

## Dataset

- **Source:** UCI Machine Learning Repository – Online Retail Dataset
- **Records:** 541,909 original transactions
- **Time Period:** December 2010 – December 2011
- **Currency:** GBP (£)

The dataset is downloaded directly from UCI through the notebook.
After data cleaning, 524,878 transaction records were retained for analysis. Duplicate records, cancelled invoices, and invalid quantity or price values were removed. Records with missing CustomerID were retained for overall sales analysis.

## Objectives

- Analyze overall business sales performance.
- Identify top-performing products.
- Analyze country-wise revenue.
- Understand customer purchasing behavior.
- Examine monthly and weekly sales trends.
- Generate actionable business recommendations.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- GitHub

## Project Workflow

1. Dataset loading and initial exploration.
2. Data quality analysis.
3. Data cleaning and preparation.
4. Business KPI calculation.
5. Monthly sales trend analysis.
6. Product and country-wise sales analysis.
7. Customer purchasing behavior analysis.
8. Order value and weekly sales analysis.
9. Business insights and recommendations.

## Key Results

|       Metric        |     Result     |
|---------------------|----------------|
| Total Revenue       | £10,642,110.80 |
| Total Orders        | 19,960         |
| Total Customers     | 4,338          |
| Unique Products     | 3,922          |
| Average Order Value | £533.17        |

## Key Findings

- November 2011 recorded the highest monthly revenue.
- The United Kingdom was the largest revenue-generating market.
- Customer 14646 was the highest-spending customer.
- Thursday recorded the highest weekday revenue.
- The difference between average and median order value indicates the influence of high-value orders.

## How to Run the Project

1. Open the Jupyter notebook in Google Colab.
2. Run the library import cells.
3. Download the dataset from the UCI repository using the notebook's download instructions.
4. Execute the notebook cells in order.
5. Review the analysis tables, charts, and business insights.

## Conclusion

This project demonstrates practical data analytics skills, including data cleaning, exploratory analysis, visualization, KPI calculation, and business insight generation.

## Author

Samarth Kasar
