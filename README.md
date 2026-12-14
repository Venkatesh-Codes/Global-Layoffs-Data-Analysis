# Global Layoffs Data Analysis | SQL

## Project Overview

This project focuses on analyzing global company layoffs using SQL and MySQL. The objective is to explore layoff trends across different companies, industries, countries, and years to identify meaningful patterns and insights.

The project includes data cleaning, exploratory data analysis (EDA), and SQL queries to understand the impact of layoffs across the world.

## Project Objectives

- Clean and prepare raw layoffs data for analysis.
- Identify companies with the highest number of layoffs.
- Analyze layoffs across different countries and industries.
- Explore yearly and monthly layoff trends.
- Identify companies that experienced significant layoffs.
- Practice SQL techniques used in real-world data analysis.

## Tools and Technologies

- **Database:** MySQL
- **Language:** SQL
- **IDE:** MySQL Workbench
- **Dataset:** Global Layoffs Dataset (CSV)

## Repository Structure

```text
Global-Layoffs-Data-Analysis/
│
├── README.md
│
├── Data/
│   └── layoffs.csv
│
├── SQL/
│   ├── Data Cleaning.sql
│   └── Exploratory Data Analysis.sql
│
└── screenshots/
    ├── Top 10 laid_off Countries.png
    ├── Top 10 laid_off companies.png
    └── Top 2 laid_off Companies Year Wise.png
```

## Dataset Information

The project uses a global layoffs dataset containing information about companies that have announced layoffs.

The dataset includes fields such as:

- Company
- Location
- Industry
- Total laid-off employees
- Percentage laid off
- Date
- Company stage
- Country
- Funds raised

The original dataset is provided in the `Data` folder.

## Project Workflow

### 1. Data Cleaning

Performed data cleaning using SQL to improve data quality and prepare the dataset for analysis.

Key activities:

- Created a staging table.
- Checked and removed duplicate records.
- Standardized company and industry names.
- Handled blank and NULL values.
- Corrected data inconsistencies.
- Converted date values into the appropriate format.
- Prepared the cleaned data for exploratory analysis.

SQL file: `SQL/Data Cleaning.sql`

### 2. Exploratory Data Analysis (EDA)

Performed exploratory analysis to identify patterns and trends in global layoffs.

Key analysis areas:

- Identified companies with the highest layoffs.
- Analyzed layoffs by country.
- Analyzed layoffs by industry.
- Explored yearly layoffs trends.
- Examined monthly layoffs trends.
- Identified companies with 100% layoffs.
- Analyzed companies with the highest total layoffs.
- Used rolling totals to understand layoffs over time.
- Used ranking techniques to identify top companies by year.

SQL file: `SQL/Exploratory Data Analysis.sql`

## SQL Concepts Used

- SELECT
- WHERE
- GROUP BY
- ORDER BY
- HAVING
- Aggregate Functions
- JOIN
- Common Table Expressions (CTEs)
- Window Functions
- DENSE_RANK()
- SUM()
- MIN() and MAX()
- Date Functions
- Subqueries
- Temporary Tables

## Project Screenshots

### Top 10 Laid-off Countries

![Top 10 Laid-off Countries](screenshots/Top%2010%20laid_off%20Countries.png)

### Top 10 Laid-off Companies

![Top 10 Laid-off Companies](screenshots/Top%2010%20laid_off%20companies.png)

### Top Companies by Year

![Top Companies by Year](screenshots/Top%202%20laid_off%20Companies%20Year%20Wise.png)

## Key Skills Demonstrated

- SQL Data Cleaning
- Exploratory Data Analysis
- Data Transformation
- Data Aggregation
- Data Analysis
- Window Functions
- Problem Solving
- Analytical Thinking

## How to Use This Project

1. Clone or download this repository.
2. Open MySQL Workbench.
3. Import the `Data/layoffs.csv` dataset into MySQL.
4. Execute `SQL/Data Cleaning.sql` to clean the data.
5. Execute `SQL/Exploratory Data Analysis.sql` to perform the analysis.
6. Review the SQL queries and project screenshots.

## Conclusion

This project helped me strengthen my SQL skills by working with a real-world layoffs dataset. Through data cleaning and exploratory analysis, I explored layoff patterns across companies, industries, countries, and years.

It provided practical experience in using SQL to transform raw data into meaningful insights.

---

**Project Type:** Data Analysis | SQL

**Author:** Venkatesh
