# Employee Attendance & Payroll Analysis

### Advanced Microsoft Excel \| HR Analytics

![Microsoft
Excel](https://img.shields.io/badge/Microsoft%20Excel-Advanced-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Domain](https://img.shields.io/badge/Domain-HR%20Analytics-2563EB?style=for-the-badge)
![Project
Status](https://img.shields.io/badge/Status-Completed-16A34A?style=for-the-badge)

## Project Overview

This project analyzes employee attendance and payroll data using
**Advanced Microsoft Excel**. It turns HR records into useful insights
about attendance, absenteeism, late arrivals, overtime, salary
deductions, and payroll expenditure.

The analysis covers **July to November 2026**, with 55 employees across
six departments. An interactive HR dashboard brings the key metrics and
trends together using PivotTables, charts, and slicers.

## Business Objectives

-   Measure employee attendance and department-wise attendance
    performance.
-   Identify absenteeism and late-arrival patterns.
-   Monitor overtime hours across departments.
-   Analyze salary deductions and overtime payments.
-   Compare monthly and department-wise net payroll expenditure.
-   Present the findings in an interactive HR analytics dashboard.

## Dataset Summary

  Metric                                           Value
  ------------------------------- ----------------------
  Reporting period                   July--November 2026
  Employees                                           55
  Departments                                          6
  Attendance records                               5,885
  Payroll records                                    275
  Present days (including late)                    5,296
  Absent days                                        357
  Late arrivals                                      802
  Leave days                                         232
  Overtime hours                                   1,075
  Overall attendance rate                         89.99%
  Total net payroll                 ₹94,46,757 (₹94.47L)

**Departments:** Finance, HR, IT, Marketing, Operations, and Sales.

## Tools and Excel Features

-   Microsoft Excel
-   Excel Tables and structured references
-   Data cleaning and validation
-   Advanced formulas and functions
-   `SUMIFS`, `COUNTIFS`, `AVERAGEIFS`
-   `IF`, `IFERROR`, and lookup functions
-   PivotTables and PivotCharts
-   Interactive slicers
-   Conditional formatting
-   Custom number formats
-   Dashboard layout and data visualization

## Workbook Structure

  -----------------------------------------------------------------------
  Worksheet                           Purpose
  ----------------------------------- -----------------------------------
  `Attendance Log`                    Source employee attendance records

  `Payroll Summary`                   Source monthly payroll records

  `Attendance_Analysis`               Employee- and month-level
                                      attendance metrics

  `Payment_Analysis`                  Salary deductions, overtime pay,
                                      and calculated net salary

  `Department_Analysis`               Consolidated department-level
                                      metrics

  `Pivots`                            PivotTables used to summarize the
                                      analysis

  `HR_Dashboard`                      Interactive dashboard for HR
                                      reporting
  -----------------------------------------------------------------------

## Analysis and Dashboard

### Attendance Analysis

-   Monthly attendance trend from July to November.
-   Absenteeism and late arrivals by department.
-   Attendance-rate comparison across departments.
-   Absence-risk category distribution.

### Overtime Analysis

-   Overtime hours by department.
-   Comparison of overtime distribution across the six departments.

### Payroll Analysis

-   Monthly net salary expenditure.
-   Department-wise net salary expenditure.
-   Salary deductions and overtime-pay calculations.

### Dashboard KPIs

-   Total employees
-   Overall attendance rate
-   Total absences
-   Late arrivals
-   Overtime hours
-   Net salary expenditure

The dashboard includes Department and Month slicers to explore the
available PivotTable-based analysis.

## Key Findings

-   Overall attendance was **89.99%** across the reporting period.
-   The dataset contains **357 absent days** and **802 late arrivals**.
-   **Marketing** recorded the highest number of absent days (77) and
    late arrivals (157).
-   **Operations** recorded the highest overtime total at **223.5
    hours**.
-   **Operations** had the highest department attendance rate at
    **91.74%**.
-   Total net payroll expenditure for the five-month period was **₹94.47
    lakh**.

## Calculation Rules and Assumptions

-   `Present` and `Late` statuses are counted as attended days.
-   Only recorded `Absent` days are included in attendance-based salary
    deductions.
-   Leave is tracked separately and is not automatically treated as
    unpaid leave.
-   Overtime pay uses an assumed eight-hour standard workday and a 1.5×
    hourly-rate multiplier.
-   The overtime multiplier and workday length are analytical
    assumptions, not verified company payroll policy.

Overall attendance is calculated using a weighted rate:

`Total Days Present ÷ Total Recorded Days`

This avoids using a simple average of department attendance percentages
for the overall KPI.

## Project Outcome

The completed workbook provides a structured view of employee attendance
and payroll performance. It demonstrates how Excel can be used to clean
and organize HR data, calculate business metrics, summarize results with
PivotTables, and communicate findings through an interactive dashboard.

## Repository Contents

Suggested project folder:

``` text
02_Employee_Attendance_Payroll_Analysis/
├── README.md
├── attendance_payroll_tracker.xlsx
└── screenshots/
    └── hr_dashboard.png
```

Add the final workbook and a screenshot of the completed dashboard
alongside this README.

------------------------------------------------------------------------

**Project domain:** HR Analytics \| Payroll Analysis\
**Primary tool:** Microsoft Excel\
**Project type:** Data Analytics Portfolio Project
