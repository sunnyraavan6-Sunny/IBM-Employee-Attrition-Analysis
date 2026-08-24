## IBM Employee Attrition Analysis

This project analyzes employee attrition (turnover) for an HR/Operations team using:

    - **Excel** for KPIs, pivot tables, and an interactive dashboard  
    - **MySQL** for SQL-based analysis  
    - **BA-style documentation** of findings and recommendations  
The dataset is the well-known **IBM HR Analytics Employee Attrition** dataset (publicly available).

---

## 🎯 Business Question

* The company is experiencing high employee attrition and wants to understand:
    - Which departments and roles are losing people the fastest?  
    - Which age and tenure segments are at the highest risk?  
    - What actions HR can take to reduce attrition?
  
---

## 📊 Excel Analysis & Dashboard

Steps in Excel:
* Loaded the raw HR-Employee-Attrition Raw.csv and saved it as "hr_analytics Cleaned.xlsx".
* Created helper fields:
    - AgeBand (groups ages into <25, 25–34, 35–44, 45–54, 55+)
    - AttritionFlag (1 if Attrition = "Yes", else 0)
* Built PivotTables to analyze attrition:
    - By Department
    - By Job Role
    - By Age Band
    - By YearsAtCompany
* Built an interactive dashboard in hr_analytics Cleaned.xlsx with:
    * KPIs:
        - Total Employees
        - Attrition Count
        - Attrition Rate (%)
    * Charts:
        - Attrition by Department (bar chart)
        - Attrition by Age Band (column chart)
        - Attrition by Years at Company (line chart)
    * Slicers for:
        - Department
        - Gender
        - Marital Status
      
To view the dashboard, open "excel DashBoard/hr_analytics Cleaned.xlsx" and go to the Dashboard sheet.

![HR Attrition Dashboard](DashBoard.png)

To view the dashboard, open "PowerBI DashBoard/PowerBI.png" 

![HR Attrition Dashboard](PowerBI.png)


---

## 🧮 SQL / MySQL Analysis

The file "sql/SQL_Script.sql" contains the main queries used to reproduce the Excel pivots in MySQL.
Key queries include:

- Overall attrition rate-- 
SELECT
  COUNT(*) AS total_employees,
  SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) AS left_company,
  ROUND(100.0 * SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) / COUNT(*), 2) AS attrition_rate
FROM employees;

       -- Step 2 — Analysis queries-- 

-- Q1: Attrition rate by department
SELECT Department,
       COUNT(*) AS total,
       SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) AS left_count,
       ROUND(100.0 * SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) / COUNT(*), 2) AS attrition_pct
FROM employees
GROUP BY Department
ORDER BY attrition_pct DESC;

-- Q2: Does salary affect attrition?
SELECT
  CASE
    WHEN MonthlyIncome < 3000 THEN 'Low (under 3k)'
    WHEN MonthlyIncome BETWEEN 3000 AND 6000 THEN 'Mid (3k-6k)'
    WHEN MonthlyIncome BETWEEN 6000 AND 12000 THEN 'Upper Mid (6k-12k)'
    ELSE 'High (12k+)'
  END AS salary_band,
  COUNT(*) AS employees,
  ROUND(100.0 * SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) / COUNT(*), 2) AS attrition_pct
FROM employees
GROUP BY salary_band
ORDER BY attrition_pct DESC;

-- Q3: Overtime and attrition — biggest factor?
SELECT OverTime,
       COUNT(*) AS employees,
       SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) AS left_count,
       ROUND(100.0 * SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) / COUNT(*), 2) AS attrition_pct
FROM employees
GROUP BY OverTime;

-- Q4: Job satisfaction vs attrition
SELECT JobSatisfaction,
       CASE JobSatisfaction
         WHEN 1 THEN 'Low'
         WHEN 2 THEN 'Medium'
         WHEN 3 THEN 'High'
         WHEN 4 THEN 'Very High'
       END AS satisfaction_label,
       COUNT(*) AS employees,
       ROUND(100.0 * SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) / COUNT(*), 2) AS attrition_pct
