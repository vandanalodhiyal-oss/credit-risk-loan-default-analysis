# Credit Risk & Loan Default Analysis

An end-to-end credit risk analytics project evaluating **25,000 retail loan applications** (`₹396.14 Cr` total loan demand) to identify high-risk borrower segments, measure default exposure, and strengthen underwriting rules.

## Tools & Workflow
* **Google Sheets / Excel:** Data cleaning, median imputation for missing values, feature engineering (`Existing FOIR %`, `CIBIL Risk Tier`, `Income Bracket`, `Age Group`, `Loan Status`), and baseline KPI validation.
* **Power BI Desktop:** Built an interactive 3-page dark FinTech dashboard powered by **18 custom DAX measures**, dynamic slicers, bookmark reset buttons, and a custom JSON theme.

## Key Portfolio Metrics
* **Total Applicants:** 25,000 (`₹396.14 Cr` Total Loan Demand)
* **Default Loans:** 13 (`0.05%` Default Rate | `₹19.09 L` Default Exposure)
* **Borrower Health:** Avg CIBIL Score `615` | Avg Existing FOIR `20.92%` | Avg Monthly Income `₹54.83K`
* **Risk Concentration:** `84.45%` of applicants fall in Subprime or High-Risk tiers; **10 of 13 defaults (~77%)** come from `CIBIL < 680`.

## Dashboard Pages
1. **Overview:** Executive KPIs, loan demand by purpose, collateral split (`21.86%` Yes vs `78.14%` No), and default trends across CIBIL tiers and city tiers.
2. **Borrower Risk:** Debt burden (`FOIR %`) and loan ticket analysis across income brackets, age groups, CIBIL tiers, and employment types.
3. **Watchlist:** Granular audit table with conditional status alerts (`Default` in red, `Paid` in green) and actionable recovery insights.

### 1. Executive Overview
![Overview Page](overview.jpeg)

### 2. Borrower Risk & Debt Behavior
![Borrower Risk Page](borrower_risk.jpeg)

### 3. High-Risk Watchlist
![Watchlist Page](watchlist.jpeg)

## Business Recommendations
1. **Mandatory Collateral for CIBIL < 680:** Require security/collateral for Subprime and High-Risk applicants to contain ~77% of default volume.
2. **Strict FOIR < 45% Cap:** Reject or cap loan amounts if existing + new EMI obligations exceed 45% of monthly income.
3. **Risk-Based Pricing:** Apply tiered interest rates on unsecured loans (`~78%` of the portfolio) to offset default risk.

