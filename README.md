# Task 1: Data Cleaning and Preprocessing (Excel Power Query)

## Objective
The objective of this task was to clean and prepare a raw dataset (with nulls, duplicates, inconsistent formats, and unstructured text) using **Excel Power Query**.  
The final output is a cleaned dataset that is consistent, reliable, and ready for analysis.

---

## Files in this Repository
- **task1_sales_data.csv** → Raw dataset (uncleaned version)  
- **task1_solution.xlsx** → Cleaned dataset (after applying Power Query steps)  
- **README.md** → Documentation of the process  

---

## Steps Performed in Power Query
1. **Loaded Data**
   - Imported the raw CSV file into Power Query.

2. **Handled Missing Values**
   - Identified and replaced blanks or nulls with appropriate values, or removed rows where necessary.

3. **Removed Duplicates**
   - Used *Remove Duplicates* in Power Query to ensure each record is unique.

4. **Standardized Text**
   - Cleaned column values such as `Country`, `City`, and `Segment` by making them consistent (e.g., proper case, trimmed spaces).

5. **Converted Data Types**
   - Changed column types for accurate analysis:
     - `Profit`, `Amount`, `Discount` → Decimal Numbers (removed symbols like `%`, `₤`).  
     - `Quantity` → Whole Number.  
     - `Order Date`, `Ship Date` → Date format (`dd-mm-yyyy`).  

6. **Renamed Columns**
   - Adjusted headers to be clear and uniform (e.g., no spaces, consistent casing).

---

## Deliverables
- **Cleaned Dataset:** `task1_solution.xlsx`  
- **Summary of Changes:** Missing values handled, duplicates removed, data types corrected, text standardized, and dates formatted consistently.  

---

## Dataset Reference
Dataset adapted from **Kaggle Sales Data** (used for Task 1: Data Cleaning & Preprocessing).

---

## Tools Used
- **Microsoft Excel (Power Query)**  

---

### Author
*This project is part of Task 1: Data Cleaning & Preprocessing.*
