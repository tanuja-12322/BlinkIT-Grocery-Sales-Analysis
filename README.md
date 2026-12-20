# BlinkIT-Grocery-Sales-Analysis
## 1.Project overview
This project presents an end-to-end exploratory data analysis of 8,523 BlinkIT grocery sales records across 12 fields, designed to uncover the key drivers behind product demand, outlet performance, and overall revenue generation. Built in Python and Jupyter Notebook using a structured four-objective workflow—**Exploration, Data Cleaning, Performance Analysis, and Actionable Recommendations**—it systematically prepares the dataset by resolving missing values, removing duplicates, auditing outliers, and standardizing inconsistent categorical labels (such as `Item Fat Content`).

Beyond cleaning, the analysis dives deep into sales patterns across product categories, fat content types, outlet formats, store sizes, and location tiers. It examines numeric relationships (including how `Item Visibility`, `Item Weight`, `Rating`, and `Outlet Establishment Year` connect to `Sales`), contrasts top- and bottom-performing SKUs and outlets side by side, and flags operational gaps such as zero-visibility items. Every insight is translated into practical merchandising, shelf-placement, and store-level strategies, backed by clean visual charts, reproducible modular code, and a ready-to-use cleaned dataset (`BlinkIT_Cleaned_Analysis.xlsx`).
## 2.Dataset Details & About

The dataset captures store- and item-level grocery records for BlinkIT, containing **8,523 rows** and **12 columns** across product attributes, shelf visibility, customer ratings, outlet metadata, and revenue (`Sales`). During preprocessing, the raw data goes through missing-value handling, duplicate and outlier checks, and categorical standardization (keeping reversible/audit logic clear), with the final output exported to `BlinkIT_Cleaned_Analysis.xlsx`.

- **Shape:** 8,523 records × 12 fields
- **Target Metric:** `Sales` (total and average revenue across categories, tiers, and stores)
- **Product Fields:** `Item Identifier`, `Item Type`, `Item Fat Content`, `Item Weight`, `Item Visibility`, `Rating`
- **Outlet Fields:** `Outlet Identifier`, `Outlet Type`, `Outlet Size`, `Outlet Location Type`, `Outlet Establishment Year`
- **Data Notes:** Includes zero-visibility entries (`Item Visibility == 0`) that warrant listing/planogram audits, plus variant fat-content labels normalized for consistent reporting.

## 3.Workflow & Objectives

1. **Objective 1 – Data Exploration:** Checked dataset shape, column types, uniqueness, missing values, and baseline sales distributions (KPIs, item counts by category, outlet format distribution).
2. **Objective 2 – Data Cleaning & Standardization:** Handled nulls, duplicates, and outliers; normalized inconsistent `Item Fat Content` labels (`Low Fat`, `Regular`) and flagged zero-visibility SKUs (`526` items).
3. **Objective 3 – Sales Performance Analysis:** Evaluated revenue across `Item Type`, `Outlet Establishment Year`, `Outlet Size`, `Outlet Location Type` (Tiers 1–3), and `Outlet Type` alongside numeric correlations (`Visibility`, `Weight`, `Rating`).
4. **Objective 4 – Actionable Recommendations:** Contrasted top- vs. bottom-performing categories and outlets (`Outlet Identifier`), building a Tier × Outlet Type matrix to turn findings into business actions.

---

## 4.Dashboard Preview

An interactive one-page Excel Dashboard built on top of `BlinkIT_Cleaned_Analysis.xlsx` featuring:
- **Top KPI Cards:** Total Records (`8,523`), Total Sales, Average Sales, Min/Max Sales, and Zero-Visibility Check (`526`).
- **Visuals:** Sales by Item Fat Content (Donut), Total Sales by Item Type (Bar), Outlet Establishment Trend (Line), Sales by Outlet Size (Donut), Location Tier Split, and Outlet Type Performance.
- **Interactive Slicers:** Filter dynamically by `Outlet Location Type`, `Outlet Size`, and `Item Type`.

---

## 5.Key Insights & Recommendations

- **Catalog & Merchandising:** Prioritize stock depth and promo slots for high-volume staples (`Fruits and Vegetables`, `Snack Foods`, `Household`, `Dairy`), bundle slow-moving categories (`Seafood`, `Breakfast`, `Others`), and keep standardized `Item Fat Content` labels for reporting.
- **Shelf Visibility Fixes:** Audit the **526 zero-visibility items** (`Item Visibility == 0`) for missing planogram tags or app-listing gaps, then test end-cap placements on high-margin categories.
- **Store & Tier Focus:** Replicate top-performing supermarket layouts and replenishment practices in underperforming stores, tailoring SKU assortments to `Outlet Location Type` and `Outlet Size`.
- **Quality & Ratings:** Review supplier quality and delivery SLAs for categories or outlets sitting at `Rating <= 3` before relying on discounts.
---

## 6.Tech Stack

- **Language & Analytics:** Python (`pandas`, `matplotlib`, `seaborn`, `openpyxl`)
- **Environment:** Jupyter Notebook
- **BI & Visualization:** Microsoft Excel (Pivot Tables, Pivot Charts, Slicers, KPI Cards)

## 6.Conclusion

This project turns 8,523 BlinkIT grocery records into a clean, auditable dataset (`BlinkIT_Cleaned_Analysis.xlsx`), a four-objective Python analysis workflow, and an interactive Excel dashboard ready for stakeholder review. By pairing data hygiene checks—such as normalizing fat-content labels and flagging zero-visibility listings—with store, tier, and category comparisons, the work gives a practical baseline for merchandising and replenishment decisions.

Next, the highest-leverage follow-ups are auditing the flagged zero-visibility SKUs against live catalog feeds, investigating low-rated outlets before running promotions, and refreshing the workbook once record counts and chart layouts are finalized.

---
