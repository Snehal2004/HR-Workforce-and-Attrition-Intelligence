# HR Workforce & Attrition Intelligence

An end-to-end HR Analytics project using **MySQL and Microsoft Power BI** to analyse workforce distribution, employee attrition, early-tenure exits, and department-level retention patterns.

## Project Overview

Human Resource teams need reliable insights into workforce composition and employee exits to make informed workforce planning and retention decisions.

This project transforms raw HR data into meaningful business insights through SQL-based data preparation and an interactive two-page Power BI dashboard.

The project focuses on understanding workforce structure, identifying attrition patterns, highlighting potential retention risk areas, and providing data-driven recommendations for further HR investigation.

## Business Objectives

- Analyse overall workforce composition and employment status.
- Understand employee distribution across departments, regions, job families, and job levels.
- Measure employee termination patterns.
- Identify departments with relatively high termination shares.
- Analyse early-tenure employee exits.
- Monitor monthly exit pressure relative to opening headcount.
- Translate analytical findings into actionable HR investigation priorities.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| MySQL Workbench | Data preparation, validation, SQL analysis and views |
| Microsoft Power BI | Interactive dashboard development and visual analytics |
| SQL | Joins, aggregations, filtering, calculations and business analysis |
| DAX | Measures, KPIs and time-based calculations |
| Power BI Bookmarks | Interactive navigation between analytical views |

## Dataset Overview

The project uses five interconnected HR datasets.

| Dataset | Records | Description |
|---|---:|---|
| Employees | 6,000 | Employee master information |
| Employment Records | 6,000 | Employment status, department, role, salary and tenure |
| Departments | 12 | Department information |
| Job Roles | 48 | Job role and salary-band information |
| Performance Reviews | 9,147 | Employee performance review records |
| **Total** | **21,207** | **Across five datasets** |

The dataset contains 29 columns across the five source tables.

## Project Workflow

### 1. Data Preparation & SQL Analysis

Used MySQL Workbench to:

- Import five CSV datasets into the `hr_analytics` database.
- Create primary keys and foreign key relationships.
- Convert date fields into appropriate DATE data types.
- Handle empty employment end dates and termination-type values using SQL NULL.
- Validate employee records, employment status, salary bands and relationships.
- Perform department-wise, tenure-wise and termination-type analysis.
- Create reusable SQL views for analytical reporting.

### SQL Views Created

1. `vw_employee_workforce`
2. `vw_employee_performance`
3. `vw_employee_attrition`
4. `vw_employee_hiring`
5. `vw_department_analysis`

### 2. Power BI Data Modelling

Connected the HR datasets to Power BI and established relationships between employee, employment, department, job-role and performance-review tables.

Created a dedicated Date Table for time-based analysis.

Developed DAX measures for:

- Total Employees
- Active Employees
- Terminated Employees
- Terminated Share
- Department Employee Count
- Average Employee Salary
- Salary Band Midpoint
- Total Terminations
- Voluntary Exit Share
- Early Exit Share
- Department Termination Share
- Monthly Terminations
- Opening Headcount
- Monthly Exit Share

### 3. Dashboard Development

Developed a two-page interactive Power BI dashboard.

## Dashboard Pages

### Page 1 — Workforce Overview

**Objective:** Understand the organisation's workforce structure and composition.

Key analysis:

- Total Employees
- Active Employees
- Terminated Employees
- Overall Terminated Share
- Department-wise workforce distribution
- Regional workforce composition
- Workforce distribution by job level
- Salary analysis across job families and job levels
- Salary-band alignment

**Business Value:** Helps HR understand workforce distribution, employment status and salary positioning across different organisational segments.

### Page 2 — Attrition Intelligence

**Objective:** Identify employee exit patterns and potential workforce retention risk areas.

Key analysis:

- Total Terminations
- Voluntary Exit Share
- Early Exit Share
- December 2025 Monthly Exit Ratio
- Monthly Exit Pressure Trend
- Department Retention Risk
- Early-Tenure Exit Hotspots
- Department-wise and Termination-Type Diagnostic Matrix
- HR Action Priorities

**Interactive Features:**
- Department and workforce slicers
- Power BI bookmark navigation
- Interactive visual tooltips
- Conditional formatting
- Department-level comparisons
- Overall termination-share benchmark

## Key Business Findings

### Workforce Insights

- Total employees: **6,000**
- Active employees: **4,975**
- Terminated employees: **1,025**
- Overall terminated share: **17.08%**
- North America and EMEA together represent 75% of the workforce.
- All 6,000 salary records fall within their respective job-role salary bands.

### Attrition Insights

- **67.22%** of terminations were voluntary (689 employees).
- **60.98%** of all terminations occurred within the first 12 completed months (625 employees).
- **92.20%** of terminations occurred within the first two completed years (945 employees).
- Sales and Customer Success recorded the highest department termination share at **18.80%** each.
- Legal & Compliance recorded the lowest department termination share at **14.80%**.
- Monthly exit ratio increased from **0.80% in January 2025** to **2.09% in December 2025**.

### Early Attrition Hotspots

- Design recorded the highest early-exit share at **67.82%**.
- Product followed at **66.25%**.
- Data & Analytics recorded **63.95%**.
- Early-exit shares were similar across voluntary, involuntary and retirement terminations.

## Business Recommendations

Based on the observed patterns, the following areas are recommended for further HR investigation:

1. Review onboarding and first-year employee support.
2. Investigate retention patterns in Design, Product, Sales and Customer Success.
3. Examine exit interview feedback to understand voluntary departure reasons.
4. Monitor monthly exit ratios alongside opening headcount.
5. Track early-tenure exits to evaluate whether retention initiatives are improving outcomes.

These are investigation priorities, not proven causes of employee attrition.

## Important Analytical Definitions

- **Overall Terminated Share:** Terminated employees divided by total employees.
- **Early Exit:** An employee termination occurring within the first 12 completed months of employment.
- **Department Termination Share:** Department terminations divided by the department's total workforce.
- **Monthly Exit Ratio:** Monthly terminations divided by opening headcount for that month.
- **Early Exit Share:** Early terminations divided by all terminations within the selected analytical group.

## Project Limitations

- Exit interview feedback and employee engagement survey data are not available, so exact reasons for employee departures cannot be established.
- Monthly exit ratios should not be interpreted as annual attrition rates.
- Hiring data for 2025 is partial and ends on September 30, 2025.
- Performance review records are included in the data model, but the current two-page dashboard focuses on workforce and attrition analysis.
- The findings describe observed patterns and do not establish causation.

## Project Outcome

This project demonstrates an end-to-end data analytics workflow, from relational data preparation and SQL validation to DAX calculations, Power BI data modelling and interactive dashboard development.

It demonstrates how HR data can be converted into business-focused insights to support workforce planning and employee retention investigations.

## Skills Demonstrated

- SQL Data Analysis
- Data Cleaning and Validation
- Relational Database Design
- SQL Views and Joins
- Data Modelling
- DAX Measures
- Power BI Dashboard Development
- KPI Development
- Business Intelligence
- Data Storytelling
- Analytical Problem Solving

---

**Project:** HR Workforce & Attrition Intelligence  
**Tools:** MySQL Workbench | Microsoft Power BI  
**Category:** Human Resources Analytics | Data Analytics
