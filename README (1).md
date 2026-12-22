# IFRS 15 Deferred Revenue Schedule: HMO Contracts for a Diagnostic Laboratory

An Excel model that shows how a medical laboratory (Tee Diagnostics, a fictional lab) should account for annual, prepaid contracts from Health Maintenance Organisations (HMOs) under **IFRS 15, Revenue from Contracts with Customers**.

The workbook takes 10 HMO contracts and turns them into:
- a month-by-month deferred revenue schedule
- a roll-forward of the contract liability
- journal entries
- a chart showing how the balance moves through the year

All five sheets are linked. Change one contract input and every schedule, total and chart updates.

> All company names, HMOs and figures are fictional and for illustration only.

---

## The business problem

In Nigeria, many diagnostic laboratories serve patients through HMOs. A common arrangement works like this:

- The HMO pays the lab **once a year, in advance**.
- In return, the lab tests the HMO's enrollees for the **next 12 months**.

The cash arrives at the start, but the lab provides the service over the whole year. If the lab booked the full payment as revenue when the cash arrived, it would:
- overstate revenue and profit in the month of payment
- understate them in every month that follows
- hide a real obligation: the lab still owes a year of service

IFRS 15 deals with this by treating the payment as a **contract liability (deferred revenue)**. The liability is released to revenue as the service is delivered. This model shows exactly how.

---

## How the model applies the IFRS 15 five-step model

| IFRS 15 step | Application in this model |
|---|---|
| **1. Identify the contract** | Each HMO agreement is a contract with a customer, with clear rights, payment terms and commercial substance. |
| **2. Identify the performance obligations** | One obligation: to stand ready to test the HMO's enrollees throughout the contract year. |
| **3. Determine the transaction price** | Annual payment = enrollees covered × agreed annual fee per enrollee. |
| **4. Allocate the transaction price** | With one performance obligation, the whole price goes to it. |
| **5. Recognise revenue as the obligation is satisfied** | The HMO benefits from the lab's readiness every day, so the obligation is satisfied **over time** (IFRS 15.35(a)). Revenue is recognised evenly over the year (a time-elapsed measure of progress): one twelfth a month. |

---

## Key assumptions

1. The HMO pays the lab once a year, in advance, to cover laboratory tests for its enrollees for the next 12 months.
2. When the payment is received, the lab has not yet done the work. The payment is recorded as **deferred revenue, a liability**: the lab owes 12 months of service.
3. The lab must stand ready to test enrollees every day of the year, however many tests are actually done. The payment is therefore earned **evenly: one twelfth each month**.
4. Each month, one twelfth of the annual payment moves out of deferred revenue and into revenue.
5. Contracts start on the first day of a month, so every month of cover is a full month.
6. Deferred revenue at year end = **months paid for but not yet served × monthly revenue**.
7. If an HMO paid per test instead (fee-for-service), there would be no deferred revenue. Revenue would be recognised as each test is performed.
8. No VAT is applied to the HMO payments, to keep the illustration simple.

---

## Workbook structure

File: `PROJECT-DEFERRED_REVENUE.xlsx`

| # | Sheet | Purpose |
|---|---|---|
| 1 | **Policy&Assumptions** | Lab name, financial year dates, contract-year length and the IFRS 15 accounting policy in plain language |
| 2 | **Contract** | Data entry for the 10 HMO contracts, plus each contract's annual payment, end date, monthly revenue, opening balance, 2026 movement, closing balance and a direct-calculation check |
| 3 | **Monthly-schedule** | For each contract, month by month: (A) payments received, (B) revenue earned and (C) deferred revenue left at month end |
| 4 | **Deferred revenue rollover** | Portfolio totals each month (opening + payments − revenue = closing), plus the bar chart |
| 5 | **Journal entry** | Monthly double entries for payments received and revenue recognised |

---

## How the calculations work

Each formula is written so its logic can be read in plain language.

| Calculation | Logic | Example formula |
|---|---|---|
| Annual payment | Enrollees × fee per enrollee | `=D5*C5` |
| Contract end date | Start date + contract length − 1 day | `=EDATE(E5,F5)-1` |
| Monthly revenue | Annual payment ÷ months in a contract year | `=G5/'Policy&Assumptions'!$E$7` |
| Payment in a month | If the month falls within the contract **and** is 0, 12 or 24 months after the start, the annual payment is received | `=IF(AND(G$3>=$C4,G$3<=$D4),IF(MOD(DATEDIF($C4,G$3,"m"),12)=0,$E4,0),0)` |
| Revenue in a month | If the month falls within the contract, one month's revenue is earned | `=IF(AND(G$17>=$C18,G$17<=$D18),$F18,0)` |
| Deferred revenue balance | Last month's balance + payments − revenue | `=G33+H4-H18` |
| Opening balance (1 Jan) | Paid before the year − earned before the year | `=K5-M5` |

