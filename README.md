# Sales Analysis Dashboard | SQL Server & Power BI

## Author

**Krunal Badgujar**

## Project Overview

This project demonstrates an end-to-end Business Intelligence solution built using **SQL Server**, **T-SQL**, and **Power BI**. The objective is to transform raw AdventureWorks sales data into meaningful business insights through data cleaning, modeling, and interactive dashboard development.

The solution enables stakeholders to monitor sales performance, analyze customer behavior, evaluate product trends, and compare actual sales against budget targets.

---

## Business Problem

The sales management team required a transition from static reports to interactive dashboards that provide:

* Sales performance monitoring over time
* Customer and product-level analysis
* Budget vs Actual sales comparison
* Geographic sales insights
* Dynamic filtering capabilities for sales representatives

The dashboard is designed to support data-driven decision-making and improve reporting efficiency.

---

## Project Architecture

### Data Sources

* AdventureWorks Data Warehouse (DW)
* Sales Budget Dataset (Excel)
* Customer Dimension Data
* Product Dimension Data
* Calendar Dimension Data
* Internet Sales Fact Data

### Technology Stack

* SQL Server
* T-SQL
* Power BI Desktop
* Microsoft Excel

---

## Data Preparation (SQL)

The ETL process was completed using T-SQL by:

* Understanding Fact and Dimension tables
* Extracting relevant business data
* Cleaning and transforming datasets
* Creating business-friendly column names
* Handling NULL values
* Implementing joins and relationships
* Applying filters and conditional logic
* Preparing export-ready datasets for Power BI

### SQL Components

* DIM_Calendar
* DIM_Customer
* DIM_Product
* FACT_InternetSales

---

## Power BI Development

### Data Modeling

* Import cleaned SQL datasets
* Create relationships between tables
* Build a star schema model
* Integrate sales budget data
* Create DAX measures and KPIs

### Dashboard Features

* Interactive slicers and filters
* Budget vs Actual Sales Analysis
* Sales Trend Analysis
* Product Performance Tracking
* Customer Insights
* Geographic Sales Visualization
* Top 10 Customers
* Top 10 Products
* KPI Cards
* Drill-down Reporting

---

## Dashboard Pages

### 1. Sales Overview

Provides a high-level summary of sales performance including:

* Total Sales
* Budget Comparison
* Monthly Sales Trends
* Product Category Analysis
* Top Customers
* Top Products
* Geographic Sales Distribution

### 2. Customer Details

Focused analysis of customer performance:

* Customer-wise Sales Breakdown
* Monthly Purchase Trends
* Top Customer Rankings
* Location-Based Analysis

### 3. Product Details

Detailed product performance insights:

* Product-Level Sales Analysis
* Category and Subcategory Performance
* Top Selling Products
* Monthly Product Trends

---

## Key Business Insights

* Compare actual sales against predefined budgets.
* Identify top-performing customers and products.
* Analyze regional sales distribution.
* Track sales growth trends across multiple years.
* Support strategic business decisions using interactive reporting.

---

## Project Structure

```text
├── DIM_Calendar_Clean.sql
├── DIM_Customer_Clean.sql
├── DIM_Product_Clean.sql
├── FACT_InternetSales_Clean.sql
├── Sales Report.pbix
├── Sales Report.pdf
├── SalesBudget.xlsx
├── Business Requirement Documents
└── README.md
```

---

## Getting Started

### Prerequisites

* SQL Server
* SQL Server Management Studio (SSMS)
* Power BI Desktop

### Setup Steps

1. Restore the AdventureWorks Data Warehouse database.
2. Execute all SQL cleaning scripts.
3. Export cleaned datasets.
4. Load datasets into Power BI.
5. Import budget data.
6. Refresh the data model.
7. Open the `.pbix` file and explore the dashboard.

---

## Learning Outcomes

This project demonstrates practical experience with:

* Data Warehousing Concepts
* SQL Data Transformation
* ETL Processes
* Data Modeling
* DAX Calculations
* Power BI Dashboard Design
* Business Intelligence Reporting

---

## Dashboard Preview

The dashboard includes:

* Sales Overview Dashboard
* Customer Analysis Dashboard
* Product Analysis Dashboard
* Budget Performance Tracking
* Geographic Sales Mapping

---

## License

This project is intended for educational, portfolio, and demonstration purposes.

---

### Created By

**Krunal Badgujar**
Data Analyst | SQL | Power BI | Business Intelligence
