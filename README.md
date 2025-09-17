# Data Cleaning
  
### Project Overview
This project focuses on cleaning, standardizing, and consolidating two separate batches of retail superstore sales data into a single reliable dataset. The goal was to ensure consistency, accuracy, and readiness for business analysis. Both datasets, though similar in structure, contained inconsistencies, missing values, and formatting errors that required systematic data cleaning and transformation.

### Messy Dataset
<img width="1920" height="1080" alt="Screenshot (382)" src="https://github.com/user-attachments/assets/d21d00b2-0c3d-44e8-a687-d6b03de5709a" />

### Cleaned Dataset

<img width="1920" height="1080" alt="Screenshot (381)" src="https://github.com/user-attachments/assets/d0de400e-079a-4236-93e4-828151745182" />



### Tools Used
  - Microsoft Excel – for data cleaning, formatting, and analysis.
  - Excel Power Query – for data consolidation, transformation, and automation of cleaning steps.

## Steps Taken
### Data Consolidation
  Combination of the two datasets (Batch 1 and Batch 2) into one unified sheet called “Combined Data” with 7,000 records.

### Splitting Customer Info
  The Customer Info field was splitted into two separate columns using text-to-column function:
  - Customer Name
  - Customer ID.

### Order Date Cleaning
  - Standardization of date formats.
  - Replacement of invalid dates with a default (01/01/2021) and flagged them for review using the Conditional Formatting.

### Ship Mode Standardization 
  - Fixed inconsistent and misspelled entries using the Find and Replace function.
  - Ensured the ship modes followed a controlled list: Standard Class, Second Class, Same Day, and First Class.
  - Filled missing values appropriately(Unknown).

### State Column Cleaning
  - Normalized state names (e.g., calif. → California, NY → New York) using the Find and Replace function.
  - Filled missing values appropriately(Unknown).

### Category Normalization
  - Corrected inconsistent entries (e.g., Furn, Office supply) into standardized categories using the Find and Replace function: Technology, Furniture, and Office Supplies.

### Sales Column Cleaning
  - Removal of currency symbols and formatting inconsistencies ($300 → 300, 125,00 → 125.00) using Find and Replace function.
  - Replaced blanks or invalid entries with 0 and flagged for review.
  - Converted to a numeric column with consistent decimal formatting.

### Quantity Standardization
  - Converted text-based values (e.g., five → 5) using Find and Replace Function.
  - Replaced missing or invalid entries with 0 and flagged for review using the Conditional Formatting.

### Key Insights from Cleaned Dataset
  - Total Sales Value: $558,071.45 (This was calculated using the SUM function)
  - Customers Using Standard Class Ship Mode: 2012 ( This was calculated using the COUNTIF(Combined_Data[Ship Mode],"Standard Class"))
  - Unique Customers in the Dataset: 6 (Calculated by using the COUNTA(UNIQUE(Combined_Data[Customer Name],FALSE,FALSE)))

### Conclusion
This project successfully cleaned, standardized, and consolidated two separate batches of superstore sales data into a single, analysis-ready dataset. Key issues such as inconsistent dates, customer info, sales formats, categories, and shipping modes were resolved, ensuring accurate and reliable insights. The cleaned dataset enables precise reporting of total sales, customer behavior, and shipping preferences, providing a strong foundation for data-driven business decisions. This exercise highlights the importance of thorough data cleaning in delivering trustworthy analytics and actionable insights.
