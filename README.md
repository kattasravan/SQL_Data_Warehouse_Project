# Data Warehouse and Analytics Project

[![Built with Data With Baraa](https://img.shields.io/badge/Built_with-Data_With_Baraa-F5B301?style=for-the-badge)](https://github.com/DataWithBaraa/sql-data-warehouse-project)

Building a modern data warehouse in SQL Server from two source systems—a **CRM** and an **ERP**—through **Bronze**, **Silver**, and **Gold** layers to deliver clean, analytics-ready data.

---

## 🏗️ Data Architecture

The data architecture for this project follows the **Medallion Architecture** with **Bronze**, **Silver**, and **Gold** layers:

1. **Bronze Layer:** Stores raw data as-is from the source systems. Data is ingested from CSV files into the SQL Server database.
2. **Silver Layer:** Performs data cleansing, standardization, and normalization processes to prepare the data for analytical modeling.
3. **Gold Layer:** Houses business-ready data modeled into a star schema (facts and dimensions) required for reporting and analytics.

*(Tip: Once you upload your `data_architecture.png` diagram to your repo, you can embed it here using `![Data Architecture](docs/data_architecture.png)`.)*

---

## 📖 Project Overview

In this project, I:
1. **Designed the architecture:** Built a modern data warehouse using a three-layer Medallion framework (Bronze, Silver, and Gold).
2. **Built the ETL pipelines:** Extracted data from CRM and ERP CSV files and loaded/transformed it across layers using T-SQL stored procedures.
3. **Modeled the data:** Designed a star schema with fact and dimension tables optimized for analytical queries.
4. **Validated data quality:** Implemented SQL quality checks to verify data integrity across the Silver and Gold layers.

---

## 📂 Repository Structure

```text
SQL_Data_Warehouse_Project/
├── datasets/               # Raw source files (CRM and ERP CSV datasets)
│   ├── source_crm/         # Customer, product, and sales records from CRM
│   └── source_erp/         # Customer demographics, locations, and product categories from ERP
├── docs/                   # Data architecture, data flow, data integration diagrams, and data catalog
├── scripts/                # SQL scripts for database initialization and ETL pipelines
│   ├── init_database.sql   # Creates the database and bronze/silver/gold schemas
│   ├── bronze/             # DDL and stored procedures to load raw CSV data
│   ├── silver/             # DDL and stored procedures for data cleansing & standardization
│   └── gold/               # DDL views for star schema dimensions and fact tables
└── tests/                  # Data quality and validation scripts for Silver and Gold layers
```
---

## 🚀 Project Requirements

### Building the Data Warehouse (Data Engineering)
* **Objective:** Develop a modern data warehouse using SQL Server to consolidate sales data, enabling analytical reporting and informed decision-making.
* **Data Sources:** Import data from two source systems (ERP and CRM) provided as CSV files.
* **Data Quality:** Cleanse and resolve data quality issues prior to analysis.
* **Integration:** Combine both sources into a single, user-friendly data model designed for analytical queries.
* **Scope:** Focus on the latest dataset only; historization of data is not required.
* **Documentation:** Provide clear documentation of the data model and data catalog to support both business stakeholders and analytics teams.

### BI: Analytics & Reporting (Data Analysis)
* **Objective:** Develop SQL-based analytics to deliver detailed insights into:
  * **Customer Behavior**
  * **Product Performance**
  * **Sales Trends**

---

## 🛠️ Tools & Technologies

* **Database Engine:** SQL Server & SQL Server Management Studio (SSMS)
* **Language:** T-SQL
* **Architecture & Modeling:** Draw.io (Architecture, Data Flow, Integration & Star Schema diagrams)
* **Version Control:** Git & GitHub

---

## 🛡️ License

This project is licensed under the [MIT License](LICENSE). Inspired by the [Data With Baraa SQL Data Warehouse Project](https://github.com/DataWithBaraa/sql-data-warehouse-project).
