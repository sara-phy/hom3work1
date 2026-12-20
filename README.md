# 🛒 Online Retail Sales & Customer Segmentation Analysis

> **Turning raw transaction logs into clear revenue insights, regional market benchmarks, and actionable customer segments.**

This repository contains a Python-based data analysis project exploring online retail performance. By examining sales volume, geographic demand, seasonal revenue peaks, and customer loyalty tiers, this analysis helps retailers make smarter decisions around inventory, promotions, and customer retention.

---

## 1. Project Overview

### Online Retail Sales & Customer Segmentation Analysis

Online retail platforms generate thousands of transactions daily, but raw invoices rarely tell the full story. This project breaks down how customers shop across regions and seasons, highlighting which markets drive revenue and which customer groups create the highest long-term value.

### Core Focus Areas
- **Revenue & Volume Tracking** — Measuring overall sales health and average order value.
- **Geographic Performance** — Comparing top-performing countries and emerging markets.
- **Seasonality & Trends** — Identifying peak shopping months and revenue shifts.
- **Customer Segmentation** — Grouping buyers into VIP, Regular, Occasional, and At-Risk tiers.
- **Product Performance** — Monitoring top-selling items and return patterns.

---

## 2. Quick Links

| Resource | URL |
| :--- | :--- |
| **GitHub Repository** | https://github.com/sara-phy/hom3work1.git |
| **Interactive Dashboard** | https://www.mongodb.com |
| **Analysis Notebook** | https://notebook.google.com |
| **Slide Deck** | https://slidesgo.com | 

*Note: Remember to replace the placeholder links above before final submission.*

---

## 3. Navigation

