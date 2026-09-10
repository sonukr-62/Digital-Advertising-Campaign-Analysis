# 📊 Digital Advertising Campaign Performance Analysis and Optimization

> A data-driven digital advertising analytics project for analyzing campaign performance, advertising spend, conversions, audience behavior, creative effectiveness, platform performance, and return on advertising investment using Python, Excel, and Power BI.

---

## 👥 Team Members

| Sl. No. | Name |
|---|---|
| 1 | **Sonu Kumar** |
| 2 | **Pranav Kumar** |
| 3 | **Sujal Kumar** |
| 4 | **Karan Raj** |

---

## 🎓 Academic Information

**Programme:** M.Sc. Data Science  
**Project Type:** Group Project  
**Domain:** Data Analytics / Digital Marketing Analytics / Business Intelligence

---

# 📌 Project Overview

**Digital Advertising Campaign Performance Analysis and Optimization** is a data analytics project focused on understanding the performance of digital advertising campaigns across different platforms, campaign objectives, audiences, creative formats, devices, and time periods.

Digital advertising generates a large amount of data related to impressions, clicks, conversions, advertising expenditure, revenue, audience characteristics, creative attributes, and engagement.

However, raw advertising data alone does not provide sufficient information for effective decision-making. Businesses need to understand which campaigns are performing well, where advertising money is being spent inefficiently, which platforms generate better returns, which audiences are more responsive, and how campaigns can be optimized.

This project aims to transform raw advertising campaign data into meaningful:

- Key Performance Indicators (KPIs)
- Data visualizations
- Campaign performance analysis
- Interactive dashboards
- Business insights
- Campaign optimization recommendations

The project will follow a complete data analytics workflow:

