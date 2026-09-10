# ACADEMIC PROJECT REPORT

## PROJECT TITLE:
# DMart – AI-Based Inventory and Sales Management

---

### PRESENTED BY:
* **Student Name:** Sudhan B
* **Degree:** Bachelor of Engineering (B.E.)
* **Department:** Computer Science and Engineering
* **Institution:** Rathinam Technical Campus
* **Academic Year:** 2025–2029

---

## 1. ABSTRACT
Modern supermarket chains like DMart handle thousands of Stock Keeping Units (SKUs) across diverse consumer categories including groceries, personal care, beverages, household supplies, and electronics. Traditional inventory tracking methods rely on static manual stock audits or periodic manual reorders, which frequently result in two major operational bottlenecks: costly stock-outs of high-demand daily staples and excessive holding costs of slow-moving inventory. 

This project presents an **AI-Based Inventory and Sales Management System** designed to analyze point-of-sale (POS) checkout data streams and automatically classify products into **Fast-Moving**, **Medium-Moving**, and **Slow-Moving** categories. By analyzing product sales frequency, estimating daily run-rates, forecasting stock depletion days, and issuing automated early-warning alerts, the system empowers store operations leads and managers to make intelligent, data-driven replenishment decisions that maximize supermarket profitability and customer satisfaction.

---

## 2. PROJECT PURPOSE & OBJECTIVES

### 2.1 Project Purpose
> *"To analyze product sales data and identify Fast-Moving, Medium-Moving, and Slow-Moving products."*

### 2.2 Core Objectives
1. **Analyze historical sales data:** Ingest multi-period POS checkout records to identify sales patterns and category velocity.
2. **Calculate product sales frequency:** Compute daily unit run-rates, rolling moving averages, and replenishment cycles.
3. **Classify products based on movement:** Segment products into Fast-Moving ($>20\text{ units/day}$), Medium-Moving ($5\text{–}20\text{ units/day}$), and Slow-Moving ($<5\text{ units/day}$).
4. **Identify products needing frequent restocking:** Detect high-frequency staple goods facing stock-out hazards to automate priority purchase orders.
5. **Identify products with low demand:** Spot stagnant SKUs to eliminate shelf deadweight and initiate clearance bundling.
6. **Support better inventory decisions:** Provide real-time AI recommendations, executive dashboards, and visual early-warning alerts to store managers.

---

## 3. SYSTEM ARCHITECTURE & 7-STAGE AI PIPELINE

```
+-------------------------------------------------------------+
|                  1. Raw Sales Data                          |
|  (POS billing streams, customer transactions, SKU log)      |
+------------------------------+------------------------------+
                               |
                               v
+-------------------------------------------------------------+
|                 2. Data Collection Layer                    |
|  (Centralized telemetry ingestion, validation checks)       |
+------------------------------+------------------------------+
                               |
                               v
+-------------------------------------------------------------+
|           3. Data Cleaning & Normalization Layer            |
|  (Anomalies filtered, missing fields imputed, SKU mapping)  |
+------------------------------+------------------------------+
                               |
                               v
+-------------------------------------------------------------+
|               4. AI / Data Analytics Engine                 |
|  (Time-series regression, trend analysis, seasonality)      |
+------------------------------+------------------------------+
                               |
                               v
+-------------------------------------------------------------+
|             5. Sales Frequency Analysis Layer               |
|  (Daily velocity run-rate, moving averages, turn ratios)    |
+------------------------------+------------------------------+
                               |
                               v
+-------------------------------------------------------------+
|             6. Product Classification Engine                |
|  (Algorithmic clustering: Fast, Medium, or Slow Moving)     |
+------------------------------+------------------------------+
                               |
                               v
+-------------------------------------------------------------+
|          7. Prescriptive Inventory Recommendations          |
|  (Restock triggers, safety stock sizing, bundling deals)    |
+-------------------------------------------------------------+
```

---

## 4. MATHEMATICAL FORMULATION

### 4.1 Daily Sales Frequency ($SF_i$)
The daily sales velocity for product $i$ over an observation period of $T$ days is given by:
$$SF_i = \frac{\sum_{t=1}^{T} S_{i,t}}{T}$$
Where:
* $S_{i,t}$ = Units of product $i$ sold on day $t$.
* $T$ = Number of observation days (e.g., 30 days).

### 4.2 Estimated Depletion Days ($D_i$)
The estimated days remaining before inventory stock-out occurs:
$$D_i = \frac{R_i}{SF_i}$$
Where:
* $R_i$ = Current remaining stock of product $i$.
* $SF_i$ = Daily sales frequency of product $i$.

