# 🧹 SQL Data Cleaning & EDA Project – Layoffs Dataset

![Layoffs Data Screenshot](https://github.com/asterray03/sql-layoffs-data-cleaning/blob/main/sql_data_cleaning/Screenshot%202025-08-21%20232547.png?raw=true)

## 📌 Overview
This project demonstrates how to **clean messy data using SQL** and then perform **exploratory analysis** on global layoff trends.  

The dataset (`layoffs.csv`) contained:
- Duplicate records  
- Incorrect date formats  
- Null and blank values  
- Inconsistent text formatting (e.g., `"Crypto"`, `"Crypto Currency"`)  
- Extra/unnecessary columns  

Using **MySQL**, these issues were systematically fixed, and the cleaned dataset was used for further analysis.  

---

## 🛠️ Technologies Used
- **MySQL 8.0**
- **SQL Window Functions** (`ROW_NUMBER()`, `DENSE_RANK()`)
- **GitHub** for version control

---

## 🔑 Data Cleaning Steps
1. **Remove Duplicates**  
   - Used `ROW_NUMBER()` with `PARTITION BY` to find duplicate rows.  
   - Deleted duplicate entries.

2. **Standardize Data**  
   - Trimmed extra spaces (`TRIM()`).  
   - Fixed inconsistent country names (`United States. → United States`).  
   - Standardized industry names (`Crypto% → Crypto`).  
   - Converted text dates to `DATE` format (`STR_TO_DATE()`).

3. **Handle Nulls / Blanks**  
   - Converted empty strings to `NULL`.  
   - Populated missing industries using self-joins.  
   - Dropped rows where both `total_laid_off` and `percentage_laid_off` were `NULL`.

4. **Drop Irrelevant Columns**  
   - Removed helper column `row_num` after deduplication.

---

## 📊 Exploratory Data Analysis (EDA)
After cleaning, several queries were performed to understand layoff patterns:

- **Max layoffs and percentages**  
- **Top companies by layoffs**  
- **Layoffs by country**  
- **Layoffs by funding stage**  
- **Monthly rolling totals**  
- **Top 5 companies per year (by layoffs)**  

📸 Example Query Result:

```sql
WITH Company_Year AS (
    SELECT company, YEAR(`date`) AS years,
           SUM(total_laid_off) AS total_laid_off
    FROM layoffs_staging2
    GROUP BY company, YEAR(`date`)
), Company_Year_Rank AS (
    SELECT *, DENSE_RANK() OVER (
            PARTITION BY years ORDER BY total_laid_off DESC
    ) AS Ranking
    FROM Company_Year
    WHERE years IS NOT NULL
)
SELECT * FROM Company_Year_Rank
WHERE Ranking <= 5;
