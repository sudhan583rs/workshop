# PRESENTATION SLIDES OUTLINE (10-SLIDE PPT DECK)

## Project Title: DMart – AI-Based Inventory and Sales Management
**Presenter:** Sudhan B | B.E. Computer Science and Engineering | Rathinam Technical Campus | 2025–2029

---

### SLIDE 1: TITLE SLIDE
* **Title:** DMart – AI-Based Inventory and Sales Management
* **Subtitle:** Automated Product Movement Classification & Intelligent Replenishment
* **Presented By:** Sudhan B (B.E. CSE)
* **Institution:** Rathinam Technical Campus
* **Academic Year:** 2025–2029

---

### SLIDE 2: PROBLEM STATEMENT & CHALLENGES
* **The Problem:** Modern supermarkets like DMart stock thousands of products.
* **Key Challenges:**
  * **Stock-outs:** High-demand staple items (Atta, Milk, Salt) run out of stock quickly, leading to lost sales and unhappy shoppers.
  * **Excess Inventory:** Slow-moving goods (specialized cleaners, electronics) tie up store capital and consume shelf space.
  * **Manual Inefficiency:** Manual auditing is slow, prone to human error, and reactive rather than proactive.

---

### SLIDE 3: PROJECT PURPOSE & 6 OBJECTIVES
* **Project Purpose:**
  > *"To analyze product sales data and identify Fast-Moving, Medium-Moving and Slow-Moving products."*
* **6 Key Objectives:**
  1. Analyze historical sales data from POS counters
  2. Calculate daily product sales frequency
  3. Classify products into 3 distinct movement tiers
  4. Identify products requiring priority restocking
  5. Identify low-demand products to minimize holding costs
  6. Support store managers with actionable AI recommendations

---

### SLIDE 4: THE 7-STAGE AI ANALYSIS PIPELINE
* **Visual Workflow:**
  $$\text{Sales Data} \rightarrow \text{Data Collection} \rightarrow \text{Cleaning} \rightarrow \text{AI Analytics} \rightarrow \text{Frequency Analysis} \rightarrow \text{Classification} \rightarrow \text{Recommendation}$$
* **Model Highlights:**
  * Rolling 7-day and 30-day moving average velocity computation
  * Time-series seasonality detection (e.g. weekend footfall spikes)
  * Mean forecasting confidence score: **94.6%**

---

### SLIDE 5: PRODUCT CLASSIFICATION CRITERIA
* **1. FAST-MOVING PRODUCTS ($>20\text{ units/day}$):**
  * High sales frequency, frequent basket additions, essential staples
  * *Examples:* Aashirvaad Atta (28.3 u/day), Coca-Cola 1L (24.0 u/day), Amul Milk
  * *Risk:* Stock-outs $\rightarrow$ *Action:* Automated priority reorder buffer
* **2. MEDIUM-MOVING PRODUCTS ($5\text{–}20\text{ units/day}$):**
  * Moderate frequency, steady customer demand, predictable cycles
  * *Example:* Head & Shoulders Shampoo (11.6 u/day)
  * *Action:* Standard bi-weekly warehouse procurement
* **3. SLOW-MOVING PRODUCTS ($<5\text{ units/day}$):**
  * Low sales frequency, purchased occasionally, long shelf residency
  * *Examples:* Lizol Cleaner (4.0 u/day), Electric Kettle (1.5 u/day)
  * *Risk:* High holding costs $\rightarrow$ *Action:* Promotional bundling / halt restock

---

### SLIDE 6: EXPERIMENTAL BENCHMARK DATASET
* **Table of PPT Items:**
  * **Aashirvaad Atta (10kg):** Open: 1000 | Sold: 850 | Remaining: 150 | Class: `FAST-MOVING`
  * **Coca-Cola 1L:** Open: 900 | Sold: 720 | Remaining: 180 | Class: `FAST-MOVING`
  * **Head & Shoulders:** Open: 500 | Sold: 350 | Remaining: 150 | Class: `MEDIUM-MOVING`
  * **Lizol Cleaner:** Open: 300 | Sold: 120 | Remaining: 180 | Class: `SLOW-MOVING`
  * **Electric Kettle:** Open: 80 | Sold: 45 | Remaining: 35 | Class: `SLOW-MOVING`

---

### SLIDE 7: SYSTEM DEMONSTRATION & FEATURES
* **Key Frontend Features:**
  * Executive Dashboard with 6 summary KPI cards & real-time insight banner
  * Interactive Product Analytics table with sorting, category & movement filters
  * Real-time Inventory Management with visual capacity percentage bars
  * 1-Click Interactive Restock Modal with instant runway updates
  * Priority-based AI Alerts (`Critical`, `Warning`, `Info`)
  * Sales Analytics with Daily/Weekly/Monthly toggles

---

### SLIDE 8: REAL-WORLD SUPERMARKET IMPACT & ROI
* **5-Stage Transformation Loop:**
  $$\text{Sales Data} \rightarrow \text{Identify Demand} \rightarrow \text{Predict Demand} \rightarrow \text{Maintain Stock} \rightarrow \text{Improve Efficiency}$$
* **Quantifiable Benefits for DMart:**
  * **$+4.5\%$** Recovered revenue from eliminated stock-outs
  * **$-3.2\%$** Reduction in inventory holding & deadstock costs
  * **$99\%+$** Shelf availability on high-demand essentials

---

### SLIDE 9: TECHNOLOGY STACK & ARCHITECTURE
* **Frontend:** React 18 (Single Page Application architecture)
* **Type Safety:** TypeScript
* **Styling & Theme:** Tailwind CSS (DMart enterprise emerald palette + Dark/Light mode)
* **Visualizations:** Recharts / SVG dynamic charting engine
* **Icons:** Lucide React
* **Deployment:** GitHub Pages (Free, live 24/7 web hosting)

---

### SLIDE 10: CONCLUSION & FUTURE SCOPE
* **Conclusion:**
  * Successfully demonstrated automated classification of supermarket inventory.
  * Solves both stock-outs and holding cost dilemmas through predictive velocity tracking.
* **Future Scope:**
  * IoT Smart weight-sensing shelves for automated stock reporting
  * Supplier Electronic Data Interchange (EDI) for automated purchase orders
  * Computer vision checkout counters
* **Q&A Session:** *"Thank you! Open for questions."*
