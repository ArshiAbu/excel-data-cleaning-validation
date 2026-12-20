# Data Cleaning & Validation (Excel)

This project contains an Excel workbook (`3. Data Cleaning & Validation.xlsx`) focused on identifying, cleaning, and validating messy employee records.

## Dataset Overview
- **Sheet Name:** `Sheet1`
- **Rows:** 130
- **Columns:** 8 (`Employee ID`, `Employee Name`, `Phone Number`, `Email`, `Department`, `Joining Date`, `Status`, `Unnamed: 7`)

## Key Data Quality Issues Identified
- **Inconsistent ID formats:** Mixed casing, spaces, and hyphens (e.g., `emp001`, `EMP-002`, `EMP 005`).
- **Phone Number formatting:** Extra spaces and missing entries (e.g., `98765 43211`).
- **Email validation:** Missing `@` symbol and null values (e.g., `anita.singhcompany.com`).
- **Missing values:** Blank cells across `Employee ID`, `Employee Name`, `Phone Number`, `Email`, `Department`, `Joining Date`, and `Status`.
- **Extra column:** Contains an unnamed column (`Unnamed: 7`) needing review or removal.

## Tools Used
- Microsoft Excel (Data Cleaning, Formatting & Validation)
