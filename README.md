# 🛒 Supermart Grocery Sales Dashboard

> An end-to-end interactive sales analytics dashboard built in Microsoft Excel, analyzing 9,994 grocery orders across Tamil Nadu, India — covering sales performance, profitability, discount impact, product analysis, and geographic insights.

---

## 📌 Project Overview

The **Supermart Grocery Sales Dashboard** transforms raw transactional grocery data into a fully interactive, executive-level Excel dashboard. It enables business stakeholders to monitor KPIs, identify high-performing products and regions, track monthly trends, and uncover profit-impacting discount patterns — all from a single, filter-driven interface.

The dataset spans orders from **2015 to 2018** across **24 cities** in Tamil Nadu, covering **8 product categories**, **23 sub-categories**, and **50 customers**, with a total revenue of **₹14.96 Million**.

---

## 🎯 Project Objectives

- Consolidate raw grocery sales data into a clean, insightful dashboard
- Track and monitor key business KPIs (Sales, Profit, Margin, Orders, Discounts)
- Identify top-performing product categories, sub-categories, and cities
- Analyse regional sales and profit distribution across 5 zones
- Understand the relationship between discount bands and average profit per order
- Surface margin watch alerts for high-selling but potentially margin-squeezed segments
- Deliver a portfolio-ready, fully documented analytics project

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Microsoft Excel** | Dashboard design, data modelling, all visualisations |
| **Excel PivotTables** | Aggregation engine for all charts and KPI cards |
| **Excel PivotCharts** | Line, bar, donut, and grouped charts |
| **Excel Slicers** | Interactive filters for Year, Region, and Category |
| **Conditional Formatting** | Margin Watch tables and KPI highlighting |
| **Power Query (Get & Transform)** | Data cleaning and transformation of raw CSV |
| **Data Analytics** | Statistical summaries, trend analysis, margin analysis |
| **Data Visualisation** | Multi-chart dashboard layout with unified colour theme |

---

## 📊 Dashboard Preview

![Supermart Grocery Sales Dashboard](dashboard/Supermart_Grocery_Sales_Dashboard_Page.png)

---

## 🔢 Key KPIs (All-Time, All Regions, All Categories)

| KPI | Value |
|---|---|
| 💰 Total Sales | ₹14.96 Million |
| 📈 Total Profit | ₹3.75 Million |
| 📊 Profit Margin | 25.1% |
| 🛍️ Total Orders | 9,994 |
| 🏷️ Average Discount | 22.7% |
| 🏆 Top Region by Sales | West |
| 📦 Average Order Value | ₹1,497 |

---

## ✨ Key Features

- **Dynamic Slicers** — Filter the entire dashboard by Year, Region, and Category simultaneously
- **KPI Summary Banner** — Six headline metrics update live with every slicer selection
- **Monthly Sales & Profit Trend** — Dual-line chart showing revenue and profit trajectory from Jan 2015 to Sep 2018
- **Sales Share by Category** — Donut chart showing near-equal distribution across all 8 categories (~14–15% each)
- **Sales & Profit by Region** — Grouped bar chart comparing 5 regional zones (West leads with ~₹4.1M in sales)
- **Top 10 Sub-Categories by Sales** — Horizontal bar ranking from Health Drinks (₹1.05M) down to Spices (₹671K)
- **Top 10 Cities by Sales** — Horizontal bar ranking from Kanyakumari (₹707K) down to Krishnagiri (₹537K)
- **Profit by Category** — Column chart revealing Eggs, Meat & Fish (₹567K) and Snacks (₹568K) as profit leaders
- **Discount vs Average Profit per Order** — Bar chart across 5 discount bands (10–15% through 31–35%), revealing that profit per order stays consistently around ₹373–₹380 across mid-range discount bands
- **Margin Watch Tables** — Dual alert tables highlighting the top 6 high-selling sub-categories and cities with their margins (Cookies lead sub-categories at 24.8%; Kanyakumari leads cities at 24.4%)

---

## 📈 Analysis Sections

### 1. Sales Analysis
- Monthly sales trend from Jan 2015 to Sep 2018 shows consistent growth with seasonal peaks
- West region leads all zones with the highest combined sales and profit
- Top city by sales: **Kanyakumari** at ₹706,764

### 2. Product Analysis
- **Health Drinks** is the highest-selling sub-category at ₹1.05 Million
- **Soft Drinks** follow closely at ₹1.03 Million
- 8 categories share almost equal sales proportions (~14–15% each), indicating a well-diversified product portfolio
- **Eggs, Meat & Fish** and **Snacks** lead in absolute profit contribution

### 3. Profit & Discount Analysis
- Overall profit margin: **25.1%**
- Discounts range from **10% to 35%** across all orders
- Average profit per order remains relatively stable (~₹373–₹380) across the 16–35% discount bands, with a spike at the 10–15% band (₹375)
- **Spices** has the lowest margin among the Margin Watch sub-categories at 23.8%

### 4. Geographic Analysis
- All 24 cities are located in **Tamil Nadu**
- **West region** generates the highest sales (~₹4.1M) and profit (~₹1.0M)
- **North region** has the lowest sales contribution, indicating expansion opportunity
- City-level margin watch shows all top 6 cities maintain healthy margins of **24.3–25.1%**

---

## 📁 Project Folder Structure

