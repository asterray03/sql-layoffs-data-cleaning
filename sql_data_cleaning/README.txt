SQL Data Cleaning & EDA Project – Layoffs Dataset

Overview
--------
This project focuses on data cleaning and exploratory analysis of a global tech layoffs dataset using MySQL.

The raw dataset contained messy and inconsistent values such as:
- Duplicate records
- Incorrect date formats
- Null and blank values
- Inconsistent text formatting (e.g., "Crypto", "Crypto Currency")
- Unnecessary columns

The goal was to transform the raw data into a clean dataset and then perform exploratory queries to understand trends in layoffs.

Technologies Used
-----------------
- MySQL 8.0
- SQL Window Functions (ROW_NUMBER(), DENSE_RANK())
- GitHub for version control

Data Cleaning Steps
-------------------
1. Remove Duplicates
   - Used ROW_NUMBER() with PARTITION BY to identify duplicate rows.
   - Deleted duplicate records.

2. Standardize Data
   - Trimmed extra spaces using TRIM().
   - Standardized company and industry names.
   - Fixed inconsistent country values (United States. → United States).
   - Converted text dates into DATE format using STR_TO_DATE().

3. Handle Null / Blank Values
   - Replaced blank industry values with NULL.
   - Populated missing industries using self-joins (based on company).
   - Dropped rows with missing layoff data (total_laid_off and percentage_laid_off both NULL).

4. Remove Irrelevant Columns
   - Dropped helper column row_num after deduplication.

Exploratory Data Analysis (EDA)
-------------------------------
Queries included:
- Maximum layoffs and percentage laid off
- Companies with highest layoffs
- Layoffs by country
- Layoffs by stage of funding
- Rolling monthly layoffs
- Top 5 companies per year by layoffs

Project Structure
-----------------
sql-layoffs-data-cleaning/
│── layoffs.csv          # Raw dataset
│── Layoffs.sql          # SQL script (cleaning + analysis)
│── README.txt           # Documentation

How to Run
----------
1. Clone the repository:
   git clone https://github.com/YOUR_USERNAME/sql-layoffs-data-cleaning.git

2. Import layoffs.csv into MySQL as a table (layoffs).
3. Run Layoffs.sql in MySQL Workbench (or terminal client).
4. Explore cleaned data and query results.

Learning Outcomes
-----------------
- Hands-on experience in data cleaning using SQL.
- Understanding of window functions for deduplication and ranking.
- Practical exposure to data preprocessing before analysis.
- Insights into global layoff trends from 2020–2023.

Future Enhancements
-------------------
- Automate cleaning via stored procedures.
- Integrate with Python (Pandas + SQLAlchemy) for combined preprocessing and visualization.
- Build an interactive dashboard (Power BI / Tableau) for layoffs trends.

Author
------
Your Name
Email: your.email@example.com
LinkedIn: https://linkedin.com/in/yourprofile
GitHub: https://github.com/YOUR_USERNAME
