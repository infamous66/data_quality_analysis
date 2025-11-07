# Data Quality Checks for Online Retail Transactions Dataset

## Overview
This document outlines five data quality checks designed to ensure the reliability of the `data.csv` dataset for analytics and reporting purposes.

---

## Check 1: Completeness - Missing Critical Fields

**What it verifies:**  
Ensures that essential fields required for transaction processing and analytics are not null or empty. Specifically checks InvoiceNo, StockCode, Quantity, InvoiceDate, and UnitPrice.

**Data Quality Dimension:**  
Completeness

**SQL Logic:**
```sql
-- Records with missing critical fields
SELECT 
    InvoiceNo,
    StockCode,
    Description,
    Quantity,
    InvoiceDate,
    UnitPrice,
    CustomerID,
    Country
FROM transactions
WHERE (InvoiceNo IS NULL OR TRIM(InvoiceNo) = '')
   OR (StockCode IS NULL OR TRIM(StockCode) = '')
   OR Quantity IS NULL
   OR (CustomerID IS NULL OR TRIM(CAST(CustomerID AS VARCHAR)) = '')
   OR (InvoiceDate IS NULL OR TRIM(InvoiceDate) = '')
   OR UnitPrice IS NULL;
```

**Severity Level:**  
**CRITICAL** - Missing critical transaction fields would prevent accurate revenue calculations, inventory tracking, and customer analysis.

---

## Check 2: Validity - Invalid Quantity Values

**What it verifies:**  
Identifies records with invalid quantity values, including zero quantities (which may indicate data entry errors) and extremely large quantities that may indicate data corruption or input errors. Note: Negative quantities are valid as they represent returns/cancellations (typically associated with InvoiceNo starting with 'C').

**Data Quality Dimension:**  
Validity

**SQL Logic:**
```sql
-- Records with zero quantity
SELECT 
    InvoiceNo,
    StockCode,
    Description,
    Quantity,
    UnitPrice
FROM transactions
WHERE Quantity = 0;

-- Records with extremely large quantity (>10,000)
SELECT 
    InvoiceNo,
    StockCode,
    Description,
    Quantity,
    UnitPrice
FROM transactions
WHERE Quantity > 10000;
```

**Severity Level:**  
**WARNING** - Zero quantities may indicate data entry issues but won't break calculations. Extremely large quantities could skew analytics but may be legitimate bulk orders. This check helps identify potential data quality issues for review.

---

## Check 3: Validity - Invalid Price Values

**What it verifies:**  
Detects records with invalid unit prices, including negative prices (which should not exist for regular transactions), zero prices (which may indicate free items or data errors), and unreasonably high prices that may indicate data corruption.

**Data Quality Dimension:**  
Validity

**SQL Logic:**
```sql
-- Records with negative prices
SELECT 
    InvoiceNo,
    StockCode,
    Description,
    Quantity,
    UnitPrice
FROM transactions
WHERE UnitPrice < 0;

-- Records with zero prices
SELECT 
    InvoiceNo,
    StockCode,
    Description,
    Quantity,
    UnitPrice
FROM transactions
WHERE UnitPrice = 0;

-- Records with extremely high prices (>10,000)
SELECT 
    InvoiceNo,
    StockCode,
    Description,
    Quantity,
    UnitPrice
FROM transactions
WHERE UnitPrice > 10000;
```

**Severity Level:**  
**CRITICAL** - Invalid prices directly impact revenue calculations, financial reporting, and profitability analysis. Negative or zero prices could indicate serious data integrity issues.

---

## Check 4: Consistency - Invoice Date Format and Range Validation

**What it verifies:**  
Ensures invoice dates are in a valid format, within a reasonable business date range (not in the future, not before business inception), and that the date format is consistent across all records. Also checks that orders with the same InvoiceNo have consistent dates (allowing up to 1 minute difference).

**Data Quality Dimension:**  
Consistency / Timeliness

