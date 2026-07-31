# HR Employee Attrition Analysis Dashboard | Power BI

## 📊 Overview
An interactive 3-page Power BI dashboard analyzing employee attrition patterns using the IBM HR Employee Attrition dataset (1,470 employees, 35 attributes). The project identifies key drivers behind employee turnover and translates data into actionable HR insights.

## 🎯 Objective
To analyze workforce data and uncover the underlying factors contributing to employee attrition — helping HR teams move from reporting numbers to understanding root causes and taking preventive action.

## 🗂️ Dataset
- **Source:** IBM HR Analytics Employee Attrition Dataset
- **Size:** 1,470 records, 35 columns
- **Attributes:** Demographics, job role, department, income, satisfaction scores, tenure, overtime, business travel, and more

## 🛠️ Tools Used
- Power BI Desktop
- Power Query (data cleaning & transformation)
- DAX (calculated measures)

## 📄 Dashboard Pages

### 1. Overview
High-level KPIs and departmental summary — Total Employees, Attrition Count, Attrition Rate, Avg Monthly Income, Avg Years at Company, with breakdowns by department and age group.

### 2. Attrition 
Deep dive into the strongest predictors of attrition — OverTime, JobRole, BusinessTravel, and NumCompaniesWorked — including a decomposition tree for multi-level drill-down analysis (Department → OverTime → BusinessTravel).

### 3. Worklife
Demographic and workplace context — age distribution, tenure, education field, gender split by department, and satisfaction/training metrics.

## 🔑 Key Insights
- Employees working overtime leave at **3x the rate** of those who don't (30.5% vs 10.4%) — the strongest single attrition driver
- **Sales Representatives** have the highest attrition by role (~40%), despite pay being comparable across departments
- Frequent travelers churn at **3x the rate** of non-travelers (24.9% vs 8.0%)
- The **25-34 age group** drives the largest share of attrition — more than double any other age band, pointing to an early-career retention gap
- Pay alone doesn't explain the pattern — role and workload appear to be bigger factors



## 📌 Skills Demonstrated
- Data cleaning and transformation in Power Query
- DAX measure creation (CALCULATE, DIVIDE, filtered aggregations)
- Data segmentation using calculated groups (Age Group, Income Band)
- Decomposition tree for root-cause analysis
- Dashboard storytelling across multiple pages
- Translating data findings into business-relevant HR recommendations

