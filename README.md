# Global Layoffs ETL & Data Analysis Project | SQL & Python

## Project Overview

This project implements an **end-to-end ETL (Extract, Transform, Load) and Exploratory Data Analysis (EDA)** pipeline on a **global layoffs dataset** to uncover workforce reduction trends across **companies, industries, countries, and time periods**.  
The goal is to transform raw, inconsistent real-world data into an **analysis-ready dataset** and derive **actionable business insights** using **SQL and Python**.

---

## Tech Stack
- **SQL (MySQL)** – Data cleaning, transformations, CTEs, window functions  
- **Python (Pandas, NumPy)** – Data validation and analytical support  
- **CSV Dataset** – Global layoff records  

---

## ETL Pipeline

### **Extract**
- Imported raw layoffs data into MySQL staging tables

### **Transform**
- Standardized text fields (company, industry, country)
- Converted date fields into proper `DATE` format
- Handled missing, inconsistent, and duplicate records

### **Load**
- Loaded clean, structured data into the final table `layoffs_staging2` for analysis

---

##  Data Cleaning & Standardization

### **1. Standardizing Company Names**

UPDATE layoffs_staging2 
SET company = TRIM(company);
Removes extra spaces to avoid duplicate company records.

**2. Normalizing Industry Values (Crypto)**

UPDATE layoffs_staging2
SET industry = 'Crypto'
WHERE industry LIKE 'Crypto%';
Ensures consistent industry classification.

**3. Cleaning Country Names**

UPDATE layoffs_staging2
SET country = TRIM(TRAILING '.' FROM country)
WHERE country LIKE 'United States%';
Removes punctuation and naming inconsistencies.

**4. Converting Date Column to DATE Format**

ALTER TABLE layoffs_staging2
MODIFY COLUMN `date` DATE;

UPDATE layoffs_staging2
SET `date` = STR_TO_DATE(`date`, '%m/%d/%Y');
Enables accurate time-series analysis.

**5. Handling Missing and Invalid Records**

UPDATE layoffs_staging2
SET industry = NULL
WHERE industry = '';
sql
Copy code
DELETE 
FROM layoffs_staging2
WHERE total_laid_off IS NULL
AND percentage_laid_off IS NULL;
Removes unusable records and standardizes null values.

**6. Filling Missing Industry Values Using Self-Join**

UPDATE layoffs_staging2 st1
JOIN layoffs_staging2 st2
ON st1.company = st2.company
SET st1.industry = st2.industry  
WHERE st1.industry IS NULL
AND st2.industry IS NOT NULL;
Uses existing company data to populate missing industry values.

**📊 Exploratory Data Analysis (EDA)**

**7. Maximum Layoffs and Full Workforce Reductions**

SELECT MAX(total_laid_off), MAX(percentage_laid_off)
FROM layoffs_staging2;

**8. Companies with 100% Workforce Layoffs**

SELECT *
FROM layoffs_staging2
WHERE percentage_laid_off = 1
ORDER BY total_laid_off DESC;

**9. Companies with the Highest Total Layoffs**

SELECT company, SUM(total_laid_off)
FROM layoffs_staging2
GROUP BY company
ORDER BY 2 DESC;

**10. Layoff Timeline (Start and End Dates)**

SELECT MIN(`date`), MAX(`date`)
FROM layoffs_staging2;

**11. Industry-wise Layoff Impact**

SELECT industry, SUM(total_laid_off)
FROM layoffs_staging2
GROUP BY industry
ORDER BY 2 DESC;

**12. Country-wise Layoff Impact**

SELECT country, SUM(total_laid_off)
FROM layoffs_staging2
GROUP BY country
ORDER BY 2 DESC;

**13. Year-wise Layoff Trends**

SELECT YEAR(`date`) AS Layoff_year, SUM(total_laid_off)
FROM layoffs_staging2
GROUP BY Layoff_year
ORDER BY 2 DESC;

**14. Rolling Monthly Layoff Trend**

WITH Rolling_Total AS (
  SELECT SUBSTRING(`date`,1,7) AS Months,
         SUM(total_laid_off) AS Total
  FROM layoffs_staging2
  GROUP BY 1
)
SELECT Months, Total,
SUM(Total) OVER(ORDER BY Months) AS rolling_total
FROM Rolling_Total;

**15. Top 5 Companies by Layoffs Each Year**

WITH Comp_Year AS (
  SELECT company, YEAR(`date`) AS Years, SUM(total_laid_off) AS Laid_off
  FROM layoffs_staging2
  GROUP BY company, YEAR(`date`)
),
Comp_Rank AS (
  SELECT *,
  DENSE_RANK() OVER(PARTITION BY Years ORDER BY Laid_off DESC) AS RANKS
  FROM Comp_Year
)
SELECT *
FROM Comp_Rank
WHERE RANKS <= 5;


**Key Insights**

- Layoffs peaked during specific economic downturn periods
- Technology and Crypto industries were among the most impacted
- A small number of companies accounted for a major share of global layoffs
Certain countries experienced disproportionately high workforce reductions

Rolling trend analysis revealed prolonged layoff phases rather than isolated events
