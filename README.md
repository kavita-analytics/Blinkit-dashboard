# 🛒 Blinkit Sales & Store Performance Analytics Dashboard

## 📌 Project Overview & Purpose
An interactive end-to-end **Business Intelligence (BI) Dashboard** built to analyze Blinkit’s retail sales, product category performance, customer ratings, and outlet expansion trends across different city tiers and store sizes. The goal of this project is to transform raw retail transaction data into actionable insights for inventory optimization, store expansion, and revenue growth.

---

## 🛠️ Tech Stack
* **Data Visualization & BI:** Microsoft Power BI (Power Query, DAX, Data Modeling, Interactive Bookmarks & Navigation)
* **Data Processing & Cleaning:** Microsoft Excel / CSV
* **Version Control & Portfolio:** GitHub

---

## 📂 Data Source
The analysis is based on a structured **Blinkit Retail Grocery Dataset** (`CSV` format) containing outlet-level and item-level records:
* **Product Attributes:** `Item Identifier`, `Item Type` (16 categories including Fruits & Vegetables, Snack Foods, Household, Dairy, etc.), `Item Fat Content` (Low Fat vs. Regular), and `Item Weight`.
* **Outlet Attributes:** `Outlet Identifier`, `Outlet Type` (Supermarket Type 1, Type 2, Type 3, Grocery Store), `Outlet Location Type` (Tier 1, Tier 2, Tier 3), `Outlet Size` (Small, Medium, High), and `Outlet Establishment Year`.
* **Performance Metrics:** Total Sales, Average Sales per Item, Item Count, and Customer Ratings.

---

## ✨ Features & Highlights

### 1. Business Problem
Retail quick-commerce platforms manage thousands of SKUs across diverse store sizes and city tiers. Without a unified analytical view, it is challenging for decision-makers to identify which product categories drive maximum revenue, how fat content preferences vary across regions, and which store formats yield the best customer satisfaction.

### 2. Goal of the Dashboard
To provide stakeholders with a dynamic, multi-page dashboard featuring custom page navigation (`BACK` / `NEXT`), field parameters (switching dynamically between *Sum of Sales*, *Average Sales*, *Item Count*, and *Average Rating*), and multi-level slicers (*Outlet Location Type*, *Outlet Size*, *Item Type*).

### 3. Walk-through of Key Visuals
* **KPI Summary Cards:** Tracks **Total Sales ($1.20M overall / $472.13K in Tier 3)**, **Average Sales ($140.94)**, **Total Items (8,523 overall / 3,350 in Tier 3)**, **16 Item Categories**, and **Average Customer Rating (3.92)**.
* **Outlet Establishment Trend (Line/Area Chart):** Illustrates historical store expansion and sales growth from 2010 to 2022 across Tier 1, Tier 2, and Tier 3 cities.
* **Category Performance (Bar Charts):** Ranks all 16 product categories by revenue and average item weight, highlighting top-performing segments.
* **Fat Content & Outlet Size Analysis (Donut & Stacked Bar Charts):** Compares consumer demand between *Low Fat* and *Regular* items alongside revenue distribution across *Small*, *Medium*, and *High* outlet sizes.
* **Outlet Type Breakdown:** Evaluates item distribution and sales volume across *Supermarket Type 1* (5.6K items) versus other store formats.

### 4. Business Impact & Insights
* **Top Revenue Drivers:** **Fruits & Vegetables ($0.18M)** and **Snack Foods ($0.14M)** generate the highest revenue, signaling priority areas for supply chain and stock replenishment.
* **Optimal Store Format:** **Medium-sized outlets** lead overall revenue generation (**$0.51M**) with a strong **3.93 customer rating**, making them the most efficient format for future expansion.
* **Health-Conscious Demand:** **Low Fat** products consistently outsell Regular items across Tier 3 locations (2.17K vs. 1.18K), indicating strong consumer preference for healthier options.
* **Tier 3 Market Potential:** Tier 3 cities account for **$472.13K** in sales across **3,350 items**, proving strong market penetration outside metro areas.

---

## 📸 Dashboard Preview

### Page 1: Executive Overview
![Blinkit Overview Dashboard]([images/dashboard_page1.png](https://github.com/kavita-analytics/Blinkit-dashboard/blob/main/Report%201.png))

### Page 2: Store Data Analysis
![Store Data Analysis Dashboard]([images/dashboard_page2.png](https://github.com/kavita-analytics/Blinkit-dashboard/blob/main/Report%202.png))

---

