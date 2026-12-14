# Executive-Sales-and-Revenue-Performance-2023
An end-to-end Enterprise Data Reconciliation &amp; Business Intelligence project using Python, SQL, SQLite, Pandas, and Power BI. Includes SQL data extraction, server log parsing, foreign exchange rate handling, data integration, USD revenue calculation, and an interactive Power BI dashboard for sales and revenue analysis.

## Project Overview

This project focuses on building an end-to-end data reconciliation and business intelligence pipeline using Python, SQL, SQLite, Pandas, and Power BI.

The pipeline integrates user information, server logs, and foreign exchange rates to generate a clean, reliable dataset for revenue analysis and business reporting.

## Technologies Used

- Python
- SQL
- SQLite
- Pandas
- JSON
- Regular Expressions
- Power BI

## Project Workflow

### Phase 1: SQL Extraction
Extracted the latest user records from the SQLite database using SQL window functions and filtered only active users.

### Phase 2: Log Parsing
Processed server log files using Python regular expressions and JSON parsing to extract user activity and transaction information.

### Phase 3: FX Rates & Forward-Fill
Processed daily foreign exchange rates and handled missing dates using forward-fill techniques.

### Phase 4: Data Merging & Revenue Calculation
Merged user data, transaction logs, and exchange rates to calculate revenue in USD.

### Phase 5: Dataset Export
Generated a Power BI-ready dataset:

`power_bi_ready_dataset.csv`

## Power BI Dashboard

Developed an Executive Sales & Revenue Performance Dashboard featuring:

- Total Revenue (USD)
- Total Orders
- Average Order Value
- Unique Customers
- Monthly Revenue Trends
- Product-wise Revenue Analysis
- Sales Performance Metrics

## Project Outcome

Successfully developed an integrated data processing pipeline that transforms raw business data into an analysis-ready dataset and interactive Power BI dashboard.

## Author

Ashik

