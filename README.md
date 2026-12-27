# Pizza Sales Performance Analysis and Business Intelligence Dashboard

## Project Overview

This project demonstrates the application of SQL and Microsoft Power BI to analyse pizza sales data, evaluate business performance and develop meaningful insights for decision-making.

The analysis focuses on revenue generation, customer purchasing behaviour, sales trends, product performance and order volumes.

SQL was used to extract, aggregate and analyse transactional sales records, while Power BI served as the business intelligence and reporting platform.

The project demonstrates how raw transactional data can be transformed into meaningful business metrics that support sales monitoring, product performance evaluation and operational planning.

## Business Problem

Businesses within the food and hospitality industry generate large volumes of transactional data through daily sales activities.

Understanding which products generate the most revenue, identifying periods of high customer demand and evaluating sales performance are essential for effective business planning.

This project addresses the need for a centralised analytical solution that enables business stakeholders to monitor sales performance, understand customer purchasing behaviour and identify opportunities for operational improvement.

## Project Objectives

- Analyse historical pizza sales transactions.
- Calculate key business performance indicators.
- Evaluate revenue generation and sales volumes.
- Identify customer purchasing patterns.
- Investigate weekday and monthly sales trends.
- Analyse revenue contribution by pizza category and size.
- Identify the highest and lowest-performing products.
- Evaluate product popularity based on quantity sold and order frequency.
- Develop a Power BI reporting solution to communicate business insights.
- Support data-driven decision-making within the food and hospitality industry.

## Technologies and Tools

- Microsoft Power BI
- SQL
- Microsoft SQL Server / T-SQL
- Business Intelligence
- Data Visualisation
- Exploratory Data Analysis
- KPI Development
- Sales Analytics
- Git and GitHub

## Dataset Overview

The pizza sales dataset contains transactional records representing customer orders, pizza products, quantities purchased, prices and product categories.

### Key Variables

| Variable | Description |
|---|---|
| `order_id` | Unique customer order identifier |
| `order_date` | Date the order was placed |
| `pizza_name` | Name of the pizza product |
| `pizza_category` | Classification of the pizza |
| `pizza_size` | Size of the pizza purchased |
| `quantity` | Number of pizzas purchased |
| `total_price` | Total sales value of the transaction |

These variables provide a foundation for analysing financial performance, customer demand and product-level sales activity.

## Data Analysis Workflow

The project combines SQL-based data analysis with business intelligence reporting.

The analytical workflow includes:

1. Accessing transactional sales data.
2. Exploring relevant sales variables.
3. Developing SQL queries to calculate business metrics.
4. Aggregating sales records across different business dimensions.
5. Identifying sales patterns and product performance.
6. Presenting analytical information through Power BI.
7. Communicating findings to support business decision-making.

## Part 1: Key Performance Indicator Analysis

SQL queries were developed to calculate five core KPIs used to monitor overall business performance.

| KPI | Calculation | Business Significance |
|---|---|---|
| Total Revenue | Sum of total transaction prices | Measures overall sales income |
| Average Order Value | Total revenue divided by total orders | Measures average customer spending per order |
| Total Pizzas Sold | Sum of quantities purchased | Measures overall product sales volume |
| Total Orders | Count of distinct order identifiers | Measures customer order activity |
| Average Pizzas per Order | Total pizzas sold divided by total orders | Measures average order size |

### Total Revenue

Calculated the total sales income generated across all recorded transactions.

### Average Order Value

Calculated the average amount spent per customer order.

This metric supports the evaluation of customer spending behaviour and average transaction value.

### Total Pizzas Sold

Calculated the total number of pizzas purchased across all transactions.

### Total Orders

Calculated the number of unique customer orders using distinct order identifiers, preventing orders containing multiple products from being counted more than once.

### Average Pizzas per Order

Calculated the average number of pizzas purchased within each order, providing insight into customer purchasing quantities.

## Part 2: Sales Trend Analysis

### Day-of-Week Order Analysis

Analysed the total number of orders recorded across each day of the week.

SQL date functions were used to extract weekday names, aggregate order counts and rank weekdays according to customer demand.

This analysis supports:

- Identification of busy and quiet trading days.
- Staff scheduling and workforce planning.
- Resource allocation.
- Operational capacity planning.
- Promotional campaign planning.

### Monthly Order Analysis

Calculated the total number of orders associated with each calendar month.

The analysis investigates variations in customer demand across different months and provides a foundation for understanding seasonal sales patterns.

Monthly comparisons can support inventory planning, marketing activities and operational forecasting.

## Part 3: Sales Distribution Analysis

### Revenue Contribution by Pizza Category

Calculated the total revenue generated by each pizza category and its percentage contribution to overall sales revenue.

The analysis helps identify:

- Revenue-generating product categories.
- Differences in customer preferences.
- Product category performance.
- Opportunities for marketing and menu optimisation.

### Revenue Contribution by Pizza Size

Calculated total revenue and percentage revenue contribution for each pizza size.

This analysis provides insight into the relationship between product size and financial performance.

### Sales Volume by Pizza Category

Calculated the total quantity of pizzas sold within each category for February.

The analysis demonstrates how SQL date filters can be used to conduct targeted product performance evaluations for selected reporting periods.

## Part 4: Product Performance Analysis

Individual pizza products were ranked using three different business performance measures.

### Product Performance by Revenue

Identified the five highest and five lowest revenue-generating pizza products.