**SQL Logic:**
```sql
-- Records with null or empty dates
SELECT 
    InvoiceNo,
    StockCode,
    InvoiceDate
FROM transactions
WHERE InvoiceDate IS NULL OR TRIM(InvoiceDate) = '';

-- Records with future dates
SELECT 
    InvoiceNo,
    StockCode,
    InvoiceDate,
    CAST(InvoiceDate AS DATETIME) as parsed_date
FROM transactions
WHERE InvoiceDate IS NOT NULL 
  AND TRIM(InvoiceDate) != ''
  AND CAST(InvoiceDate AS DATETIME) > CURRENT_TIMESTAMP;

-- Records with dates before 2010
SELECT 
    InvoiceNo,
    StockCode,
    InvoiceDate,
    CAST(InvoiceDate AS DATETIME) as parsed_date
FROM transactions
WHERE InvoiceDate IS NOT NULL 
  AND TRIM(InvoiceDate) != ''
  AND CAST(InvoiceDate AS DATETIME) < '2010-01-01';

-- Date Consistency Check: Same InvoiceNo should have same InvoiceDate
-- (Allowing up to 1 minute difference)
-- Records from invoices with inconsistent dates (>1 minute difference)
WITH invoice_date_stats AS (
    SELECT 
        InvoiceNo,
        MIN(CAST(InvoiceDate AS DATETIME)) as min_date,
        MAX(CAST(InvoiceDate AS DATETIME)) as max_date,
        COUNT(*) as record_count,
        DATEDIFF(SECOND, MIN(CAST(InvoiceDate AS DATETIME)), MAX(CAST(InvoiceDate AS DATETIME))) as time_diff_seconds
    FROM transactions
    WHERE InvoiceDate IS NOT NULL AND TRIM(InvoiceDate) != ''
    GROUP BY InvoiceNo
    HAVING DATEDIFF(SECOND, MIN(CAST(InvoiceDate AS DATETIME)), MAX(CAST(InvoiceDate AS DATETIME))) > 60
)
SELECT 
    t.InvoiceNo,
    t.StockCode,
    t.InvoiceDate,
    ids.min_date,
    ids.max_date,
    ids.time_diff_seconds,
    ROUND(ids.time_diff_seconds / 60.0, 1) as time_diff_minutes
FROM transactions t
JOIN invoice_date_stats ids ON t.InvoiceNo = ids.InvoiceNo
ORDER BY t.InvoiceNo, t.InvoiceDate;
```

**Severity Level:**  
**CRITICAL** - Invalid or inconsistent dates prevent accurate time-series analysis, trend identification, and temporal reporting. Future dates indicate data quality issues that must be resolved.

---

## Check 5: Uniqueness and Referential Integrity - Duplicate Transaction Records

**What it verifies:**  
Identifies duplicate transaction records where the same InvoiceNo, StockCode, InvoiceDate, Quantity, and UnitPrice combination appears multiple times, which may indicate data loading errors or system issues.

**Data Quality Dimension:**  
Uniqueness

**SQL Logic:**
```sql
-- All duplicate records
WITH duplicate_groups AS (
    SELECT 
        InvoiceNo,
        StockCode,
        InvoiceDate,
        Quantity,
        UnitPrice
    FROM transactions
    GROUP BY InvoiceNo, StockCode, InvoiceDate, Quantity, UnitPrice
    HAVING COUNT(*) > 1
)
SELECT 
    t.*
FROM transactions t
INNER JOIN duplicate_groups dg ON 
    t.InvoiceNo = dg.InvoiceNo 
    AND t.StockCode = dg.StockCode
    AND t.InvoiceDate = dg.InvoiceDate
    AND t.Quantity = dg.Quantity
    AND t.UnitPrice = dg.UnitPrice
ORDER BY t.InvoiceNo, t.StockCode, t.InvoiceDate, t.Quantity, t.UnitPrice;
```

**Severity Level:**  
**WARNING** - Duplicate records can lead to inflated metrics in analytics (double-counting revenue, quantities, etc.). However, some legitimate scenarios might exist (e.g., same item purchased multiple times in separate transactions), so this requires business context to determine if action is needed.

---

## Summary

These five checks cover the essential data quality dimensions:
1. **Completeness** - Ensures critical fields are present
2. **Validity** - Ensures values are within acceptable ranges
3. **Consistency** - Ensures date formats and ranges are valid
4. **Uniqueness** - Identifies potential duplicate records

The checks are designed to be run regularly as part of a data quality monitoring process, with critical issues requiring immediate attention and warnings flagged for review.

