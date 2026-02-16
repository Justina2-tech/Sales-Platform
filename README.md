# Sales Platform – Sales Intelligence Capstone Project

## Project Overview

This project implements **Sales Platform**, a Sales Intelligence Platform for a nationwide retail company. The platform centralizes multi-year sales data and enables **data-driven strategic decisions** across products, regions, and customers.

The solution is an **end-to-end ETL pipeline** that ingests raw sales data, transforms it into a **dimensional model**, and stores it in **PostgreSQL** for analytics and reporting.

---

## Table of Contents

- [Business Problem](#business-problem)
- [Technologies & Tools](#technologies--tools)
- [Dataset](#dataset)
- [Project Components](#project-components)
- [Database Schema](#database-schema)
- [ETL Pipeline](#etl-pipeline)
- [Installation & Setup](#installation--setup)
- [Usage](#usage)
- [Future Enhancements](#future-enhancements)
- [Author](#author)

---

## Business Problem

The retail company faced the following challenges:

- Fragmented sales data across spreadsheets and reports
- Lack of a unified data warehouse
- Difficulty tracking profitability by product, region, or customer
- Manual reporting that is time-consuming and error-prone

The goal of this project is to create a **centralized analytics platform** that provides insights for **strategic retail decisions**, including identifying high-performing products, profitable regions, and key customers.

---

## Technologies & Tools

- **Programming Languages:** Python, SQL  
- **Database:** PostgreSQL 16  
- **Libraries:** pandas, SQLAlchemy, psycopg2  
- **IDE:** Jupyter Notebook, VS Code  
- **Other Tools:** pgAdmin  

---

## Dataset

- Multi-year retail sales transactions dataset
- Key attributes:
  - Order ID, Amount, Profit, Quantity
  - Category, Sub-Category, Payment Mode
  - Order Date, Customer Name, State, City, Year-Month

---

## Project Components

1. **Data Cleaning & Transformation**
   - Normalize column names
   - Convert dates
   - Aggregate sales metrics
2. **Dimensional Modeling**
   - Dimension tables: `dim_customer`, `dim_product`, `dim_date`
   - Fact table: `fact_sales`
3. **Database Loading**
   - Load staging table `staging_sales`
   - Populate dimensions and fact tables in PostgreSQL
4. **Analytics Readiness**
   - Database ready for BI tools and reporting dashboards

---

## Database Schema

### Dimension Tables

| Table Name       | Columns                                   |
|-----------------|-------------------------------------------|
| `dim_customer`  | customer_id, customername, city, state    |
| `dim_product`   | product_id, category, sub_category        |
| `dim_date`      | date_id, order_date, year, month, year_month |

### Fact Table

| Table Name    | Columns                                              |
|--------------|-----------------------------------------------------|
| `fact_sales` | order_id, customer_id, product_id, date_id, amount, profit, quantity, paymentmode |

---

## ETL Pipeline

**Pipeline Steps:**

1. Load CSV into staging table `staging_sales`
2. Clean data using **pandas**
3. Create **dimension tables** and assign surrogate keys
4. Create **fact table** and map foreign keys
5. Load all tables into PostgreSQL
6. Database ready for analytics

---

## Installation & Setup

1. Clone the repository:

```bash
git clone https://github.com/Justina2-tech/Sales-Platform.git
cd Sales-Platform