This analysis supports the identification of products making the strongest and weakest contributions to sales revenue.

### Product Performance by Quantity Sold

Identified the five most and least purchased pizza products based on total quantities sold.

This provides insight into product demand and customer preferences.

### Product Performance by Total Orders

Identified the five highest and five lowest-performing pizza products based on the number of distinct orders containing each product.

This approach measures how frequently individual pizza products appear in customer orders.

### Product Ranking Summary

| Performance Indicator | Analytical Output |
|---|---|
| Top 5 Products by Revenue | Highest revenue-generating pizzas |
| Bottom 5 Products by Revenue | Lowest revenue-generating pizzas |
| Top 5 Products by Quantity | Most purchased pizzas |
| Bottom 5 Products by Quantity | Least purchased pizzas |
| Top 5 Products by Orders | Most frequently ordered pizzas |
| Bottom 5 Products by Orders | Least frequently ordered pizzas |

Using multiple product performance measures allows the business to distinguish between revenue generation, sales volume and ordering frequency.

A product with high sales volume may not necessarily generate the highest revenue, making it important to evaluate performance using multiple indicators.

## Part 5: Power BI Business Intelligence Reporting

Power BI provides the reporting and visualisation layer for communicating sales performance information to business stakeholders.

The reporting objectives include:

- Displaying core business performance indicators.
- Communicating revenue and order trends.
- Visualising sales distribution across categories and sizes.
- Highlighting high-performing and low-performing products.
- Supporting comparisons between different sales measures.
- Presenting complex transactional information in an accessible format.

The reporting solution supports both overall business performance monitoring and detailed product-level analysis.

## Business Questions Addressed

| Business Question | Analytical Focus |
|---|---|
| How much revenue has the business generated? | Financial performance |
| What is the average customer order value? | Customer spending behaviour |
| How many pizzas have been sold? | Product sales volume |
| How many customer orders have been processed? | Order activity |
| How many pizzas are purchased per order? | Purchasing behaviour |
| Which weekdays generate the most orders? | Operational demand |
| Which months record the highest order volumes? | Monthly sales patterns |
| Which pizza categories contribute the most revenue? | Product category performance |
| Which pizza sizes generate the most revenue? | Product size performance |
| Which products are the highest and lowest revenue generators? | Product revenue analysis |
| Which products are purchased most and least frequently? | Product popularity |
| Which products appear in the most customer orders? | Order frequency analysis |

## SQL Techniques Applied

| SQL Technique | Application |
|---|---|
| `SELECT` | Retrieve relevant sales records |
| `SUM()` | Calculate total revenue and sales quantities |
| `COUNT()` | Calculate order counts |
| `DISTINCT` | Identify unique orders |
| `CAST()` | Convert and format numerical values |
| `DECIMAL()` | Maintain numerical precision |
| `DATENAME()` | Extract weekday and month names |
| `MONTH()` | Filter transactions by month |
| `GROUP BY` | Aggregate sales by business dimensions |
| `ORDER BY` | Rank sales and product performance |
| `WHERE` | Filter sales records |
| `TOP` | Retrieve highest and lowest-performing products |
| Subqueries | Calculate percentage revenue contributions |
| Arithmetic Operations | Calculate averages and percentage-based KPIs |

## Business Applications

The analytical insights generated through this project can support business activities such as:

- Sales performance monitoring.
- Menu and product optimisation.
- Inventory management.
- Demand analysis.
- Workforce scheduling.
- Promotional planning.
- Revenue monitoring.
- Customer purchasing behaviour analysis.
- Operational performance reporting.
- Strategic business decision-making.

## Technical Skills Demonstrated

- SQL programming
- SQL Server querying
- Microsoft Power BI
- Business intelligence reporting
- Sales performance analysis
- Transactional data analysis
- KPI development
- Data extraction and aggregation
- Financial performance analysis
- Customer purchasing behaviour analysis
- Product performance ranking
- Date-based data analysis
- Percentage contribution analysis
- Data visualisation
- Analytical reporting
- Business decision support

## Project Limitations

- Revenue does not directly represent profitability because product costs are not included in the analysis.
- Order records do not necessarily represent unique customers.
- Historical sales patterns may not reflect future customer demand.
- Monthly aggregations require year-level grouping if the dataset contains multiple years of transactions.
- Product performance should be evaluated using multiple metrics rather than revenue alone.
- Additional operational and customer data would support more comprehensive business analysis.

## Future Improvements

- Develop year-over-year and month-over-month revenue growth measures.
- Introduce dynamic date filtering and comparative reporting periods.
- Analyse hourly customer demand.
- Investigate peak business operating hours.
- Conduct profitability analysis using product cost information.
- Implement Pareto analysis to identify products generating the majority of revenue.
- Investigate product combinations purchased within the same order using market basket analysis.
- Develop sales forecasting models using Python.
- Introduce automated data refresh processes.
- Expand dashboard functionality using advanced DAX measures.
- Develop inventory demand forecasting and recommendations.

## Conclusion

This project demonstrates an end-to-end business intelligence workflow, combining SQL-based data analysis, KPI development, sales performance evaluation and Power BI reporting.

By transforming raw transactional sales data into structured business metrics and meaningful analytical information, the project showcases how data analytics and business intelligence can support operational planning, product performance monitoring and informed business decisions.

## Author

**Ola Olupeka — Data Analyst**

SQL | Power BI | Python | Data Analytics | Business Intelligence | Sales Analytics | Data Visualisation
