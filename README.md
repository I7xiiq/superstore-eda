<div align="center">

# Sample Superstore — Exploratory Data Analysis

**An end-to-end business analytics & profitability audit of 9,994 retail order lines (2014–2017).**

[![Live Report](https://img.shields.io/badge/LIVE_REPORT-View_Interactive_HTML-000000?style=for-the-badge&logo=githubpages&logoColor=white)](https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/)
[![Notebook](https://img.shields.io/badge/NOTEBOOK-FINAL__EDA.ipynb-222222?style=for-the-badge&logo=jupyter&logoColor=white)](./FINAL_EDA.ipynb)

![Python](https://img.shields.io/badge/Python-3.x-111111?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-111111?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Vectorized_Ops-111111?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-111111?style=flat-square)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical_Plots-111111?style=flat-square)

</div>

---

## Executive Snapshot

A deep-dive Exploratory Data Analysis (EDA) on the **Sample Superstore** retail dataset, moving beyond descriptive metrics to uncover structural profit leaks, discount thresholds, regional margin gaps, customer retention segments (RFM), and high-revenue loss-making accounts ("Toxic VIPs").

| Metric | Value | Context |
| :--- | :---: | :--- |
| **Total Sales** | **$2,297,200.86** | Across 9,994 order lines & 5,009 unique orders |
| **Total Profit** | **$286,397.02** | Overall aggregate profit margin of **12.47%** |
| **Customer Base** | **793** | Spanning Consumer, Corporate, and Home Office |
| **Peak Month** | **Nov 2017** | **$118,447.82** in monthly revenue |
| **Critical Leak** | **-$135K** | Net loss from orders discounted above **20%** |

---

## Live Monochrome Report

A standalone, zero-dependency, print-ready HTML report summarizing all 7 core questions, 7 bonus analyses, exact code cells, inline charts, and recommendations is hosted via GitHub Pages:

> **View Live Report:** `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`

---

## Scope of Analysis

### Core Business Questions (Q1 – Q7)
1. **Top Selling Products:** Revenue leaders vs. unit volume (led by *Canon imageCLASS 2200 Advanced Copier* at $61.6K from just 20 units).
2. **Sales Trends Over Time:** Monthly seasonality and yearly growth (-2.83% in 2015, +29.47% in 2016, +20.36% in 2017).
3. **Category Performance:** Revenue, profit, and aggregate vs. average row margins across Technology, Office Supplies, and Furniture.
4. **Regional Performance:** Geographic comparison across West, East, Central, and South.
5. **Discount Impact:** Evaluating how discount tiers (0%–80%) affect order line quantity, sales, and profitability.
6. **Profit Margin per Category:** Aggregate weighted margin vs. unweighted per-row margin breakdown.
7. **Sub-Category Demand & Profit:** Quantity demand leaders (*Binders*, 5,974 units) vs. profit leaders (*Copiers*, $55.6K) and loss drivers.

### Bonus Deep-Dives (Beyond the Task)
* **Region x Category Heatmap:** Pinpointing where regional margins break down (Central Furniture is the only negative cell at -$2,871, alongside weak Central Office Supplies).
* **Tables Loss Audit:** Breaking down *Tables* (-$17,725.49 total) across discount tiers—profitable at 0% (+$13,276.30), turning negative at 20% (-$303.56), and losing heavily at 30%–50%.
* **Profit Correlation Analysis:** Quantifying linear relationships with Profit (`Sales` +0.48, `Quantity` weak positive, `Discount` negative).
* **Customer Segment Performance:** Comparing volume (*Consumer* ~51% of sales) vs. margin efficiency (*Home Office* 14.03%).
* **Shipping Mode & Delivery Time:** Analyzing fulfillment speed (`Ship Date - Order Date`) and margin stability across all 4 shipping tiers.
* **RFM Customer Segmentation:** Segmenting all 793 customers by Recency, Frequency, and Monetary value into 5 actionable tiers.
* **Uncovering "Toxic VIPs":** Identifying top-spending customers with negative net profit due to elevated average discounts (12%–25%).

---

## Key Insights & Recommendations

| # | Key Finding | Recommended Action |
| :---: | :--- | :--- |
| **1** | Discounts **> 20%** (13.9% of order lines) lose **~$135K** while avg quantity stays flat (3.6–4.1 items/line). | **Cap discounts at 20% max**, starting with a 2–3 month pilot in the Central region. |
| **2** | **Furniture** generates $742K in sales at only a **2.49%** margin, dragged down by *Tables* (-$17.7K) and *Bookcases* (-$3.5K). | **Reprice Tables & Bookcases**, cut deep discounting (30%–50%), or discontinue worst SKUs. |
| **3** | **Technology** leads at **17.40%** margin, though *Machines* lags at **1.8%** while *Copiers* & *Phones* drive profits. | **Prioritize marketing for Copiers, Phones & Accessories** and audit *Machines* pricing. |
| **4** | **Central** trails in margin (**7.92%** vs. **14.94%** in West), earning less profit than South despite +$110K more sales. | **Audit regional discount policies** in Central and monitor monthly region-category margins. |
| **5** | **Champions** (176) and **At Risk** (158, ~180 days inactive) together drive **~61%** of total revenue. | **Launch win-back campaigns** for *At Risk* accounts and loyalty perks for *Champions*. |
| **6** | High-revenue **Toxic VIPs** (e.g., *Sean Miller*, *Becky Martin*, *Grant Thornton*, *Peter Fuller*, *Natalie Fritzler*) generate net losses. | **Review bespoke discount terms** and bundle high-margin products for loss-making accounts. |

---

## Repository Structure

```text
.
├── FINAL_EDA.ipynb          # Complete annotated Jupyter Notebook (Pandas, NumPy, Matplotlib, Seaborn)
├── index.html               # Standalone monochrome HTML report (deployed via GitHub Pages)
├── Sample - Superstore.csv  # Raw retail dataset (9,994 rows, 21 columns)
└── README.md                # Project documentation