### 4.3 Classification Thresholds
* **FAST-MOVING (Tier 1):** $SF_i \ge 20\text{ units/day}$ (Immediate restock buffer required; high stock-out risk).
* **MEDIUM-MOVING (Tier 2):** $5\text{ units/day} \le SF_i < 20\text{ units/day}$ (Standard bi-weekly replenishment).
* **SLOW-MOVING (Tier 3):** $SF_i < 5\text{ units/day}$ (On-demand replenishment; risk of holding costs).

---

## 5. EXPERIMENTAL DATASET (PPT BENCHMARK DATA)

| Product Name | Category | Opening Stock | Units Sold | Remaining Stock | Daily Velocity | Movement Class | Prescribed Action |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Aashirvaad Atta (10kg)** | Grocery | 1,000 | 850 | 150 | 28.3 u/day | `FAST-MOVING` | High stock-out risk (<5 days). Restock immediately (+300 units). |
| **Coca-Cola 1L Pet** | Beverages | 900 | 720 | 180 | 24.0 u/day | `FAST-MOVING` | High turnover. Maintain continuous weekly supplier pipeline. |
| **Head & Shoulders (340ml)** | Personal Care | 500 | 350 | 150 | 11.6 u/day | `MEDIUM-MOVING` | Predictable cycle. Standard bi-weekly warehouse replenishment. |
| **Lizol Floor Cleaner (1L)** | Household | 300 | 120 | 180 | 4.0 u/day | `SLOW-MOVING` | Sluggish movement (45-day runway). Pair with detergent combos. |
| **Electric Kettle 1.5L** | Electronics | 80 | 45 | 35 | 1.5 u/day | `SLOW-MOVING` | Low velocity. Halt replenishment until stock falls below 15 units. |

*Disclaimer: The above sample data represents the experimental demonstration dataset formulated for the project presentation and is not confidential internal DMart company records.*

---

## 6. USER INTERFACE & IMPLEMENTATION MODULES

1. **Authentication Portal:** Modern login interface featuring 1-click role-based demo access (`Store Manager` & `AI Analyst`) with credential validation and responsive dark aesthetic.
2. **Executive Overview Dashboard:** Centralized view of store health with 6 summary KPI cards, real-time AI insight ticker, weekly velocity area/bar chart, product movement distribution ratio, and urgent low-stock action alerts.
3. **Product Analytics Table:** Interactive data grid with multi-column sorting (name, category, opening stock, units sold, remaining stock, velocity), dynamic search, category/movement filtering, and CSV export.
4. **AI Analytics & Pipeline:** Interactive visualization of the 7-stage data pipeline with deep-dive inspection of neural stages, demand predictions, and confidence scores (94.6%–98.7%).
5. **Inventory Management Console:** Visual capacity percentage progress bars color-coded by urgency (`In Stock`, `Low Stock`, `Reorder Soon`, `Excess Stock`), linked to an interactive modal for real-time SKU restocking.
6. **Sales Analytics:** Time-series drilldown allowing seamless toggling between **Daily**, **Weekly**, and **Monthly** operational viewpoints, detailing top-selling and slow-moving items.
7. **Product Movement Comparative Matrix:** Deep comparative analysis of Fast vs Medium vs Slow moving products including shelf placement strategies, safety buffers, and risk trade-offs.
8. **AI Early Warning Alerts:** Priority-classified notification center (`Critical`, `Warning`, `Information`) with one-click restock actions and dismiss triggers.
9. **Supermarket Business Impact & ROI Simulator:** Interactive calculator modeling recovered stock-out sales ($+4.5\%$) and reduced deadstock holding waste ($-3.2\%$).
10. **About & Academic Presentation Page:** Comprehensive academic documentation detailing the project purpose, 6 objectives, and presenter credentials for **Sudhan B**.

---

## 7. CONCLUSION & FUTURE ENHANCEMENTS

### 7.1 Conclusion
The **DMart – AI-Based Inventory and Sales Management System** successfully proves how algorithmic velocity classification and demand forecasting transform supermarket operations. By dynamically distinguishing Fast-Moving goods from Slow-Moving inventory, stores can simultaneously prevent out-of-stock lost sales and reduce costly capital lock-in.

### 7.2 Future Enhancements
* **IoT Smart Shelf Integration:** Real-time weight sensors on physical supermarket shelves feeding stock levels automatically without manual scanning.
* **Supplier EDI Automation:** Direct Electronic Data Interchange (EDI) integration with manufacturer supply chains (e.g., ITC, HUL, Coca-Cola) for automated PO dispatch.
* **Computer Vision Checkout:** Automated visual object detection at billing counters to eliminate barcode scanning latency.