1. [Project Overview](#1-project-overview)
2. [Quick Links](#2-quick-links)
3. [Navigation](#3-navigation)
4. [Business Context](#4-business-context)
5. [Data Dictionary & Prep](#5-data-dictionary--prep)
6. [Visualizations & Results](#6-visualizations--results)
7. [Tech Stack](#7-tech-stack)
8. [Getting Started](#8-getting-started)
9. [Methodology](#9-methodology)
10. [Project Status](#10-project-status)
11. [Author & Credits](#11-author--credits)

---

## 4. Business Context

### Background
In competitive e-commerce environments, intuition isn't enough. Retailers need reliable data to understand why revenue spikes during certain months, which regions deserve more marketing budget, and how to turn one-time shoppers into repeat customers.

### Problem Statement
Without structured analytics, retail teams struggle to answer key operational questions:
- Which countries or regions account for the majority of sales?
- How strongly does seasonality affect monthly order volume?
- Who are our most valuable customer segments?
- Which product lines drive steady growth versus frequent returns?

### Project Objectives
- [x] Clean and standardize raw online retail transaction records using Python and Pandas.
- [x] Calculate core KPIs including total revenue, order count, and average order value (AOV).
- [x] Benchmark revenue performance across international markets.
- [x] Map monthly sales trends to pinpoint peak retail seasons.
- [x] Build frequency- and spending-based customer segments.
- [x] Present findings through clean, presentation-ready charts.

### Guiding Questions
- **Sales Health:** What is the overall revenue and average transaction value across the dataset?
- **Regional Reach:** Which geographic markets lead in revenue, and where are the growth opportunities?
- **Loyalty & Segments:** What share of revenue comes from repeat/VIP buyers compared to occasional shoppers?
- **Timing:** Which months deliver peak order volume, and when should promotions launch?

---

## 5. Data Dictionary & Prep

### Dataset Snapshot

| Attribute | Details |
| :--- | :--- |
| **File Name** | `online_retail_sales.csv` |
| **Format** | CSV |
| **Granularity** | One row per invoice line item |
| **Domain** | Online Retail / Sales & Customer Analytics |
| **Source** | `[INSERT ACTUAL DATASET SOURCE]` |

### Key Columns

| Column | Description |
| :--- | :--- |
| `InvoiceNo` | Unique identifier for each order/invoice |
| `StockCode` | Unique product SKU |
| `Description` | Product name or short description |
| `Quantity` | Number of units purchased per line item |
| `InvoiceDate` | Timestamp of the transaction |
| `UnitPrice` | Price per individual unit |
| `CustomerID` | Unique identifier for each customer |
| `Country` | Customer's country |
| `TotalPrice` | Derived line-item revenue (`Quantity * UnitPrice`) |

### Data Cleaning Checklist
1. **Handle Missing Values:** Remove rows lacking essential identifiers (e.g., `CustomerID`).
2. **Deduplicate Records:** Identify and drop exact duplicate transaction entries.
3. **Standardize Types:** Parse `InvoiceDate` into datetime objects and cast numerical fields accurately.
4. **Filter Anomalies:** Exclude cancelled orders or negative quantities unless analyzing returns separately.
5. **Engineer Features:** Create `TotalPrice`, `OrderMonth`, `OrderYear`, and `CustomerSegment` columns.

---

## 6. Visualizations & Results

All generated charts are stored in the `images/` folder.

### 6.1 Sales Overview Dashboard
High-level snapshot of retail KPIs, including total revenue, total orders, active customers, and average order value.

![Sales Overview Dashboard](images/sales-overview-dashboard.jpeg)

### 6.2 Regional Sales Performance
Comparison of revenue and order volume across top-performing countries and markets.

![Regional Sales Performance](images/regional-sales-performance.jpeg)

### 6.3 Monthly Sales & Revenue Trends
Tracking sales momentum across the calendar year to highlight seasonal spikes.

![Monthly Sales Trends](images/monthly-sales-trends.jpeg)

### 6.4 Customer Segmentation Analysis
Breakdown of customer tiers based on purchasing frequency and total monetary contribution.

![Customer Segmentation Analysis](images/customer-segmentation-analysis.jpeg)

### Results Summary

| Metric | Result |
| :--- | :--- |
| **Total Customers** | `[INSERT VALUE]` |
| **Total Orders** | `[INSERT VALUE]` |
| **Total Revenue** | `[INSERT VALUE]` |
| **Average Order Value** | `[INSERT VALUE]` |
| **Top Market** | `[INSERT COUNTRY]` |

---

## 7. Tech Stack

- **Language:** Python
- **Environment:** Jupyter Notebook
- **Data Processing:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Version Control:** Git & GitHub

---

## 8. Getting Started

### 1. Clone the Repo
```bash
git clone [INSERT-REPOSITORY-URL]
cd online-retail-sales-analysis
```

### 2. Install Requirements
```bash
pip install -r requirements.txt
```

### 3. Project Structure
```text
online-retail-sales-analysis/
├── data/
│   └── online_retail_sales.csv
├── images/
│   ├── sales-overview-dashboard.png
│   ├── regional-sales-performance.png
│   ├── monthly-sales-trends.png
│   └── customer-segmentation-analysis.png
├── notebooks/
│   └── retail_sales_analysis.ipynb
├── README.md
└── requirements.txt
```

### 4. Launch the Notebook
```bash
jupyter notebook
```

---

## 9. Methodology

This analysis follows the **6-Step Data Analysis Lifecycle**:

1. **Ask** — Define core retail questions and business goals.
2. **Prepare** — Source and inspect the raw CSV transaction dataset.
3. **Process** — Clean missing values, duplicates, and formatting errors.
4. **Analyze** — Calculate KPIs, regional breakdowns, and customer segments.
5. **Share** — Visualize patterns clearly using Matplotlib and Seaborn.
6. **Act** — Translate verified findings into practical retail recommendations.

---

## 10. Project Status

**Current State:** Completed / Ready for Submission

| Milestone | Status |
| :--- | :--- |
| Topic Selection | ✅ Done |
| Data Collection & Cleaning | ✅ Done |
| Exploratory Data Analysis | ✅ Done |
| Data Visualization | ✅ Done |
| Documentation (`README.md`) | ✅ Done |

---

## 11. Author & Credits
    
**Author:** [San_Saraphy](https://github.com/sara-phy) 
**GitHub:** [@Sansaraphy](https://github.com/sara-phy)  
**Focus:** Data Analytics & Business Intelligence

*Prepared as an educational project for a Data Analysis assignment.*
    
---
Thanks for checking out the **Online Retail Sales & Customer Segmentation Analysis** project!
