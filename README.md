# Bank Loan Data Insights Dashboard 🏦📊

**Advanced Bank Loan Data Analysis: Empowering Decision-Making through Dynamic Insights**

An interactive Power BI dashboard built for Oakwood State Bank to analyze loan applications, lending performance, and borrower behavior — enabling data-driven credit and portfolio decisions.

---

## 📌 Problem Statement

Traditional loan reporting methods lack the depth and interactivity needed to derive meaningful insights from lending data. This project addresses that gap by building a suite of interconnected, dynamic dashboards that give decision-makers a holistic view of lending operations, borrower demographics, and loan performance metrics.

## 🎯 Objective

Design and build a multi-page Power BI report that surfaces actionable KPIs — loan volume, funded amount, amount received, interest rate, and debt-to-income ratio — while allowing drill-down analysis by state, grade, term, purpose, employment length, and home ownership.

---

## 🗂️ Dataset

**File:** `financial_loan_Oakwood_State_Bank.csv`
~38,576 loan records with the following fields:

| Field | Description |
|---|---|
| `id`, `member_id` | Unique loan / borrower identifiers |
| `issue_date`, `last_payment_date`, `next_payment_date`, `last_credit_pull_date` | Key loan lifecycle dates |
| `loan_amount`, `installment`, `int_rate`, `total_payment` | Loan financial terms |
| `loan_status` | Fully Paid / Charged Off / Current |
| `grade`, `sub_grade` | Credit risk grading (A–G) |
| `term` | 36 or 60 months |
| `purpose` | Reason for loan (debt consolidation, credit card, etc.) |
| `emp_length`, `emp_title`, `annual_income` | Borrower employment profile |
| `home_ownership`, `address_state` | Borrower demographics |
| `dti` | Debt-to-Income ratio |
| `application_type`, `verification_status`, `total_acc` | Application metadata |

---

## 📊 Dashboard Pages

### 1. Summary
High-level KPI overview with MTD (Month-to-Date) and MoM (Month-over-Month) trends:

| KPI | Total | MTD | MoM |
|---|---|---|---|
| Total Loan Applications | 38.6K | 4.3K | +6.9% |
| Total Funded Amount | $435.8M | $54.0M | +13.0% |
| Total Amount Received | $473.1M | $58.1M | +15.8% |
| Average Interest Rate | 12.0% | 12.4% | +3.5% |
| Average DTI | 13.3% | 13.7% | +2.7% |

**Good vs. Bad Loan classification:**
- ✅ **Good Loans (86.2%)** — 33.2K applications, $370.2M funded, $435.8M received
- ⚠️ **Bad Loans (13.8%)** — 5.3K applications, $65.5M funded, $37.3M received

Also includes a **Loan Status** breakdown table (Fully Paid / Charged Off / Current) with funded amount, received amount, interest rate, and DTI per status.

### 2. Overview
Visual, trend-based analysis of loan applications:
- Monthly application trend (Jan–Dec)
- Applications by U.S. state (map)
- Applications by loan term (36 vs. 60 months)
- Applications by employee length (< 1 year to 10+ years)
- Applications by purpose (debt consolidation, credit card, home improvement, etc.)
- Applications by home ownership (Rent, Mortgage, Own)

### 3. Details
Row-level loan detail table — ID, purpose, home ownership, grade/sub-grade, issue date, funded amount, interest rate, installment, and received amount — for granular, filterable drill-down.

All pages share interactive slicers for **State**, **Grade**, and **Good vs. Bad Loan**.

---

## 🧮 Key DAX Measures

- `total_loan_appl`, `MTD_loan_appl`, `MOM_loan_appl`
- `total_funded_amt`, `MTD_funded_amt`, `MOM_funded_amt`
- `total_received_amt`, `MTD_received_amt`, `MOM_received_amt`
- `avg_interest_rate`, `MTD_interest_rate`, `MOM_interest_rate`
- `avg_DTI`, `MTD_avg_DTI`, `MOM_avg_DTI`
- `good_loan_appl` / `bad_loan_appl`, `good_loan_funded_amt` / `bad_loan_funded_amt`, `good_loan_received_amt` / `bad_loan_received_amt`, `good_loan_per` / `bad_loan_per`

---

## 🛠️ Tech Stack

- **Power BI Desktop** — data modeling, DAX, visualization
- **Power Query** — data cleaning and transformation
- **DAX** — MTD/MoM time intelligence and KPI measures

---

## 📁 Repository Contents

| File | Description |
|---|---|
| `bank_loan_data_insights.pbix` | Power BI report file |
| `financial_loan_Oakwood_State_Bank.csv` | Source dataset |
| `analytical_BI_report.pdf` | Written analysis report |
| `Bank_Loan_Report.pptx` | Presentation summary of findings |

---

## 🚀 How to Use

1. Open `bank_loan_data_insights.pbix` in **Power BI Desktop**.
2. Use the **State**, **Grade**, and **Good vs. Bad Loan** slicers to filter the view.
3. Navigate between **Summary**, **Overview**, and **Details** pages using the left-hand nav buttons.

---

## 💡 Key Insights

- 86.2% of loans issued are classified as **Good Loans**, indicating a healthy overall portfolio.
- **Debt consolidation** is by far the leading loan purpose (~18K applications).
- **36-month terms** dominate (73.2%) over 60-month terms (26.8%).
- Loan applications show a consistent upward trend across the year, growing from 2.3K in January to 4.3K in December.
- **California** stands out with the highest volume of loan applications by state.

---

## 👤 Author

**Krish Kumawat**
Data Analyst | Jaipur, Rajasthan
📧 kumawatkrish006@gmail.com
