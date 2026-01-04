📄 Project Overview

This project focuses on cleaning and preparing the “World Layoffs 2022” dataset for analysis using MySQL. The dataset contains information on layoffs across companies worldwide in 2022, including the company, industry, location, total layoffs, percentage of workforce affected, funding stage, country, and funding raised.

The goal of this project is to:

Create a staging table to preserve raw data.

Identify and remove duplicates accurately.

Standardize and correct inconsistent data (industry names, country names, and dates).

Handle NULLs and missing values for proper analysis.

Remove unusable rows and columns, ensuring clean data ready for EDA or visualization.

🗃 Dataset

Source: Kaggle – World Layoffs 2022

Columns:

company – Name of the company

location – City or region of the layoffs

industry – Industry the company operates in

total_laid_off – Number of employees laid off

percentage_laid_off – Percentage of workforce affected

date – Date of the layoffs

stage – Funding stage of the company (if applicable)

country – Country of operation

funds_raised_millions – Total funding raised by the company

🧹 Data Cleaning Workflow

The project follows a step-by-step SQL-based cleaning process:

1. Staging Table

Created layoffs_staging as a backup of the raw dataset.

All cleaning operations are performed on staging tables to ensure the original data remains unchanged.

2. Deduplication

Added a ROW_NUMBER() column to detect duplicates based on all key fields.

Removed duplicates while preserving one original record.

Ensured MySQL compatibility without using CTE deletions (not supported in MySQL).

3. Standardization

Standardized industry names (e.g., all “CryptoCurrency” variations → Crypto).

Cleaned country names (removed trailing periods).

Converted date strings to MySQL DATE type.

Set empty strings to NULL for easier handling.

4. Handling NULL Values

Kept NULL for fields like total_laid_off, percentage_laid_off, and funds_raised_millions for analytical purposes.

Removed rows that were completely unusable (total_laid_off AND percentage_laid_off NULL).

5. Final Inspection

Verified cleaned data with SELECT queries.

Checked distinct values for industry and country to ensure consistency.

⚙️ SQL Tools & Techniques Used

Staging tables for data safety

ROW_NUMBER() window function for duplicates

NULL-safe updates (<=>) in joins

STR_TO_DATE() for date conversion

Standardization using UPDATE statements

Conditional deletion for unusable rows
