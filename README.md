# Retail Bank Credit Risk & Portfolio Analysis

An end-to-end Power BI, Power Query, and DAX portfolio project analyzing 100,000 retail loans and 150,000 repayment installments across 40,000 customers in 4 Indian regions. The project evaluates loan disbursement volume, borrower credit quality (FICO), default exposure across occupations, and EMI collection efficiency to generate actionable credit underwriting and risk-mitigation recommendations.

## 📑 Table of Contents

- [About This Project](#about-this-project)
- [Problem Statement](#problem-statement)
- [Business Questions](#business-questions)
- [Dataset Overview](#dataset-overview)
- [Project Structure](#project-structure)
- [Methodology](#methodology)
- [Dashboard Preview](#dashboard-preview)
- [Key Findings](#key-findings)
- [Overall KPI Summary](#overall-kpi-summary)
- [Business Recommendations](#business-recommendations)
- [Technical Specifications](#technical-specifications)
- [Limitations](#limitations)
- [Author](#author)

---
## About This Project

This project simulates an executive credit risk and collections analytics workflow for an Indian retail bank. Using a normalized 3-table relational star schema (Customers, Loans, and Repayments), the solution transforms raw, uncleaned banking records into a 2-page interactive Power BI executive report covering Portfolio & Credit Risk and Repayment & Collection Performance.

---
## Problem Statement

Retail lending portfolios face a dual challenge: scaling high-value loan disbursements while minimizing Non-Performing Assets (NPAs) and EMI delinquencies. Without segmented visibility into borrower occupations, credit tiers, and product-level repayment behavior, credit teams struggle to identify which segments drive disproportionate default risk and late payments.

## Business Questions

1. Portfolio Composition: Which loan categories and geographic regions drive the largest share of total loan volume (₹223.83B)?
2. Default Risk Drivers: How does the bank-wide 4.0% default rate vary across borrower occupations (Business, Self-Employed, Salaried, Professional) and loan products?
3. Credit Quality & Pricing: What is the average borrower credit profile (FICO Score) and interest rate across active vs. closed/defaulted loans?
4. Collection Efficiency: What percentage of scheduled EMI installments (150K records / ₹7.63B billed) are collected on time versus delayed or missed?
5. Delinquency Hotspots: Which loan types and customer segments exhibit the lowest payment collection rates and highest missed-payment volumes?

---
## Dataset Overview

The dataset consists of **290,000 total records** structured across three related CSV tables:

| Table Name | Row Count | Granularity | Key Fields |
| :--- | :--- | :--- | :--- |
| `customers.csv` | 40,000 | 1 row per customer | `Customer_ID` (PK), `Full_Name`, `Age`, `Gender`, `Region`, `City`, `Occupation`, `Annual_Income_INR`, `FICO_Score` |
| `loans.csv` | 100,000 | 1 row per loan account | `Loan_ID` (PK), `Customer_ID` (FK), `Loan_Type`, `Disbursement_Date`, `Loan_Amount_INR`, `Interest_Rate`, `Tenure_Months`, `Loan_Status` |
| `repayments.csv` | 150,000 | 1 row per EMI installment | `Payment_ID` (PK), `Loan_ID` (FK), `Due_Date`, `Payment_Date`, `EMI_Amount_INR`, `Payment_Status` |


---
## Project Structure

```text
Indian_Retail_Bank_Analysis/
├── data/
│   ├── customers.csv
│   ├── loans.csv
│   └── repayments.csv
├── dashboard/
│   └── Retail_Bank_Credit_Risk_Analysis.pbix
├── images/
│   ├── page1_portfolio_risk.png
│   ├── page2_repayments_collections.png
│   └── data_model_star_schema.png
└── README.md
```
---
## Methodology

1. Data Cleaning & Transformation (Power Query):
	• Standardized inconsistent casing and trimmed leading/trailing whitespace across Region fields (Text.Trim, Text.Proper).
	• Imputed missing Occupation entries (~2%) as "Unknown" to preserve customer-level joins.
	• Standardized mixed date formats (DD/MM/YYYY vs. YYYY-MM-DD) in Disbursement_Date and removed duplicate loan rows.
	• Corrected negative sign anomalies in EMI_Amount_INR and validated NULL payment dates on "Missed" installments.
2. Star-Schema Data Modeling:
	• Established single-direction 1-to-Many relationships: customers[Customer_ID] (1) → loans[Customer_ID] (*) and loans[Loan_ID] (1) → repayments[Loan_ID] (*).
3. DAX Feature Engineering:
	• Created custom DAX measures for Default Rate, Payment Collection Rate, Average Interest Rate, High Risk Loans, and Scheduled EMI Amount, plus calculated columns for FICO Credit Tiers.
4. Interactive Dashboard Design:
	• Designed a cohesive 2-page report with custom page navigation buttons, dynamic City slicers, and standardized color encoding for risk and repayment statuses.

---
## Dashboard Preview


Page 1: Retail Bank Credit Risk & Portfolio Analysis
<img width="1321" height="743" alt="image" src="https://github.com/user-attachments/assets/7b01659b-3bd3-40a7-bf83-8b1c82f68d09" />



Page 2: Retail Bank Repayment & Collection Performance
<img width="1317" height="737" alt="image" src="https://github.com/user-attachments/assets/84090691-cd5d-4889-bfb1-8fe6d616bfe8" />



---
## Key Findings


- **Home Loans Anchor Portfolio Volume:** Home Loans account for **`₹130.76B`** (`~58.4%` of the total `₹223.83B` loan book) across `29,800` loans while maintaining a low **`3.0%`** default rate.
- **Elevated Risk in Business & Personal Lending:** **Business** applicants carry the highest default rate at **`5.9%`** (nearly `1.5x` the `4.0%` bank-wide average), followed by **Self-Employed** borrowers at **`4.4%`**. By product, both **Business Loans** and **Personal Loans** record **`5.4%`** default rates.
- **Strong Regional Balance Outside East:** **West** (`₹63B`), **North** (`₹62B`), and **South** (`₹60B`) contribute evenly to loan disbursements, while **East** (`₹39B`) represents a potential regional growth market.
- **High Overall Collection Efficiency (`93.73%`):** Across `150,000` tracked installments (`₹7.63B` scheduled EMI), **`77.34%` (`116K`)** were paid on time, **`16.40%` (`25K`)** were paid late, and **`6.27%` (`9K`)** were missed.
- **Product-Level Collection Variance:** **Education Loans** achieve the highest collection rate (**`94.54%`**), whereas **Personal Loans** (`92.78%`) and **Business Loans** (`93.02%`) show the highest delinquency pressure.

---
## Overall KPI Summary

| Metric | Value | Scope |
| :--- | :--- | :--- |
| **Total Customers** | 40,000 | Active retail borrower base |
| **Total Loans** | 100,000 | Historical & active loan accounts |
| **Active Loans** | ~60,570 (`₹136B`) | `60.57%` of total portfolio value |
| **Total Loan Amount** | ₹223.83 Billion | Total disbursed principal |
| **Average Loan Amount** | ₹2.24 Million | Portfolio-wide mean ticket size |
| **Average FICO Score** | 703.43 | Near-Prime / Prime portfolio average |
| **Average Interest Rate** | 13.39% | Portfolio-wide weighted mean rate |
| **Default Rate** | 4.0% (`₹8B` exposure) | `3.64%` of total portfolio value |
| **Total Repayments Tracked** | 150,000 | Active billing cycle installments |
| **Scheduled EMI Amount** | ₹7.63 Billion | Total billed EMI across tracked cycle |
| **Payment Collection Rate** | 93.73% | On-Time (`116K`) + Late (`25K`) installments |
| **Missed Payments** | 9,000 (`6.27%`) | Delinquent installments requiring follow-up |

---

## Business Recommendations

1. Tighten Underwriting for Business & Personal Loans: Introduce stricter Debt-to-Income (DTI) caps and secondary income verification for Business (5.9% default) and Self-Employed (4.4% default) applicants, where default risk exceeds the 4.0% benchmark.
2. Deploy Early-Warning Collection Nudges for Personal Loans: Because Personal Loans exhibit both high default (5.4%) and the lowest collection rate (92.78%), implement automated SMS/WhatsApp reminders 3 days prior to Due_Date for borrowers with FICO < 650.
3. Expand Home & Education Loan Acquisition in East Region: Leverage the low 3.0% default rate of Home and Education loans to run targeted cross-sell campaigns in the under-penetrated East region (₹39B).

---
## Technical Specifications

- **BI & Visualization:** Microsoft Power BI Desktop
- **ETL & Data Cleaning:** Power Query (M Language)
- **Analytics & Calculations:** DAX (Data Analysis Expressions)
- **Data Modeling:** Star Schema (`1:N` unidirectional relationships)
- **Data Storage:** CSV Flat Files (`customers.csv`, `loans.csv`, `repayments.csv`)

---

## Limitations

- **Synthetic Dataset:** All customer, loan, and repayment records are synthetically generated for analytical demonstration and do not represent actual customer data from a financial institution.
- **Repayment Billing Window:** The `repayments.csv` table (`150K` rows) captures recent scheduled billing installments (`₹7.63B`) rather than the full multi-year amortization schedule across all `100K` loans.
rows) captures recent scheduled billing installments (₹7.63B) rather than the full multi-year amortization schedule across all 100K loans.

---
## Author

Yash Shrivastava