**Journal entries**

```
When the HMO pays:       Dr Bank                Cr Deferred revenue
Each month of cover:     Dr Deferred revenue    Cr Revenue – HMO contracts
```

---

## Illustrative results (financial year 2026)

| Deferred revenue roll-forward | ₦ |
|---|---|
| Opening balance, 1 January 2026 | 82,716,667 |
| Add: annual payments received from HMOs | 323,300,000 |
| Less: revenue recognised | (271,833,333) |
| **Closing balance, 31 December 2026** | **134,183,333** |

What the results show:
- **Cash received is not revenue earned.** In 2026 the lab collected ₦51.5m more than it earned. That difference is the increase in its obligation to provide future service.
- **The balance swings with payment dates.** It peaks at ₦192.6m in July 2026, when Greenleaf Health renews and Lifespring starts, then falls as the service is delivered.
- **All of the year-end balance is current.** Each HMO pays only one year at a time, so the full closing balance will be recognised as revenue within 12 months.

![Deferred revenue movement](images/deferred_revenue_chart.png)

*Each month the chart shows the opening balance, HMO payments received, revenue earned and the closing balance.*

---

## Built-in checks

- **Two routes to the same answer:** for every contract, the closing balance from the roll-forward (Contract, column Q) is compared with a direct calculation, months paid but unserved × monthly revenue (column S). The difference column (T) is zero for all 10 contracts.
- **Portfolio ties to the contracts:** the rollover closing balance at 31 December (₦134,183,333) equals the total of block C on the Monthly-schedule and the Contract sheet total.

---

## Why this matters

- **Accurate profit reporting.** Revenue follows the service delivered, not the timing of cash.
- **A true picture of obligations.** The balance sheet shows the service the lab still owes to HMOs.
- **Disclosure support.** The roll-forward provides the figures IFRS 15 asks for:
  - the movement in contract liabilities (IFRS 15.116–118)
  - revenue recognised in the year from the opening balance (IFRS 15.116(b))
- **Better management information.** It separates cash collected from revenue earned. That helps cash-flow planning, HMO renewal tracking and pricing decisions.
- **Audit readiness.** Each figure traces back to a contract input, with clear logic and checks an auditor can follow.

---

## Skills demonstrated

- Applying IFRS 15 (the five-step model, performance obligations satisfied over time, contract liabilities)
- Financial modelling in Excel: linked sheets, dynamic formulas (`EDATE`, `DATEDIF`, `MOD`, `INDEX`/`MATCH`), roll-forward schedules
- Model controls: an independent check on every closing balance, and the accounting policy written in plain language
- Translating a sector business model (Nigerian healthcare, labs and HMOs) into accounting treatment
- Data visualisation for financial reporting

---

## How to use the workbook

1. Download `PROJECT-DEFERRED_REVENUE.xlsx`.
2. On the **Contract** sheet, enter or change the inputs in columns A–F: contract ID, HMO name, enrollees, fee per enrollee, start date and contract length.
3. Every schedule, total, journal and the chart updates automatically.
4. Change the financial year dates on the **Policy&Assumptions** sheet to roll the model forward.

---

## Limitations and possible extensions

This is a teaching model, so it simplifies some things a real lab would meet:
- **Mid-month start dates:** recognise revenue daily instead of monthly.
- **Contract changes:** enrollee numbers change during the year, renewals come at a new price, and contracts end early.
- **Late or partial payments:** separate trade receivables from the contract liability.
- **Mixed arrangements:** contracts that combine a fixed annual fee with fee-for-service tests.
- **VAT and withholding tax:** the tax treatment of HMO payments.
- **Remaining performance obligations:** the IFRS 15.120 disclosure for multi-year contracts.

---

## Disclaimer

This project illustrates accounting principles for learning and portfolio purposes. It is not professional accounting, tax or audit advice. All names and figures are fictional.

---

## Author

**[Your name]**, [your title, e.g. Finance Analyst | Financial Modelling | IFRS]
[LinkedIn profile link] · [email, optional]
