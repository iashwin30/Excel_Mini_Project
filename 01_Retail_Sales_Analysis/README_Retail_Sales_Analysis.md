# Retail Sales Analysis & Business Performance Dashboard

![Microsoft
Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Domain](https://img.shields.io/badge/Domain-Retail%20Analytics-2563EB?style=for-the-badge)
![Project
Status](https://img.shields.io/badge/Status-Analysis%20Completed-success?style=for-the-badge)

## 1. Project Overview

This project analyzes retail sales performance across regions, products,
product categories, sales representatives, payment modes, and order
statuses using **Microsoft Excel**.

The work begins with a custom raw dataset containing inconsistent values
and data-quality issues. The dataset is cleaned and validated, then
enriched with calculated columns and analyzed using Excel formulas,
sorting and filtering, PivotTables, and business-question summaries.

The purpose is to demonstrate how Excel can turn transaction-level sales
data into useful information for business decision-making.

## 2. Business Scenario

A retail company sells products across multiple regions and uses
different payment modes and sales representatives. Management wants to
understand:

-   Which region generates the highest revenue?
-   Which products and categories perform well?
-   Who are the top-performing sales representatives?
-   Which months have the highest sales?
-   What is the average order value?
-   Which products have relatively low sales?
-   What is the sales contribution by category and payment mode?
-   How do cancelled, delivered, and returned orders affect sales?

## 3. Dataset Overview

The workbook contains a custom-created retail transaction dataset for
**January--December 2024**.

  Dataset attribute                                                   Details
  --------------------------------------------- -----------------------------
  Raw records                                                             885
  Cleaned records                                                         837
  Duplicate Order IDs identified in raw data                               35
  Reporting period                                1 January--31 December 2024
  Regions                                                                   4
  Product categories                                                        3
  Distinct products after cleaning                                         24
  Sales representatives, including Unassigned                              11
  Payment modes                                                             3
  Order statuses                                                            3

### Dataset fields

  Column            Description
  ----------------- -------------------------------------
  `Order_ID`        Unique order identifier
  `Order_Date`      Transaction date
  `Customer_Name`   Customer name
  `Region`          East, North, South, or West
  `State`           Customer's state
  `Product`         Product purchased
  `Category`        Electronics, Clothing, or Furniture
  `Quantity`        Units purchased
  `Unit_Price`      Price per unit
  `Discount`        Discount percentage
  `Sales_Rep`       Assigned salesperson
  `Payment_Mode`    UPI, Cash, or Card
  `Order_Status`    Delivered, Cancelled, or Returned

## 4. Data Cleaning and Preparation

The raw data included duplicate order IDs, blank fields, inconsistent
product names, extra spaces, and inconsistent date formats.

The cleaning workflow included:

-   Identifying and removing duplicate Order IDs.
-   Reviewing blank cells and handling missing values.
-   Standardizing inconsistent product names and capitalization.
-   Removing unnecessary spaces using `TRIM`.
-   Converting transaction dates into a consistent date format.
-   Checking quantity and unit-price values.
-   Handling missing sales representative names using an `Unassigned`
    category.
-   Applying Find & Replace and Remove Duplicates where appropriate.
-   Validating the cleaned data before analysis.

The cleaned dataset contains **837 unique Order IDs** and no blank
values in the main analysis fields.

## 5. Calculated Columns and Excel Formulas

The cleaned data was extended with calculated fields:

  -----------------------------------------------------------------------
  Calculated column                   Calculation
  ----------------------------------- -----------------------------------
  Gross Sales                         Quantity × Unit Price

  Discount Amount                     Gross Sales × Discount

  Net Sales                           Gross Sales − Discount Amount

  Sales Category                      Categorization using `IF`

  Order Month                         Month number using `MONTH`

  Order Month Text                    Month name using `TEXT`

  Order Year                          Year extracted using `YEAR`

  Sales Performance                   Performance classification using
                                      `IF` / nested `IF`
  -----------------------------------------------------------------------

### Excel functions practiced

-   **Aggregation:** `SUM`, `SUMIF`, `SUMIFS`, `AVERAGE`, `AVERAGEIF`,
    `MAX`, `MIN`
-   **Counting:** `COUNT`, `COUNTA`, `COUNTIF`, `COUNTIFS`
-   **Logical and error handling:** `IF`, nested `IF`, `IFERROR`
-   **Lookup and reference:** `VLOOKUP`, `XLOOKUP`, `INDEX`, `MATCH`
-   **Text:** `LEFT`, `RIGHT`, `MID`, `TRIM`, `CONCAT`
-   **Date:** `MONTH`, `TEXT`, `YEAR`

## 6. Sorting and Filtering

The workbook includes practical sorting and filtering exercises:

-   Sort sales from highest to lowest.
-   Filter orders from the South region.
-   Identify orders above ₹10,000.
-   Filter cancelled orders.
-   Review top-performing sales representatives.
-   Filter transactions between selected dates.

## 7. PivotTable Analysis

Seven PivotTable summaries were created to answer the core sales
questions.

  PivotTable   Analysis
  ------------ ----------------------------------
  1            Region-wise total sales
  2            Category-wise sales
  3            Monthly revenue
  4            Sales representative performance
  5            Payment mode analysis
  6            Product-wise quantity sold
  7            Order status summary

Additional PivotTable techniques included sorting, value filters,
percentage-of-grand-total views, date grouping, and calculated fields
where appropriate.

## 8. Business Questions and Findings

The workbook includes a Business Questions and Business Answers section.

  -----------------------------------------------------------------------
  Business question                   Finding from the workbook
  ----------------------------------- -----------------------------------
  Top 5 products by revenue           Laptop, Smart Phone, Sofa,
                                      Wardrobe, and Bed Frame

  Highest-sales region                East

  Average order value                 ₹31,742.63

  Products with relatively low sales  Socks, Cap, and T-Shirt

  Highest-revenue month               August

  Order status counts                 550 Delivered, 158 Cancelled, 129
                                      Returned
  -----------------------------------------------------------------------

### Selected figures

-   **Total Net Sales:** ₹2,65,68,577.87
-   **Average Order Value:** ₹31,742.63
-   **East region Net Sales:** ₹75,20,849.69
-   **Highest-revenue product:** Laptop --- ₹44,55,810.35
-   **Highest-revenue month:** August --- ₹30,41,356.87

*Values are based on the workbook's cleaned-data PivotTables and
Business Answers sheet. Net Sales is the workbook's calculated sales
measure after discount; it should not be interpreted as profit.*

## 9. Conditional Formatting

The project requirements include applying conditional formatting to
support review and interpretation:

-   Highlight sales above ₹50,000.
-   Highlight sales below ₹5,000.
-   Identify duplicate Order IDs.
-   Highlight the top 10 products.
-   Use data bars for sales performance.
-   Apply color scales to revenue or profit-related values.

## 10. Dashboard Requirements and Status

The project brief specifies an interactive Excel dashboard with KPI
cards, PivotCharts, and slicers.

### Required KPI cards

-   Total Revenue
-   Total Orders
-   Total Quantity Sold
-   Average Order Value
-   Total Customers

### Required charts

1.  Monthly Sales Trend --- Line Chart
2.  Region-wise Sales --- Bar Chart
3.  Category-wise Sales --- Donut Chart
4.  Top 5 Products --- Column Chart
5.  Sales Representative Performance --- Bar Chart
6.  Order Status Distribution --- Pie Chart

### Required interactive filters

-   Region
-   Category
-   Month
-   Sales Representative
-   Payment Mode

**Current workbook status:** The PivotTable and business-question
analysis sheets are populated. The `Dashboard` and `Charts` worksheets
are currently blank, so the interactive dashboard is a remaining
implementation task rather than a completed deliverable.

## 11. Workbook Structure

  -----------------------------------------------------------------------
  Worksheet                           Purpose
  ----------------------------------- -----------------------------------
  `Raw_Data`                          Original raw retail dataset

  `Clean_data`                        Cleaned dataset with calculated
                                      columns

  `Sorting and Filtering`             Sorting and filtering exercises

  `Formulas`                          Formula demonstrations and
                                      supporting calculations

  `Pivot_tables`                      Seven PivotTable summaries

  `Business Questions`                List of business questions

  `Business Answers`                  Results and supporting analysis for
                                      business questions

  `Charts`                            Reserved for project charts

  `Dashboard`                         Reserved for the interactive
                                      dashboard
  -----------------------------------------------------------------------

## 12. Tools and Skills Demonstrated

**Primary tool:** Microsoft Excel

-   Data cleaning and validation
-   Advanced Excel formulas and functions
-   Calculated columns
-   Sorting and filtering
-   PivotTables and PivotChart preparation
-   Conditional formatting
-   Retail sales and revenue analysis
-   Business question analysis
-   Dashboard planning and data visualization

## 13. Project Outcome

This project demonstrates an end-to-end Excel analysis workflow:
inspecting raw retail data, resolving data-quality issues, creating
calculated sales measures, answering business questions, and summarizing
results with PivotTables.

The workbook provides a foundation for an interactive retail performance
dashboard. Completing the dashboard worksheets with the required KPI
cards, charts, and slicers is the next step toward fulfilling the full
project brief.

------------------------------------------------------------------------

**Project:** Retail Sales Analysis & Business Performance Dashboard\
**Business domain:** Retail & Sales\
**Reporting period:** January--December 2024\
**Primary tool:** Microsoft Excel
