# AI Job Market Intelligence (Power BI Project)

An interactive Business Intelligence and Data Analytics dashboard built in **Microsoft Power BI** to analyze global AI employment trends, salary distributions, required technical skills, industry demand, and remote-work opportunities across 15,000 job postings.

---

## 📋 Project Overview

The rapid adoption of Artificial Intelligence has reshaped hiring demands across diverse sectors. This project transforms raw, unstructured AI job-posting records into actionable insights using Power Query ETL pipelines, Star-Schema dimensional modelling, dynamic DAX calculations, and interactive Power BI visualizations.

### Key Objectives
1. Analyze salary trends across different AI job roles and company sizes.
2. Identify industries with the highest AI-related hiring demand.
3. Examine educational qualifications and professional experience requirements.
4. Measure the distribution of remote, hybrid, and on-site work models.
5. Explore correlations between salary, years of experience, and employee benefits.
6. Provide an interactive self-service BI dashboard for job seekers, recruiters, and market analysts.

---

## 📊 Dataset Description

* **Source Format:** CSV (`AI Job Postings Dataset`)
* **Total Records:** 15,000 job postings
* **Original Columns:** 19 attributes
* **Industries Covered:** 15 sectors
* **Geographic Coverage:** 20 company locations

### Key Attributes
* **Role & Compensation:** `Job Title`, `Salary (USD)`, `Benefits Score`, `Employment Type`
* **Organization:** `Company Name`, `Company Size`, `Industry`, `Company Location`
* **Candidate Profile:** `Experience Level`, `Years of Experience`, `Education Required`, `Required Skills`
* **Work Mode & Metadata:** `Remote Ratio`, `Posting Date`, `Job ID`

---

## 🛠️ Data Engineering & Architecture

### 1. Data Preprocessing (Power Query Editor)
Data cleaning and standardization were performed in Power Query prior to loading:
* **Promoted Headers:** Assigned first row as proper column headers.
* **Changed Type:** Standardized numeric, currency, text, and date data types.
* **Trim & Clean:** Removed leading/trailing whitespace and non-printable characters.
* **Column Quality Audit:** Verified valid, empty, and error distributions across all fields.
* **Duplicate Validation:** Ensured uniqueness across `Job ID` records.

### 2. Dimensional Data Modelling (Star Schema)
The dataset was structured into a Star Schema with one central fact table and three dimension tables connected via **One-to-Many (`1:*`)** relationships:
* **`Fact_Job_Postings`**: Core transactional job-posting records, salaries, experience metrics, and foreign keys.
* **`Dim_Date`**: Calendar attributes (`Posting Date`, `Year`, `Quarter`, `Month`).
* **`Dim_Location`**: Company geographic location attributes.
* **`Dim_Industry`**: Industry sector classifications.

### 3. DAX Measures
Dynamic calculations created using Data Analysis Expressions (DAX):

```dax
Total Job Postings = COUNTROWS(Fact_Job_Postings)

Average Salary = AVERAGE(Fact_Job_Postings[salary_usd])

Maximum Salary = MAX(Fact_Job_Postings[salary_usd])

Minimum Salary = MIN(Fact_Job_Postings[salary_usd])

Companies Hiring = DISTINCTCOUNT(Fact_Job_Postings[company_name])

Average Experience = AVERAGE(Fact_Job_Postings[years_experience])

Remote Jobs = CALCULATE(COUNTROWS(Fact_Job_Postings), Fact_Job_Postings[remote_ratio] = 100)

Remote Job Percentage = DIVIDE([Remote Jobs], [Total Job Postings], 0)

Average Benefits Score = AVERAGE(Fact_Job_Postings[benefits_score])

Average Description Length = AVERAGE(Fact_Job_Postings[job_description_length])
```

---

## 📈 Dashboard Pages

### Page 1: AI Job Market Overview
* **KPI Cards:** Total Postings (`15K`), Average Salary (`$115.35K`), Companies Hiring (`16`), Remote Job Percentage (`~33%`), Maximum Salary (`$399K`).
* **Visuals:** Jobs by Title (Top Roles), Average Salary by Company Size, Total Salary Trend by Month, Jobs by Company Location.
* **Slicers:** Experience Level, Remote Ratio, Industry, Job Title, Company Location.

### Page 2: Workforce & Job Posting Analysis
* **KPI Cards:** Average Experience (`6.25 Years`), Average Job Description Length.
* **Visuals:** Jobs by Education Level, Jobs by Years of Experience, Salary vs. Benefits Score, Salary vs. Experience, Remote Jobs by Industry.
* **Slicers:** Remote Ratio, Company Size, Employment Type.

---

## 🔍 Key Findings & Insights

* **Compensation:** The average AI salary is **~$115.35K** (peaking at **$399K**), scaling steadily with years of experience—especially in Technology and Finance.
* **Qualifications:** A **Bachelor's degree** is the most common baseline requirement, with an average experience threshold of **~6.25 years** (10+ years for senior roles).
* **Top Hiring Sectors:** **Retail** and **Technology** lead hiring volume, followed closely by Media, Consulting, and Finance.
* **In-Demand Skills:** Core technical requirements center on **Python, SQL, AWS, Deep Learning, TensorFlow, MLOps, Kubernetes, and NLP**.
* **Remote Flexibility:** Roughly **33%** of roles are fully remote, with hybrid models distributed across multiple industries.

---

## 🚀 Future Scope

* Connect live APIs from recruitment platforms for real-time job market tracking.
* Build machine learning regression models to predict AI salaries based on skill combinations.
* Perform NLP text-mining on job descriptions to uncover emerging sub-skills.
* Expand multi-country cost-of-living adjusted salary benchmarking.

---

## 👤 Author

* **Name:** [Your Name]
* **Course:** M.Sc. Data Science
* **Institution:** [College Name]
* **Tools Used:** Microsoft Power BI Desktop, Power Query, DAX