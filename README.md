# Excel_datascience_job_analysis
Data science job market analysis using Excel(google sheets)
# 📊 Data Science Job Market Analysis

An end-to-end exploratory data analysis and interactive dashboard built in **Google Sheets / Microsoft Excel** to uncover hiring trends, salary distributions, and top-performing roles in the data industry.

🔗 **[View Live Interactive Google Sheet](https://docs.google.com/spreadsheets/d/1VW4Yw5I6xGtKEm4pkQ4vg-PXi_mELhSQ8GxJ7tzBTc0/edit?usp=sharing)**  

---

## 🖥️ Interactive Dashboard
![Dashboard Overview](images/dashboard.png)

---

## 🔍 Key Findings & Insights
* **Top In-Demand Roles:** **[Most Popular Role, e.g., Data Analyst / Data Scientist]** accounted for the largest share of job postings at **[X]%**.
* **Highest Paying Roles:** **Senior data scientists** commanded the highest average annual salary at **$₹15,190,000**.
* **Hiring Seasonality:** Job postings peaked from **JUNE -SEPTEMBER** 
---

## 📈 Visual Breakdown

### 1. Job Role Trends (`JOB TRENDS`)
![Job Trends](images/job_trends.png)
* Compares total posting volume across standardized job categories (`Data Analyst`, `Data Engineer`, `Data Scientist`, `Senior Data Engineer`, `Machine Learning Engineer`).

### 2. Compensation by Role (`AVERAGE SALARY`)
![Average Salary](images/average_salary.png)
* Evaluates average salary benchmarks across different seniority levels and technical specializations.

### 3. Monthly Hiring Volume (`MONTHLY JOB TREND`)
![Monthly Job Trend](images/monthly_job_trend.png)
* Tracks month-over-month shifts in job availability to highlight peak hiring windows.

---

## 🛠️ Methodology & Workbook Structure
This project follows a structured data analytics workflow across multiple tabs inside **`Excel_JobAnalysis.xlsx`**:

1. **Data Cleaning & Standardization (`Original` → `Data`):**
   * Preserved raw records in `Original` and standardized messy job titles into clean categories (`job_title_short`), locations (`job_location`), and recruitment sources.
   * Applied data validation (`data vali`) and lookup/categorization tabs (`type`, `salary`, `country`) to ensure consistent filtering.
2. **Data Aggregation (`Pivot Table 4` & Analysis Tabs):**
   * Built dynamic Pivot Tables to summarize job counts, average salaries, and monthly trends.
3. **Visualization & Reporting (`Dashboard` & `Final`):**
   * Combined KPIs, dynamic charts, and interactive slicers into a single executive dashboard.

---

## 📁 Repository Contents
* `Excel_JobAnalysis.xlsx` — Complete multi-tab workbook with raw data, pivot tables, and interactive dashboard.
* `images/` — High-resolution exports of the dashboard and individual trend charts.
* `README.md` — Project documentation and key analytical takeaways.
