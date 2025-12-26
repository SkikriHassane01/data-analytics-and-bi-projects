# COVID-19 SQL & Tableau Analysis

End-to-end COVID-19 data exploration using **SQL** queries on Our World in Data spreadsheets, paired with **Tableau-ready Excel exports** and visual previews.

![SQL](https://img.shields.io/badge/SQL-Queries-4479A1?style=flat-square&logo=postgresql&logoColor=fff)
![Tableau](https://img.shields.io/badge/Tableau-Exports-E97627?style=flat-square&logo=tableau&logoColor=fff)
![Excel](https://img.shields.io/badge/Excel-Data_Source-217346?style=flat-square&logo=microsoftexcel&logoColor=fff)

![](images/covid19.jpg)

---

## Overview

This project queries global COVID-19 deaths and vaccinations datasets (sourced from [Our World in Data](https://ourworldindata.org/covid-deaths)) using SQL, documents the query logic in `QueryExplain.md`, and prepares aggregated Excel extracts under `data_for_tableau/` for dashboarding in Tableau.

## Dashboard Previews

### Global Cases
![Covid Cases](images/Covid_cases.png)

### Global Deaths
![Covid Deaths](images/Covid_Deaths.png)

## Key Contents

| Path | Description |
| :--- | :--- |
| `SQLQuery.sql` | Core SQL exploration queries for deaths and vaccinations |
| `SQLQueryTableau.sql` | SQL queries formatted for Tableau visualization extracts |
| `QueryExplain.md` | Written explanation of the SQL queries |
| `data/CovidDeaths.xlsx` | Source COVID-19 deaths dataset |
| `data/CovidVaccinations.xlsx` | Source COVID-19 vaccinations dataset |
| `data_for_tableau/1_tableau.xlsx` – `4_tableau.xlsx` | Aggregated Excel tables prepared for Tableau |
| `images/` | Cover image and dashboard screenshots |

## How to Open / Run

1. Import `data/CovidDeaths.xlsx` and `data/CovidVaccinations.xlsx` into your SQL database (e.g., SQL Server).
2. Execute `SQLQuery.sql` for exploratory analysis and `SQLQueryTableau.sql` to reproduce the visualization tables.
3. Load `data_for_tableau/1_tableau.xlsx` through `4_tableau.xlsx` into Tableau Desktop or Tableau Public to build or extend the dashboard.

---

[← Back to Data Analytics & BI Projects](../../README.md)
