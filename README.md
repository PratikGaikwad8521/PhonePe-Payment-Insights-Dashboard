# PhonePe Digital Payments & User Behavior Analytics

An interactive Power BI business intelligence solution analyzing **300,000 digital payment transactions** worth **₹3.47B** across **~108,000 users**. Built with a star-schema data model and custom DAX time-intelligence calculations to evaluate transaction success rates, service-level revenue drivers, and demographic adoption gaps.

---

## Business Problem & Objectives
Digital payment platforms process high volumes of daily micro- and macro-transactions across diverse financial services. This project answers four core business questions:
1. **Transaction Health & Growth:** How are transaction volume, monetary value, and payment success rates trending month-over-month?
2. **Revenue Concentration:** Which financial services (Loans, Insurance, Money Transfer, Recharge & Bills) drive the highest transaction value?
3. **Demographic Adoption:** Which age cohorts generate the most platform activity, and where do untapped growth opportunities exist?
4. **Usage Timing:** How does customer payment behavior differ between weekdays and weekends?

---

## Data Architecture & Modeling
The report is built on a **Star Schema** in Power BI connecting two fact/dimension tables with a dedicated DAX calendar table and centralized measures table:

* **`All_Transactions` (Fact Table — ~300K rows):** `Transaction_ID`, `User_ID`, `Amount`, `Service`, `Service Type`, `Payment_Status`, `Reason`, `Date`
* **`All_Users` (Dimension Table — ~108K rows):** `User_ID`, `Name`, `Age`, `Age Segment`, `Join_Date`
* **`Date_Table` (Calculated DAX Table):** Built using `CALENDAR()` and `ADDCOLUMNS()` with `Year`, `Quarter`, `Month`, `Month No.`, `Weekday`, `Day No.`, and `Weekend/Weekday` flags
* **`Measures` Table:** Houses core KPIs including `Total Transaction`, `Total Transaction Value`, `Success Rate`, `Total Users`, `Total Trans MOM%`, and `Trans Value MOM%`

### Data Preparation (Power Query)
* Standardized inconsistent categorical labels across `Service`, `Service Type`, `Payment_Status`, and `Reason`.
* Validated data types, enforced date formatting, and removed duplicate/null entries.
* Engineered demographic cohorts (`Gen Z`, `Millennials`, `Gen X`, `Boomers`) for user-level segmentation.

---

## Dashboard Pages & Visuals
* **Executive Overview (`Page 1`):**
  * **KPI & Growth Cards:** Total Transactions, Total Transaction Value, Unique Users, Success Rate, plus Month-over-Month (`MoM%`) volume and value indicators.
  * **Dual-Axis Trend Line:** Compares monthly transaction count against total transaction value.
  * **Service Value Breakdown:** Column chart ranking transaction value across Loans, Insurance, Money Transfer, and Recharge & Bills.
  * **Demographic & Timing Splits:** Donut charts analyzing user contribution by Age Segment and transaction distribution across Weekdays vs. Weekends.
  * **Top Customers & Interactive Slicers:** Ranks top users by transaction value alongside dynamic `Month` and `Payment_Status` filters.
* **Custom Report Tooltips (`tooltip 1` & `tooltip 2`):** Hover-activated drill-down visuals breaking down transaction counts and values by granular `Service Type`.

---

## Key Analytical Findings
* **High Platform Reliability:** Processed **300K transactions** totaling **₹3.47B** with a **96% payment success rate**.
* **Lending Dominates Value:** **Loans** generate the largest share of transaction value, outperforming Insurance, Money Transfer, and Recharge & Bills.
* **Core Demographic Engine:** **Millennials and Gen X** account for **74.6%** of total transaction activity, highlighting strong growth potential among **Gen Z** and **Boomers**.
* **Workday Transaction Rhythm:** **71.6%** of transactions occur on weekdays compared to **28.4%** on weekends, indicating strong alignment with routine financial and work-week obligations.

---

## Repository Structure
* `PhonePe_Payment_Analytics_Dashboard.pbix` — Complete Power BI report, Power Query transformations, data model, and DAX measures
* `Phonepe-Final-Dataset.xlsx` — Cleaned multi-sheet source dataset
* `screenshots/` — Visual previews of the main dashboard and custom tooltips

---

## Tools Used
* **Power BI Desktop** (Power Query M, Data Modeling, DAX, Custom Tooltips, Interactive Reporting)
* **Microsoft Excel** (Source Data Storage & Validation)

---

## Connect With Me
- **GitHub:** https://www.linkedin.com/in/pratik-gaikwad-0b0448447/
- **LinkedIn:** https://github.com/PratikGaikwad8521
