# Bank Loan Analysis Dashboard

Multi-tool bank loan analytics project delivering Summary, Overview, and Details views across **Power BI**, **Tableau**, **Excel**, and **MS SQL Server**.

![Power BI](https://img.shields.io/badge/Power_BI-.pbix-F2C811?style=flat-square&logo=powerbi&logoColor=000)
![Tableau](https://img.shields.io/badge/Tableau-.twb-E97627?style=flat-square&logo=tableau&logoColor=fff)
![Excel](https://img.shields.io/badge/Excel-.xlsx-217346?style=flat-square&logo=microsoftexcel&logoColor=fff)
![MS SQL](https://img.shields.io/badge/SQL_Server-.sql-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=fff)

---

## Overview

This project analyzes loan portfolio records from `Data/financial_loan.csv` using SQL queries for KPI validation and three separate BI front-ends. It includes exported dashboard screenshots for Power BI, Tableau, and Excel so you can review each view before opening the workbooks.

## Dashboard Previews

### Power BI
![Power BI Summary](images/power_bi_Summary.png)
![Power BI Overview](images/power_bi_Overview.png)
![Power BI Details](images/power_bi_Details.png)

### Tableau
![Tableau Summary](images/Tableau_Summary.png)
![Tableau Overview](images/Tableau_Overview.png)

### Excel
![Excel Summary](images/summary.png)
![Excel Overview](images/Overview.png)

## Key Contents

| Path | Description |
| :--- | :--- |
| `Data/financial_loan.csv` | Source loan dataset |
| `powerbi_file/Bank_Loan_PowerBi.pbix` | Power BI Desktop workbook (Summary, Overview, Details) |
| `tableau_file/Bank_Loan_Tableau.twb` | Tableau workbook (Summary, Overview) |
| `excel_file/financial_loan_project.xlsx` | Excel workbook and dashboard sheets |
| `querys/MS_Sql_querys.sql` | MS SQL Server analysis queries |
| `querys/querys_ms_sql_server.docx` | Accompanying SQL query documentation |
| `images/` | Exported dashboard screenshots (7 PNG files) |
| `LICENSE` | Project license |

## How to Open

- **Power BI:** Open `powerbi_file/Bank_Loan_PowerBi.pbix` in Power BI Desktop and point the data source to `Data/financial_loan.csv` if prompted.
- **Tableau:** Open `tableau_file/Bank_Loan_Tableau.twb` in Tableau Desktop/Public and reconnect `Data/financial_loan.csv` if needed.
- **Excel:** Open `excel_file/financial_loan_project.xlsx` in Microsoft Excel.
- **SQL Server:** Import `Data/financial_loan.csv` into SQL Server, then run `querys/MS_Sql_querys.sql`.

---

[← Back to Data Analytics & BI Projects](../../README.md)
