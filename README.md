# UPI Digital Payments Analytics | India 2016-2026

An end-to-end data analytics project analyzing 10 years of India's UPI payment ecosystem using Python, SQL, MySQL, and Power BI — data sourced directly from NPCI and Kaggle.

---

## Project Overview

This project answers key business questions about India's digital payment revolution:
- How has UPI grown from 0 to 22 Billion monthly transactions?
- Which app dominates UPI — PhonePe, Google Pay or Paytm?
- Why is average transaction value declining despite volume growth?
- Which months consistently peak every year?

---

## What Makes This Project Different

- **Real government data** — sourced directly from NPCI's official statistics portal
- **10 years of data** — April 2016 to April 2026
- **India specific** — not a generic dataset, tells India's fintech story
- **Two data sources combined** — Kaggle historical data + manual NPCI downloads for recent months

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python (Pandas, NumPy) | Data cleaning and feature engineering |
| MySQL | Data storage and SQL analysis |
| Power BI | Interactive dashboard |
| Jupyter Notebook | Development environment |

---

## Dataset

- **Source 1:** [UPI Transaction Monthly Data — Kaggle](https://www.kaggle.com/datasets/syedahmadrayyan/upi-transaction-monthly-data-india-20162025) — April 2016 to August 2025
- **Source 2:** NPCI Official Statistics Portal (npci.org.in) — September 2025 to April 2026
- **Tables created:** upi_master (120 rows), app_market_share (21 rows)

---

## Data Cleaning (Python)

- Combined Kaggle historical data with 7 manually downloaded NPCI Excel files
- Extracted monthly totals from app wise NPCI Excel files using automated loop
- Calculated MOM growth for newly added months using pct_change()
- Replaced infinity values caused by zero division in early months
- Extracted PhonePe, Google Pay, Paytm market share from each monthly file
- Added Year, Quarter, Month dimensions for time series analysis
- Converted volumes to Billions and values to Lakh Crores for readability

---

## SQL Analysis

Written in MySQL covering 3 complexity levels:

**Basic**
- Overall KPIs — total volume, value, peak month
- Yearly growth summary
- Monthly seasonality patterns

**Intermediate**
- Demonetization impact — Nov-Dec 2016 spike
- COVID impact — 2019 to 2021 monthly analysis
- App market share — PhonePe vs Google Pay vs Paytm
- Banks growth on UPI ecosystem

**Advanced (Window Functions)**
- Year over year growth rate using LAG() OVER()
- Average transaction value trend by year
- All time record months ranking

---

## Key Insights

1. **₹107 Lakh Crore** processed through UPI since launch — larger than India's annual GDP
2. **Demonetization Nov 2016** caused 586% spike in Dec 2016 — permanent inflection point
3. **COVID Apr 2020** caused -19.83% dip but acted as long term accelerator — 70% growth by Dec 2020
4. **Avg transaction value fell from ₹2,648 to ₹1,317** — UPI now used for chai, autos, groceries
5. **PhonePe holds 52-53% market share** — nearly double Google Pay at 38-40%
6. **Paytm recovering** — from 8.1% to 9.1% after RBI action in 2024
7. **April is peak month** every year — financial year start drives insurance, tax, investment payments
8. **Banks on UPI grew from 21 to 688** — 33x ecosystem expansion in 9 years

---

## Business Recommendations

1. **Target April for product launches** — highest UPI activity, maximum payment transaction visibility
2. **Google Pay needs differentiation** — losing market share to PhonePe consistently, gap widening
3. **Rural expansion opportunity** — bank count growth from 2022 suggests rural infrastructure ready for UPI push
4. **Micro-transaction focus** — declining avg value signals UPI becoming everyday utility, products should target sub ₹500 transactions

---

## Dashboard Preview

[View Dashboard PDF](UPI_Dashboard.pdf)

---

## Project Structure

- `upi_cleaning.ipynb` — Python data cleaning and feature engineering
- `UPI_Dashboard.pbix` — Power BI dashboard file
- `UPI_Dashboard.pdf` — Dashboard export
- `README.md` — Project documentation

---

## How to Run

1. Download Kaggle dataset from link above
2. Download recent months from npci.org.in → Products → UPI → Ecosystem Statistics → UPI Apps tab
3. Place all files in project folder
4. Run `upi_cleaning.ipynb` in Jupyter Notebook
5. Load cleaned CSVs into MySQL database `upi_analysis`
6. Open `UPI_Dashboard.pbix` in Power BI Desktop
