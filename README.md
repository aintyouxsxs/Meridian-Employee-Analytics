[Meridian-README.md](https://github.com/user-attachments/files/31417054/Meridian-README.md)
# Meridian Health Group — Employee Analytics

A normalized SQL Server database and connected Excel dashboard analyzing employee attrition, salary history, and performance across a simulated healthcare organization.

## Overview

Meridian is a fictional healthcare employer used to simulate a realistic HR analytics scenario — consolidating employee, salary, performance, and exit data that would typically live across separate HR systems into one relational structure for analysis.

## What this project covers

- **Database design:** normalized SQL Server database with 6 related tables, foreign keys, and a self-referencing manager hierarchy, consolidating 1,200 employee records (after deduplication from 1,212 raw records)
- **Supporting data:** 2,358 salary history records, 4,564 performance reviews, 217 exit/attrition records, 1,240 job opening records
- **Analytical SQL:** JOINs, CASE WHEN, and window functions (ROW_NUMBER, RANK with PARTITION BY) to calculate attrition and pay equity by department
- **Reporting layer:** live Excel dashboard with PivotTables, PivotCharts, and slicers connected directly to the database (5 SQL Views, 5 pivot tables/charts)

## Key finding

One department's **attrition rate (21.8%)** was nearly double the best-performing department's (13.5%) — directing retention efforts toward targeted investigation of that specific department rather than a blanket, org-wide retention policy.

## Tools

SQL Server · T-SQL · Excel (PivotTables, PivotCharts, slicers)

## Files

- `Employee_Analytics_Dashboard.xlsx` — the Excel dashboard, connected to the underlying SQL Server database

## Note on the data

The dataset is synthetically generated to simulate realistic HR data, including intentional data-quality issues (duplicates, inconsistent values), since real company data wasn't available for this project.

---
[← Back to portfolio](https://aintyouxsxs.github.io)