FROM employees
GROUP BY JobSatisfaction
ORDER BY JobSatisfaction;

-- Q5: Work-life balance impact
SELECT WorkLifeBalance,
       CASE WorkLifeBalance
         WHEN 1 THEN 'Bad'
         WHEN 2 THEN 'Good'
         WHEN 3 THEN 'Better'
         WHEN 4 THEN 'Best'
       END AS wlb_label,
       COUNT(*) AS employees,
       ROUND(100.0 * SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) / COUNT(*), 2) AS attrition_pct
FROM employees
GROUP BY WorkLifeBalance
ORDER BY WorkLifeBalance;

-- Q6: Age group analysis
SELECT
  CASE
    WHEN Age < 25 THEN 'Under 25'
    WHEN Age BETWEEN 25 AND 35 THEN '25-35'
    WHEN Age BETWEEN 35 AND 45 THEN '35-45'
    ELSE 'Over 45'
  END AS AgeBand,
  COUNT(*) AS employees,
  ROUND(100.0 * SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) / COUNT(*), 2) AS attrition_pct,
  ROUND(AVG(MonthlyIncome), 0) AS avg_salary
FROM employees
GROUP BY AgeBand
ORDER BY attrition_pct DESC;

-- Q7: Years since promotion — do stuck employees leave?
SELECT
  CASE
    WHEN YearsSinceLastPromotion = 0 THEN 'Just promoted'
    WHEN YearsSinceLastPromotion BETWEEN 1 AND 2 THEN '1-2 years'
    WHEN YearsSinceLastPromotion BETWEEN 3 AND 5 THEN '3-5 years'
    ELSE 'Over 5 years'
  END AS promotion_gap,
  COUNT(*) AS employees,
  ROUND(100.0 * SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) / COUNT(*), 2) AS attrition_pct
FROM employees
GROUP BY promotion_gap
ORDER BY attrition_pct DESC;

-- Q8: Profile of employees most likely to leave
SELECT
  Department,
  JobRole,
  OverTime,
  ROUND(AVG(MonthlyIncome), 0) AS avg_salary,
  ROUND(AVG(YearsSinceLastPromotion), 1) AS avg_years_since_promo,
  COUNT(*) AS employees,
  ROUND(100.0 * SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) / COUNT(*), 2) AS attrition_pct
FROM employees
GROUP BY Department, JobRole, OverTime
HAVING COUNT(*) >= 10
ORDER BY attrition_pct DESC
LIMIT 15;


---

## 🔍 Key Insights (from dashboard & SQL)

Some of the main findings (using this dataset):
* Overall attrition is around 16
* Sales and HR departments have higher attrition rates than R&D.
* Sales Representatives and Laboratory Technicians are among the highest-risk roles.
* Attrition is highest for employees under 25 and within their first 0–3 years at the company.
* Senior roles (Directors, Managers) have relatively low attrition.

These insights feed into the recommendations documented in docs/Final Project Report.pdf.

---

## 🧾 BA-Style Report
The file "docs/Final Project Report.pdf" summarizes the project like a Business Analyst would:
* Problem statement
* Methods (how attrition rate was calculated, what segments were analyzed)
* Key findings
* Actionable recommendations, such as:
    - Improving onboarding and early-tenure experience (0–3 years)
    - Targeted retention for Sales & specific high-risk roles
    - Monitoring demographic patterns (Gender, Marital Status) using slicers

---

## 🛠️ Tools & Skills Used
* Excel
    - PivotTables
    - PivotCharts
    - Slicers & KPIs
    - Conditional formatting
* SQL / MySQL
    - GROUP BY, CASE WHEN, aggregate functions
    - Calculated attrition metrics by segment
* Git & GitHub
    - Version control for analysis assets
* Business Analysis
    - Framing a problem statement  
    - Translating data insights into recommendations

---

## ✍️ Author

Kishore kumar

Business / Data Analyst – Python, SQL, Tableau, Excel
