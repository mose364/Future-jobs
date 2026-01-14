# DATA JOB ANALYSIS WITH POWER BI

![Dashbord](/dashboars1.0.png)
## Introduction

This dashboard was created to support job seekers, job switchers, and professionals transitioning into new roles by providing data-driven insights into the evolving data and technology job market. It enables users to better understand salary patterns, in-demand skills, work-mode preferences, and how company characteristics influence compensation, helping them make more informed career decisions.

### About the Dataset

#### Future Jobs & Skills Demand 2025 (Synthetic Dataset)

The analysis is based on a synthetic dataset containing 10,000 job postings across high-growth and emerging industries, including:

* Artificial Intelligence

* Blockchain

* Green Technology

* Quantum Computing

Each job posting includes key attributes such as *job title*, *industry*, *location*, *salary* (USD), *required skills*, *remote work option*, *company size* and *posting date*.

#### Purpose of the Dashboard

##### The dashboard is designed to answer the following key questions:

* **Salary analysis by industry**

* **Trends in skills demand over time***

* **Comparison between remote and onsite job opportunities**

* **Impact of company size on salary levels**
## Skills Showcased

### Data Transformation & ETL (Power Query)
Performed data cleaning, transformation, and enrichment using Power Query, including handling date keys, standardizing fields, and preparing dimension and fact tables for analysis.

### Data Modeling
![star schema model](/ERD.png)
Designed a scalable star schema with fact and dimension tables, including a many-to-many relationship implemented through a bridge table to accurately analyze job skills demand.

### DAX (Explicit Measures)
Created explicit DAX measures for key metrics such as job counts, median and average salary, skills per job, and time-based analysis, ensuring accurate aggregations and meaningful insights.

### Analytical Dashboard Development
Built an interactive Power BI dashboard with slicers, KPIs, and dynamic visuals to support salary analysis, skills trends, remote work comparison, and company size impact.
## Key Findings
 ### Salary levels are relatively consistent across industries

* Median salaries across Artificial Intelligence, Blockchain, Quantum Computing, and Green Technology show only marginal differences. This suggests that compensation in emerging tech roles is driven more by role specialization and skills than by industry alone.

* **Insight**: Job seekers should focus on acquiring high-value skills rather than targeting a single industry for higher pay.

### Company size has minimal impact on median salary

* Median salaries across small, medium, and large companies are very similar, with only slight variations.

**Insight**: Higher pay is not guaranteed by company size; professionals can find competitive salaries across startups, mid-sized firms, and large enterprises.

### Remote work is slightly more prevalent than onsite work

* Remote roles account for just over half of the job postings, indicating a strong and sustained demand for remote work options in future-oriented tech roles.

**Insight**: Job seekers have meaningful flexibility in choosing between remote and onsite opportunities, with remote work remaining a standard option rather than an exception.

### Skill demand is concentrated around specialized and technical competencies

**The most in-demand skills include**:

- Climate Data Analysis

- Energy Modeling

- Quantum Algorithms

- TensorFlow

- Python

- Blockchain-related technologies (Ethereum, Solidity)

**Insight**: Employers are prioritizing advanced technical and domain-specific skills, especially those aligned with AI, sustainability, and emerging technologies.

### Job postings show seasonal variation throughout the year

* The monthly trend indicates fluctuations in job demand, with noticeable increases toward later months of the year.

**Insight**: Hiring activity is not evenly distributed across the year, suggesting that timing job searches strategically could improve opportunities.



## Summary Insight

Overall, the dashboard highlights that skills specialization and role focus play a greater role in salary outcomes than industry or company size, while remote work continues to be a strong feature of the future job market.