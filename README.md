# 🌐 Global Sales & Finance Performance Analysis

> An analytical framework analyzing global performance data for AtliQ Hardwares to uncover key trends in profitability and market growth.

[![Status](https://img.shields.io/badge/status-complete-brightgreen)]()
[![Type](https://img.shields.io/badge/type-reporting-blue)]()
[![Industry](https://img.shields.io/badge/industry-electronics-informational)]()
[![Tool](https://img.shields.io/badge/tool-Excel%20%2F%20Power%20Query-orange)]()

## 📖 Project Background & Overview
AtliQ Hardwares is a global consumer electronics company providing high-quality hardware products worldwide. To maintain its competitive edge in a rapidly evolving market, the company requires a sophisticated analytical framework to monitor performance across various dimensions including customers, markets, and fiscal cycles.

This project thoroughly analyzes and synthesizes over **1 million rows of data** to uncover critical insights that improve commercial success. By moving beyond simple data processing, this analysis provides stakeholders with a clear view of profitability, regional target attainment, and customer growth trends from 2019 to 2021.

**Key Objectives:**
*   **Sales Trend Analysis:** Evaluate historical performance to identify peak periods and growth patterns.
*   **Market Comparisons:** Benchmark regional performance against set targets to identify underperforming sectors.
*   **Customer Performance:** Identify high-growth and high-value customer segments.
*   **Profitability Assessment:** Track P&L metrics (Net Sales, Gross Margin) across fiscal years.

---

## 🗂️ Data Structure Overview
The analysis is built upon a **Star-Schema** architecture, ensuring efficient data relationships between Fact and Dimension tables. The dataset contains information widely applicable across industries, including dates, customer demographics (region, country, currency), and product categories.

<img width="1708" height="934" alt="ERD" src="https://github.com/user-attachments/assets/207fbd77-b0c6-454a-a78a-be8503d0d1ad" />

---

## 💡 Executive Summary
Despite a massive **204.48% Year-over-Year (YoY) growth** in 2021, reaching **$598.88M in Net Sales**, AtliQ Hardwares **missed its global target by $54.94M (-8.4%)**. While **India** remains the dominant revenue driver ($161.26M), **New Zealand** emerged as the most efficient market with a record **48.23% Gross Margin**. Sales exhibit strong seasonality, consistently peaking in **December**.

---

## 📎 Analysis Reports
*   [Customer Performance Report](Reports/Customer_Performance_Report.pdf)
*   [Market Performance vs Target](Reports/Market_Performance_vs_Target.pdf)
*   [P&L Statement by Fiscal Year](Reports/P&L_Statement_Fiscal_Year.pdf)
*   [P&L Statement by Market](Reports/P&L_Statement_by_Market.pdf)
*   [P&L Statement by Month](Reports/P&L_Statement_by_Month.pdf)

---

## 📊 Key Insights

### 1. Market & Target Performance
*   **Regional Variance:** While the overall market missed targets, **Japan, Portugal, India** stood out as a top 3 and **Poland, Canada, Spain** stood out to be bottom 3 performers in terms of meeting their sales targets.
*   **Primary Revenue Driver:** **India** continues to be the most critical market, generating nearly 27% of total 2021 Net Sales ($161.26M).

### 2. Customer Growth & Profitability
*   **Top Customer:** **Amazon** secured its position as the top customer in 2021 with **$82.09M** in sales.
*   **Explosive Growth:** **Nova** demonstrated the highest scalability, with a staggering **2564.9% growth** between 2020 and 2021.
*   **Margin Health:** The company maintained a healthy Gross Margin of **$218.16M** in 2021, despite a minor 2.27% dip in margin percentage compared to the previous year.

### 3. Seasonality Trends
*   **Peak Period:** **December** remains the strongest month for the business, hitting a high of **$78.06M** in Net Sales for 2021.
*   **Recovery Metrics:** March 2021 showed a massive **1981.59% recovery** compared to the same month in the prior year, indicating a strong rebound from previous lows.

---

## 🎯 Recommendations
*   **Target Calibration:** Investigate the specific factors leading to the **$54.94M target miss** in underperforming markets and apply the "New Zealand Model" (high-margin focus) to these regions.
*   **Inventory Optimization:** Align supply chain and marketing efforts with the **December peak** to ensure zero stock-outs during the highest-revenue month.
*   **Customer Retention:** Develop exclusive partnership programs for high-growth customers like **Nova** to sustain their current momentum and scale.

---

## ⚠️ Caveats & Assumptions
*   **Data Scope:** The analysis is based on historical data from 2019 to 2021; current market conditions may vary.
*   **Data Integrity:** Assumes accuracy in the provided 1M+ rows of source data regarding currency conversions and regional data points.

---

## 🛠 Technical Appendix
Technical skills demonstrated: Power Query (ETL), Power Pivot (Data Modeling), DAX (Measures).
* Data Extraction & ETL: Cleaned and transformed 1M+ rows of data using Power Query.
* Data Modeling: Established a Star-Schema with Fact and Dimension tables in Power Pivot.
* DAX (Data Analysis Expressions): Created 10+ calculated measures for Net Sales, COGS, Gross Margin %, and Year-over-Year (YoY) growth, etc.
  