```text
Raw Dataset
     ↓
Data Understanding
     ↓
Data Cleaning & Preprocessing
     ↓
Exploratory Data Analysis
     ↓
KPI Calculation
     ↓
Campaign Performance Analysis
     ↓
Excel Analysis
     ↓
Power BI Dashboard
     ↓
Business Insights
     ↓
Campaign Optimization Recommendations
🎯 Project Objectives

The main objectives of this project are:

Analyze the overall performance of digital advertising campaigns.
Measure advertising expenditure and revenue generation.
Compare different advertising platforms.
Identify high-performing and underperforming campaigns.
Analyze impressions, clicks, and conversions.
Calculate important digital marketing KPIs.
Analyze advertising cost efficiency.
Compare different campaign objectives.
Understand audience and demographic performance.
Analyze creative format and creative characteristics.
Evaluate retargeting campaign performance.
Identify time-based performance trends.
Develop an interactive Power BI dashboard.
Generate data-driven business insights.
Provide recommendations for improving advertising campaign performance.
❓ Problem Statement

Organizations conduct advertising campaigns across multiple digital platforms while targeting different audience groups using different objectives, creative formats, and strategies.

As the number of campaigns increases, manually evaluating campaign performance becomes difficult.

Marketing teams may not easily determine:

Which platform generates the highest return?
Which campaigns generate the most revenue?
Which campaigns generate the most conversions?
Where is advertising expenditure being used inefficiently?
Which campaigns have high acquisition costs?
Which audience segments respond better to advertisements?
Which creative formats perform better?
Does retargeting improve campaign performance?
Which days or hours provide better campaign results?
Which campaigns should be continued, optimized, or potentially stopped?

Therefore, this project aims to develop a structured data analytics solution that converts advertising campaign data into measurable KPIs, visualizations, dashboards, business insights, and optimization recommendations.

📂 Dataset

The project will use the Digital Advertising Campaign Performance Dataset available on Kaggle.

The dataset contains approximately 10,000 digital advertising campaigns with multiple variables covering campaign performance, audience characteristics, creative attributes, platforms, spending, revenue, engagement, and time.

Major Dataset Categories
Campaign Information
Campaign ID
Campaign objective
Platform
Industry vertical
Performance Information
Impressions
Clicks
Conversions
Advertising spend
Revenue
Audience Information
Target audience age
Target audience gender
Income bracket
Audience interest category
Purchase intent score
Retargeting flag
Creative Information
Creative format
Creative size
Ad copy length
Call-to-action availability
Creative emotion
Creative age
Time Information
Start date
Quarter
Day of week
Hour of day
Campaign day
Quality and Engagement
Quality score
Actual CPC
Bounce rate
Average session duration
Pages per session
Derived Performance Metrics

The dataset also includes or supports calculation of:

CTR
CPC
Conversion Rate
CPA
ROAS
Profit

Important: The dataset contains a conversions field and does not contain a separate leads field. Therefore, this project will not incorrectly rename conversions as leads. Any lead-generation analysis will clearly define how conversions are being interpreted.

📈 Key Performance Indicators

The project will calculate and analyze the following KPIs.

1. Click-Through Rate (CTR)

CTR measures the percentage of impressions that resulted in clicks.

CTR = (Clicks / Impressions) × 100
2. Cost Per Click (CPC)

CPC measures the average advertising cost for each click.

CPC = Advertising Spend / Clicks
3. Conversion Rate

Conversion Rate measures the percentage of clicks that resulted in conversions.

Conversion Rate = (Conversions / Clicks) × 100
4. Cost Per Acquisition (CPA)

CPA measures the average advertising cost required to generate one conversion.

CPA = Advertising Spend / Conversions
5. Return on Advertising Spend (ROAS)

ROAS measures the revenue generated for every unit of advertising expenditure.

ROAS = Revenue / Advertising Spend
6. Profit

Profit measures the difference between revenue and advertising expenditure.

Profit = Revenue - Advertising Spend
🛠️ Technologies and Tools
🐍 Python

Python will be used as the primary programming language for data processing and analysis.

Libraries
Pandas – Data loading, cleaning, transformation, and analysis
NumPy – Numerical calculations
Matplotlib – Data visualization
Seaborn – Statistical visualization
Scikit-learn – Optional analytical/modeling extensions
📊 Microsoft Excel

Excel will be used for:

Data exploration
Data validation
KPI calculations
Pivot tables
Conditional formatting
Summary tables
Charts
Campaign comparison
📈 Power BI

Power BI will be used to develop an interactive business intelligence dashboard.

The dashboard will allow campaign performance to be analyzed using filters such as:

Platform
Campaign objective
Industry
Audience
Gender
Age
Device
Creative format
Retargeting
Time period
🐙 GitHub

GitHub will be used for:

Version control
Weekly project submissions
Team collaboration
Code management
Documentation
Project progress tracking
🔬 Project Methodology
Phase 1 – Project Orientation & Team Formation

The team will understand the digital advertising domain and establish the initial project direction.

Activities
Understand the digital advertising problem.
Discuss the real-world use case.
Define project objectives.
Define initial scope.
Identify team responsibilities.
Select tools and technologies.
Create the GitHub repository.
Understand the project development lifecycle.
Phase 2 – Requirement Exploration

The project requirements will be explored from both business and analytical perspectives.

Activities
Identify stakeholders.
Identify business questions.
Identify important campaign metrics.
Define project assumptions.
Define scope boundaries.
Identify required dataset fields.
Determine dashboard requirements.
Phase 3 – Requirement Analysis

The identified requirements will be converted into structured analytical features.

Activities
Define functional requirements.
Define non-functional requirements.
Define KPIs.
Define analytical features.
Define dashboard requirements.
Prioritize project features.
Define the Minimum Viable Product (MVP).
Phase 4 – System Design

A high-level architecture will be designed for the complete analytics workflow.

Proposed Architecture
                 ┌─────────────────────────┐
                 │   Advertising Dataset   │
                 └────────────┬────────────┘
                              │
                              ▼
                 ┌─────────────────────────┐
                 │ Data Cleaning &         │
                 │ Preprocessing           │
                 └────────────┬────────────┘
                              │
                              ▼
                 ┌─────────────────────────┐
                 │ Exploratory Data        │
                 │ Analysis                │
                 └────────────┬────────────┘
                              │
                              ▼
                 ┌─────────────────────────┐
                 │ KPI Calculation &       │
                 │ Performance Analysis    │
                 └────────────┬────────────┘
                              │
                 ┌────────────┴────────────┐
                 ▼                         ▼
        ┌─────────────────┐       ┌─────────────────┐
        │ Python Analysis │       │ Excel Analysis  │
        └────────┬────────┘       └────────┬────────┘
                 └────────────┬────────────┘
                              ▼
                 ┌─────────────────────────┐
                 │    Power BI Dashboard   │
                 └────────────┬────────────┘
                              ▼
                 ┌─────────────────────────┐
                 │ Business Insights &     │
                 │ Optimization             │
                 └─────────────────────────┘
🧹 Data Cleaning and Preprocessing

Before performing analysis, the dataset will be inspected and prepared.

The following activities will be performed:

Check missing values.
Check duplicate records.
Check duplicate campaign IDs.
Validate data types.
Convert date fields into appropriate date formats.
Check numerical values.
Check categorical values.
Identify potential outliers.
Validate logical relationships between variables.
Create calculated metrics where required.
Example Logical Checks
Clicks ≤ Impressions
Conversions ≤ Clicks
Advertising Spend ≥ 0
Revenue ≥ 0

The cleaned dataset will be stored separately from the original raw dataset.

🔎 Exploratory Data Analysis

Exploratory Data Analysis (EDA) will be performed to understand patterns, relationships, distributions, and differences in campaign performance.

Platform Analysis

We will analyze:

Spend by platform
Revenue by platform
Conversions by platform
CTR by platform
CPA by platform
ROAS by platform
Profit by platform
Campaign Analysis

We will identify:

Top campaigns by revenue
Top campaigns by conversions
Top campaigns by ROAS
High-spend campaigns
High-CPA campaigns
Underperforming campaigns
Campaign Objective Analysis

Campaigns will be compared across objectives such as:

Brand Awareness
Lead Generation
Conversions
App Installs
Engagement
Audience Analysis

We will analyze:

Age groups
Gender
Income bracket
Interest category
Purchase intent
Retargeting status
Creative Analysis

We will investigate:

Creative formats
Creative sizes
Ad copy length
Call-to-action usage
Creative emotion
Creative age
Time-Based Analysis

We will analyze:

Monthly trends
Quarterly trends
Day-of-week performance
Hour-of-day performance
Campaign duration/performance trends
🔁 Retargeting Analysis

The project will compare retargeting and non-retargeting campaigns.

Retargeting Campaigns
          VS
Non-Retargeting Campaigns

The comparison will use:

CTR
Conversion Rate
CPA
ROAS
Revenue
Profit

This will help determine whether retargeting campaigns demonstrate better performance within the available dataset.

📊 Excel Analysis

A structured Excel workbook will be developed.

Planned Sheets
1. Raw Data
2. Cleaned Data
3. KPI Analysis
4. Platform Analysis
5. Campaign Analysis
6. Audience Analysis
7. Creative Analysis
8. Pivot Tables
9. Charts
10. Summary

Excel will also be used to validate important calculations and provide an additional analytical view of the dataset.

📈 Power BI Dashboard

A professional interactive dashboard will be developed.

Dashboard 1 – Executive Overview

The dashboard will display:

Total Spend
Total Revenue
Total Conversions
Total Impressions
Total Clicks
CTR
Conversion Rate
CPA
ROAS
Profit
Dashboard 2 – Platform Performance

The dashboard will compare:

Google Ads
Facebook
Instagram
LinkedIn
TikTok
Twitter

Metrics will include:

Spend
Revenue
Conversions
CTR
CPA
ROAS
Profit
Dashboard 3 – Campaign Performance

This page will focus on:

Top-performing campaigns
Underperforming campaigns
Highest-revenue campaigns
Highest-conversion campaigns
High-spend/low-return campaigns
Campaign objective comparison
Dashboard 4 – Audience & Creative Analysis

This page will analyze:

Age
Gender
Income
Interest
Purchase intent
Device
Creative format
Creative emotion
CTA
Retargeting
Dashboard 5 – Time & Trend Analysis

This page will display:

Monthly spend
Monthly revenue
Monthly conversions
ROAS trend
Quarterly performance
Day-of-week performance
Hourly performance
🚦 Campaign Performance Classification

After calculating the required KPIs, campaigns may be categorized into:

🟢 High Performer
🟡 Average Performer
🔴 Underperformer

The classification will consider actual campaign performance using metrics such as:

ROAS
Conversion Rate
CPA
Profit

The final classification thresholds will be determined after examining the dataset rather than assuming arbitrary thresholds.

💡 Business Insights and Recommendations

The final project will convert analytical findings into practical recommendations.

The analysis will attempt to answer questions such as:

Which platforms provide better advertising returns?
Which campaigns generate the highest revenue?
Which campaigns generate the highest number of conversions?
Which platforms have higher acquisition costs?
Which campaign objectives perform better?
Which audience segments are more responsive?
Which creative formats perform better?
Does retargeting improve campaign performance?
Which time periods show better performance?
Which campaigns require optimization?
Where should advertising resources potentially be increased or reduced?

Recommendations will be based on the actual analytical results obtained from the dataset.

📅 Weekly Project Development Plan

The project will be developed and documented incrementally.

Week	Project Phase	Planned Work
01	Project Orientation & Team Formation	Understand project domain, objectives, team roles, tools, and project lifecycle
02	Requirement Exploration	Identify stakeholders, problems, assumptions, scope, and business requirements
03	Requirement Analysis	Define functional/non-functional requirements, KPIs, features, and MVP
04	System Design	Design high-level architecture, components, modules, and data flow
05	Technology Study & Project Setup	Study technology stack, configure environment, GitHub, dataset, and workflow
06	Detailed Solution Design	Design analytical workflow, data processing, KPI logic, and dashboard structure
07	Development Planning	Break project into tasks, assign responsibilities, define milestones and dependencies
08	Feature Development	Begin implementation of data loading, preprocessing, KPI analysis, and visualizations
09+	Data Analysis	Complete EDA, statistical analysis, campaign comparisons, and insights
10+	Dashboard Development	Build Excel analysis and Power BI dashboard
11+	Testing & Validation	Validate calculations, dashboard interactions, and analytical results
12+	Optimization & Documentation	Develop recommendations, finalize documentation, and prepare project report
Final	Project Submission	Complete project, dashboard, report, GitHub repository, and presentation
📁 Repository Structure

The repository will be organized as follows:

Digital-Advertising-Campaign-Analysis/
│
├── README.md
│
├── Week-01-Project-Orientation/
├── Week-02-Requirement-Exploration/
├── Week-03-Requirement-Analysis/
├── Week-04-System-Design/
├── Week-05-Technology-Study/
├── Week-06-Detailed-Solution-Design/
├── Week-07-Development-Planning/
├── Week-08-Feature-Development/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── Digital_Advertising_Campaign_Analysis.ipynb
│
├── python/
│   ├── data_cleaning.py
│   ├── eda.py
│   └── kpi_analysis.py
│
├── excel/
│   └── Digital_Advertising_Analysis.xlsx
│
├── powerbi/
│   └── Digital_Advertising_Dashboard.pbix
│
├── reports/
│
├── images/
│
└── requirements.txt
📌 Expected Deliverables

At project completion, the repository is expected to contain:

 Project requirements
 Problem statement
 System architecture
 Dataset documentation
 Cleaned dataset
 Python data analysis notebook
 Data cleaning scripts
 EDA visualizations
 KPI analysis
 Excel analytical workbook
 Power BI dashboard
 Business insights
 Campaign optimization recommendations
 Project report
 Presentation materials
 Weekly development records
📊 Expected Final Results

This section will be updated after completing the project with actual results obtained from the dataset.

KPI	Final Result
Total Advertising Spend	To be calculated
Total Revenue	To be calculated
Total Impressions	To be calculated
Total Clicks	To be calculated
Total Conversions	To be calculated
Overall CTR	To be calculated
Overall Conversion Rate	To be calculated
Overall CPA	To be calculated
Overall ROAS	To be calculated
Total Profit	To be calculated
🏆 Final Business Findings

This section will be updated after completing the analysis.

The final version of this README will document:

Best-performing advertising platform.
Best-performing campaign objective.
Best-performing audience segment.
Best-performing creative format.
Retargeting performance.
Best-performing time period.
Highest-performing campaigns.
Underperforming campaigns.
Major cost-efficiency findings.
Recommended campaign optimization strategy.
🚀 Future Scope

The project can be extended beyond descriptive and diagnostic analytics.

Possible future enhancements include:

Machine learning-based campaign performance prediction.
Conversion prediction.
Revenue prediction.
ROAS prediction.
Customer segmentation.
Campaign performance forecasting.
Anomaly detection.
Automated budget allocation.
Automated campaign recommendations.
Real-time marketing dashboards.
AI-powered marketing insights.
Predictive campaign optimization.
📚 Project Learning Outcomes

Through this project, the team expects to gain practical experience in:

Data cleaning
Data preprocessing
Exploratory Data Analysis
KPI development
Business analytics
Marketing analytics
Data visualization
Python programming
Pandas and NumPy
Excel analytics
Power BI
Dashboard development
Business intelligence
Git and GitHub
Team collaboration
Project documentation
Data-driven decision making
📌 Project Status

🚧 Status: In Development

This repository documents the complete development journey of the project from requirement analysis and system design to data analysis, dashboard development, business insights, and final optimization recommendations.

The repository will be updated weekly throughout the project lifecycle. Each weekly folder will contain the work completed during that stage, including documentation, diagrams, code, analysis, screenshots, and other relevant project evidence.

After completing the project, the planned sections of this README will be updated with the actual implementation, dashboard screenshots, calculated KPIs, analytical findings, business insights, and final recommendations.

👨‍💻 Team

Sonu Kumar · Pranav Kumar · Sujal Kumar · Karan Raj

🎓 Programme

M.Sc. Data Science

📊 Project Domain

Data Analytics | Digital Marketing Analytics | Business Intelligence

⭐ If you find this project useful, consider giving the repository a star.
