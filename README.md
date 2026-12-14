# Global Layoffs Data Analysis | SQL (MySQL)

## Project Overview

This project explores global company layoffs data using MySQL. It is organized into two stages: Data Cleaning and Exploratory Data Analysis (EDA).

The dataset contains information about company layoffs across different companies, industries, countries, and years.

## Project Objectives

- Prepare raw layoffs data for analysis.
- Identify and remove duplicate records.
- Standardize company, industry, country, and date values.
- Handle missing and blank values.
- Explore layoffs across different companies and industries.
- Analyze country-wise and year-wise layoffs.
- Calculate monthly layoffs and rolling totals.
- Identify the top five companies by layoffs for each year.

## Tools & Technologies

- MySQL
- SQL
- MySQL Workbench

## Dataset

**Dataset:** Global Layoffs Dataset

**Source:** [Kaggle – Global Layoffs Dataset](https://www.kaggle.com/datasets/swaptr/layoffs-2022)

The dataset contains the following columns:

- Company
- Location
- Industry
- Total Laid Off
- Percentage Laid Off
- Date
- Stage
- Country
- Funds Raised in Millions

## Project Structure

```text
Global-Layoffs-Data-Analysis/
│
├── README.md
│
├── Data/
│   └── layoffs.csv
│
└── SQL/
    ├── Data Cleaning.sql
    └── Exploratory Data Analysis.sql
```

## 1. Data Cleaning

Performed the following operations:

- Created staging tables to preserve the original dataset.
- Identified duplicate records using ROW_NUMBER().
- Removed duplicate records.
- Standardized company names using TRIM().
- Standardized industry names.
- Standardized country names.
- Converted date values into DATE format.
- Handled NULL and blank values.
- Filled missing industry values using self-joins.
- Removed records where both total_laid_off and percentage_laid_off were NULL.
- Removed unnecessary columns.

## 2. Exploratory Data Analysis (EDA)

Performed analysis using:

- MIN() and MAX()
- SUM() and GROUP BY
- ORDER BY
- Common Table Expressions (CTEs)
- Window Functions
- DENSE_RANK()
- Rolling Totals
- Year-wise and Month-wise Analysis

### Key Analysis Areas

1. Maximum and minimum layoffs.
2. Companies with the highest layoffs.
3. Industry-wise layoffs.
4. Country-wise layoffs.
5. Year-wise
