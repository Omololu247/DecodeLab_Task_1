# DecodeLab_Task_1
🧹 Data Cleaning with Excel Power Query
🎯 Overview

Data cleaning was performed using **Microsoft Excel Power Query** to transform raw sales data into a structured and analysis-ready format. This step ensured data accuracy, consistency, and reliability before further analysis in SQL and Power BI.

🛠️ Tool Used

* **Microsoft Excel (Power Query Editor)**
  Power Query was used for:

  * Data transformation
  * Cleaning and preprocessing
  * Automating repeatable steps

📥 Data Import Process

* Loaded dataset into Excel
* Opened **Power Query Editor** using *“Get & Transform Data”*
* Converted raw data into a query for transformation


 🔧 Data Cleaning Steps
🔹 Handling Missing Values

* Identified null or blank cells
* Replaced or removed missing values where necessary

🔹 Data Type Conversion
* Ensured correct data types:

  * Date → Date format
  * Price/TotalPrice → Decimal number
  * Quantity → Whole number

🔹 Removing Duplicates
* Checked for duplicate records
* Removed duplicates to maintain data integrity
🔹 Column Renaming

* Renamed columns for clarity and consistency
  *(e.g., “total_price” → “TotalPrice”)*
🔹 Creating New Columns

* Generated calculated columns where needed:

  * TotalPrice = Quantity × Price
  * Extracted Month/Year from Date

🔹 Filtering & Cleaning Text
* Trimmed extra spaces
* Standardized text values (e.g., referral sources)

🔹 Outlier Awareness

* Reviewed extreme values in **TotalPrice**
* Flagged unusually high transactions for further analysis

🔄 Data Transformation Workflow
All cleaning steps were applied in **Power Query’s Applied Steps panel**, making the process:
* Repeatable
* Automated
* Easy to update when new data is added

📊 Outcome
* Clean, structured dataset ready for:

  * SQL querying
  * Power BI dashboarding
* Improved data quality and consistency
* Reduced errors in analysis

Key Benefits
* Faster data preparation
* Reusable transformation steps
* Improved analytical accuracy
* Seamless integration with Power BI
Conclusion
Using Excel Power Query significantly improved the efficiency of the data cleaning process. It ensured that the dataset was reliable and well-structured, forming a solid foundation for analysis and visualization.
