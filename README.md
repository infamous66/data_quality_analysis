# Data Quality Analysis for Online Retail Transactions

This project implements comprehensive data quality checks for an online retail transactions dataset. The checks are designed to identify data quality issues that could impact analytics, reporting, and business decision-making.

## Project Overview

The project performs five critical data quality checks on retail transaction data to ensure data reliability, completeness, and consistency. Each check focuses on a specific data quality dimension and identifies corrupted or problematic records that require attention.

## Data Quality Checks

### Check 1: Completeness - Missing Critical Fields
**Severity Level:** CRITICAL  
**Data Quality Dimension:** Completeness

This check verifies that all essential fields required for transaction processing and analytics are present and not empty. It identifies records where critical fields such as InvoiceNo, StockCode, Quantity, InvoiceDate, UnitPrice, or CustomerID are missing or empty.

**Impact:** Missing critical transaction fields would prevent accurate revenue calculations, inventory tracking, and customer analysis. Records with missing critical fields cannot be reliably used for business intelligence or reporting purposes.

---

### Check 2: Validity - Invalid Quantity Values
**Severity Level:** WARNING  
**Data Quality Dimension:** Validity

This check identifies records with invalid quantity values that may indicate data entry errors or data corruption. Specifically, it flags:
- Records with zero quantities (which may indicate data entry errors)
- Records with extremely large quantities exceeding 10,000 units (which may indicate data corruption or input errors)

**Note:** Negative quantities are considered valid as they represent returns or cancellations (typically associated with InvoiceNo starting with 'C').

**Impact:** Zero quantities may indicate data entry issues but won't break calculations. Extremely large quantities could skew analytics but may be legitimate bulk orders. This check helps identify potential data quality issues for review.

---

### Check 3: Validity - Invalid Price Values
**Severity Level:** CRITICAL  
**Data Quality Dimension:** Validity

This check detects records with invalid unit prices that could significantly impact financial calculations. It identifies:
- Records with negative prices (which should not exist for regular transactions)
- Records with zero prices (which may indicate free items or data errors)
- Records with unreasonably high prices exceeding 10,000 (which may indicate data corruption)

**Impact:** Invalid prices directly impact revenue calculations, financial reporting, and profitability analysis. Negative or zero prices could indicate serious data integrity issues that must be addressed immediately.

---

### Check 4: Consistency - Invoice Date Format and Range Validation
**Severity Level:** CRITICAL  
**Data Quality Dimension:** Consistency / Timeliness

This check ensures invoice dates are valid, properly formatted, and within reasonable business date ranges. It validates:
- Records with null or empty invoice dates
- Records with future dates (dates beyond the current date)
- Records with dates before 2010 (before business inception)
- Date consistency: All records with the same InvoiceNo should have the same invoice date (allowing up to 1 minute difference for processing time)

**Impact:** Invalid or inconsistent dates prevent accurate time-series analysis, trend identification, and temporal reporting. Future dates indicate data quality issues that must be resolved. Inconsistent dates for the same invoice could indicate data loading or processing errors.

---

### Check 5: Uniqueness - Duplicate Transaction Records
**Severity Level:** WARNING  
**Data Quality Dimension:** Uniqueness

This check identifies duplicate transaction records where the same combination of InvoiceNo, StockCode, InvoiceDate, Quantity, and UnitPrice appears multiple times in the dataset. Such duplicates may indicate data loading errors or system issues.

**Impact:** Duplicate records can lead to inflated metrics in analytics (double-counting revenue, quantities, etc.). However, some legitimate scenarios might exist (e.g., same item purchased multiple times in separate transactions), so this requires business context to determine if action is needed.

---

## Project Files

### `data_quality_checks.ipynb`
A Jupyter notebook containing the complete implementation of all five data quality checks using Python and pandas. The notebook includes:
- Data loading and preprocessing
- Detailed implementation of each check with comprehensive reporting
- Sample output showing problematic records
- Summary report aggregating all check results
- SQL query examples for each check (for reference)

**Usage:** Run the notebook cells sequentially to execute all data quality checks and view the results.

### `data_quality_checks.md`
A markdown documentation file providing detailed technical specifications for each data quality check. This file includes:
- Detailed descriptions of what each check verifies
- SQL query examples for identifying corrupted rows
- Severity levels and impact assessments
- Data quality dimension classifications

**Usage:** Reference this file for understanding the technical implementation details and SQL queries for each check.

### `data.csv`
The retail transactions dataset being analyzed. This CSV file contains transaction records with the following fields:
- **InvoiceNo**: Invoice number (unique identifier for each transaction)
- **StockCode**: Product stock code
- **Description**: Product description
- **Quantity**: Quantity of items in the transaction
- **InvoiceDate**: Date and time of the invoice
- **UnitPrice**: Unit price of the product
- **CustomerID**: Customer identifier
- **Country**: Country where the transaction occurred

**Note:** This file contains the actual transaction data that is analyzed by the quality checks.

### `.gitignore`
Configuration file that specifies which files and directories should be ignored by Git version control. This helps keep the repository clean by excluding:
- Python cache files and virtual environments
- Jupyter notebook checkpoints
- IDE configuration files
- Operating system files
- Temporary files

### `README.md`
This file - provides an overview of the project, descriptions of all checks, and documentation of project files.

---

## Data Quality Dimensions Covered

The project covers four essential data quality dimensions:

1. **Completeness** - Ensures critical fields are present and not empty
2. **Validity** - Ensures values are within acceptable ranges and formats
3. **Consistency** - Ensures date formats and ranges are valid and consistent
4. **Uniqueness** - Identifies potential duplicate records

---

## Usage

1. **Using the Jupyter Notebook:**
   - Open `data_quality_checks.ipynb` in Jupyter Notebook or JupyterLab
   - Ensure the `data.csv` file is in the same directory
   - Run all cells sequentially to execute the checks
   - Review the output for each check to identify data quality issues

2. **Using SQL Queries:**
   - Refer to `data_quality_checks.md` for SQL query examples
   - Execute the queries against your database to identify corrupted rows
   - Each query returns the actual problematic records for review

---

## Requirements

- Python 3.x
- pandas
- numpy
- Jupyter Notebook (for running the notebook)
- A database system (if using SQL queries directly)

---

## Severity Levels

- **CRITICAL**: Issues that must be resolved immediately as they directly impact data integrity and business calculations
- **WARNING**: Issues that should be reviewed and may require business context to determine if action is needed