```
Supermart_Grocery_Sales_Dashboard/
│
├── data/
│   └── Supermart Grocery Sales - Raw Data.csv    # Original raw dataset (9,994 orders, 11 fields)
│
├── dashboard/
│   └── Supermart_Grocery_Sales_Dashboard.xlsx    # Final interactive Excel dashboard
│
├── reports/
│   └── Supermart_Grocery_Sales_Dashboard_Page.pdf  # Static PDF export of the dashboard
│
├── dashboard/
│   └── Supermart_Grocery_Sales_Dashboard_Page.png  # Dashboard preview screenshot (2573×1819 px)
│
└── README.md                                       # Project documentation (this file)
```

| File | Purpose |
|---|---|
| `data/Supermart Grocery Sales - Raw Data.csv` | Source dataset with all 9,994 raw transaction records |
| `dashboard/Supermart_Grocery_Sales_Dashboard.xlsx` | The main deliverable — fully interactive Excel dashboard with slicers, PivotTables, and charts |
| `reports/Supermart_Grocery_Sales_Dashboard_Page.pdf` | PDF snapshot for sharing/presenting without Excel |
| `dashboard/Supermart_Grocery_Sales_Dashboard_Page.png` | High-resolution dashboard screenshot used in this README |

---

## 🗂️ Dataset Description

**File:** `data/Supermart Grocery Sales - Raw Data.csv`
**Records:** 9,994 orders | **Fields:** 11 columns | **Period:** 2015–2018

| Field | Type | Description |
|---|---|---|
| `Order ID` | Text | Unique identifier for each transaction (e.g. OD1, OD2 …) |
| `Customer Name` | Text | Name of the purchasing customer (50 unique customers) |
| `Category` | Text | Top-level product category (8 categories) |
| `Sub Category` | Text | Product sub-category (23 sub-categories) |
| `City` | Text | City where the order was placed (24 cities in Tamil Nadu) |
| `Order Date` | Date | Date the order was placed (DD-MM-YYYY format) |
| `Region` | Text | Sales region: North, South, East, West, Central |
| `Sales` | Number | Gross sales value in Indian Rupees (₹) |
| `Discount` | Decimal | Discount applied as a decimal (e.g. 0.12 = 12%) |
| `Profit` | Number | Profit earned on the order in Indian Rupees (₹) |
| `State` | Text | State of the order — all orders are from Tamil Nadu |

**Product Categories:** Oil & Masala · Beverages · Food Grains · Fruits & Veggies · Bakery · Snacks · Eggs, Meat & Fish

**Discount Range:** 10% – 35% | **Avg Discount:** 22.7%

---

## 📥 How to Download & Use the Excel Dashboard

1. **Clone or download** this repository:
   ```bash
   git clone https://github.com/Rupsa-96/Supermart_Grocery_Sales_Dashboard.git
   ```
2. Navigate to the `dashboard/` folder and open `Supermart_Grocery_Sales_Dashboard.xlsx` in **Microsoft Excel 2016 or later** (Windows recommended for full slicer support).
3. **Enable editing** if prompted (required to interact with slicers).
4. **Enable macros** if prompted (required for full interactivity).
5. Use the three slicers at the top — **YEAR**, **REGION**, and **CATEGORY** — to filter the entire dashboard dynamically.
6. All KPI cards, charts, and Margin Watch tables will update automatically based on your slicer selections.
7. To view the static report without Excel, open `reports/Supermart_Grocery_Sales_Dashboard_Page.pdf`.

> ⚠️ Do not modify the PivotTable data sources or worksheet structure, as this may break chart links. The raw data lives in `data/Supermart Grocery Sales - Raw Data.csv`.

---

## 💡 Key Business Insights

| # | Insight |
|---|---|
| 1 | **West region dominates** — highest sales (~₹4.1M) and profit (~₹1.0M) across all 5 regions |
| 2 | **Health Drinks & Soft Drinks** are the revenue drivers, together accounting for over ₹2M in sales |
| 3 | **Balanced category portfolio** — all 8 categories hold a near-equal ~14–15% share of total sales, reducing over-dependence on any single segment |
| 4 | **Discounts above 30% compress profit** — the 31–35% band returns the same average profit per order (₹373) as the 16–20% band, suggesting diminishing returns on deep discounts |
| 5 | **Spices has the tightest margin** at 23.8%, despite high sales volume — a candidate for pricing review |
| 6 | **Kanyakumari is the top city** in both sales (₹706K) and consistent profitability (24.4% margin) |
| 7 | **North region is under-penetrated** — lowest sales contribution, indicating a geographic expansion opportunity |
| 8 | **Consistent growth trend** — monthly sales data shows an upward trajectory from 2015 to 2018, peaking in late 2017 and early 2018 |
| 9 | **Average order value of ₹1,497** with a healthy 25.1% profit margin confirms sustainable unit economics |
| 10 | **Cookies, Masalas, and Cakes** are the most profitable sub-categories per unit margin in the Margin Watch analysis |

---

## 📤 Project Outcomes

- Delivered a fully functional, single-page interactive Excel dashboard suitable for executive reporting
- Identified the West region and Health Drinks sub-category as the primary growth drivers
- Flagged Spices and North region as areas requiring strategic attention
- Demonstrated that the current discount policy (avg 22.7%) is sustainable given the 25.1% overall margin
- Produced a clean, version-controlled, portfolio-ready GitHub repository

---

## 👩‍💻 Author

**Rupsa**
Data Analyst | Microsoft Excel · Data Visualisation · Business Intelligence

[![GitHub](https://img.shields.io/badge/GitHub-Rupsa--96-181717?style=flat&logo=github)](https://github.com/Rupsa-96)

---

*Built with Microsoft Excel · Data sourced from Supermart Grocery Sales (Tamil Nadu, 2015–2018)*
