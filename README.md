# INDIA-BIKE-SALES-DASHBOARD# 🏍️ Indian Bike Sales & Resale Value Analysis — Interactive Excel Dashboard

## 📸 Screenshot of the Project

https://github.com/Arsh7983/INDIA-BIKE-SALES-DASHBOARD/blob/main/Screenshot%20from%202026-12-02%2011-05-01.png

---

## 📌 Description / Purpose

1. This project is an interactive Microsoft Excel dashboard analyzing 10,000 two-wheeler sales and valuation records across India.

2. It tracks original retail pricing, resale value retention, regional sales volume, and fuel-type adoption (Petrol, Hybrid, Electric) in a single dynamic view.

3. The dashboard helps automotive dealerships, resale platforms, and analysts make data-backed decisions on used-bike pricing, trade-in margins, and state-wise inventory allocation.

---

## 🛠️ Tech Stack & Tools Used

1. Microsoft Excel — Used for data modeling, dynamic KPI cards, conditional formatting, and designing the final interactive dashboard layout.

2. Power Query (ETL) — Used for data cleaning, standardizing text formats, removing duplicates, and transforming raw columns into an analysis-ready table.

3. Pivot Tables & Pivot Charts — Used to aggregate 10,000 rows of vehicle data into multi-dimensional summaries powering all charts.

4. Excel Slicers & Helper Columns — Implemented interactive cross-filtering across the entire dashboard (Seller Type, Brand, Registration Year) using a dynamic slicer helper column.

5. SQL / Python (Optional Pre-processing) — Can be seamlessly integrated for querying large raw automotive databases or automating initial data validation before Excel reporting.

---

## 📂 Data Source

1. Dataset Name — Indian Two-Wheeler Sales & Valuation Dataset (10,000 rows and 16 columns).

2. Source Platform — Imported from [Add your source here, e.g., Kaggle / Automotive Market Dataset] in CSV/Excel format.

3. Key Data Fields — State, City Tier (Metro, Tier 1, Tier 2, Tier 3), Brand, Model, Original Price (INR), Resale Price (INR), Fuel Type, Engine Capacity (cc), Mileage (km/l), Seller Type, Owner Type, Insurance Status, and Manufacturing/Registration Year (2015–2024).

---

## ✨ Features & Highlights (Interview Ready)

### 1. Business Problem

1. Two-wheeler dealers and resale platforms often struggle to estimate accurate trade-in prices because bike depreciation varies widely by brand, fuel type, and registration year.

2. Without regional visibility, businesses risk overstocking low-demand models in Metro cities while missing high-value demand in Tier 1, Tier 2, and Tier 3 markets.

### 2. Goal of the Dashboard

1. Monitor total retail value (₹2,243.29M) against total resale value (₹1,338.29M) across 10,000 units at a glance.

2. Identify which bike brands and models retain the highest resale value after depreciation.

3. Pinpoint top-performing states, city tiers, and fuel segments to guide inventory and marketing budgets.

### 3. Walkthrough of Key Visuals

1. Executive KPI Cards — Displays top-level metrics: Total Price (₹2,243.29M), Total Bikes (10.00K), and Resale Price (₹1,338.29M).

2. Interactive Slicer Panel — Enables instant filtering by Seller Type (Dealer vs. Individual), Brand (8 brands), and Registration Year (2015–2024).

3. Average Bike Price by Brand — Column chart comparing average retail pricing across Bajaj, Hero, Yamaha, Kawasaki, Royal Enfield, KTM, TVS, and Honda.

4. Original Price vs. Resale Price by Brand — Clustered column chart illustrating brand-level value retention and depreciation gaps.

5. Fuel Type Distribution — Pie chart breaking down market share across Hybrid (34%), Petrol (33%), and Electric (33%).

6. Bike Sales by States — Horizontal bar chart ranking the top 10 states by unit sales volume.

7. Bike Price Distribution Across City Tiers — Bar chart comparing average bike pricing across Metro, Tier 1, Tier 2, and Tier 3 cities.

8. Top 10 Popular Models & Top 10 Models by Price — Line charts contrasting highest-selling models by volume against highest-priced models.

9. Manufactured Bikes by Year — Column chart tracking annual production volume trends from 2015 to 2024.

### 4. Key Insights & Business Impact

1. Value Retention Benchmark — Bikes retain an average of 59.7% of their original value (an average depreciation of 40.3%), giving dealers a clear baseline for used-bike trade-in pricing.

2. Brand Valuation Leader — Bajaj commands the highest average retail price (₹2,30,663) and highest resale value (₹1,36,662), followed closely by Hero and Yamaha.

3. Tier 3 Market Opportunity — Tier 3 cities record the highest average bike price (₹2,25,144), outperforming Metro cities (₹2,24,238) and signaling strong purchasing power outside metro hubs.

4. Regional & Model Demand — Punjab (1,051 units) and Maharashtra (1,030 units) lead state sales volume, while Ray ZR (279 units) is the most popular model and Avenger 220 (₹2,36,263) leads in average price.

5. Production Recovery — After a slowdown between 2017 and 2021, annual production rebounded sharply in 2023 (1,029 units) and 2024 (1,051 units), matching the 2015 peak (1,060 units).

---

## 🚀 How to Use This Project

1. Click on the Excel workbook file (.xlsx) in this repository.

2. Select Download raw file to open it in Microsoft Excel.

3. Click any filter button on the left Slicer panel to dynamically update all KPIs and charts.
