# Quarterly Client Plan Performance Report
### Q1 2026 | ERISA 401(k) & Defined Benefit Pension Plan | $4.86B AUM

---

## Business Problem

Plan sponsors of large ERISA-governed retirement plans — 401(k) and Defined Benefit pension plans — require regular, accurate, and audit-ready performance reporting from their fund administrators. These reports serve multiple purposes: informing investment committee decisions, satisfying regulatory requirements (including Form 5500 annual filings), and providing transparency to plan participants.

Producing these reports requires fund analysts to aggregate monthly return data across all plan investment options, benchmark each fund's performance against its respective index, verify income accruals and postings, reconcile exception activity, and present findings in a format suitable for plan sponsors and compliance teams.

This project simulates the complete Q1 2026 client reporting workflow for a $4.86B ERISA plan with 6 investment options, 4,820 participants, and a mix of Defined Contribution and Defined Benefit structures.

---

## Scope

| Attribute | Detail |
|---|---|
| Plan Type | ERISA 401(k) & Defined Benefit Pension |
| Reporting Period | Q1 2026 (January 1 – March 31, 2026) |
| Total AUM | $4.86B |
| Plan Participants | 4,820 |
| Funds Covered | 6 (Mutual, Separately Managed, Collective, Commingled) |
| Benchmarks Used | S&P 500, Russell 1000, Russell 2000, Bloomberg Aggregate |
| Regulatory Filing | Form 5500 Schedule of Assets |

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Microsoft Excel | Monthly performance data, benchmark comparison, income summary, 5500 schedule |
| Microsoft PowerPoint | Client-facing quarterly report presentation |
| Python (openpyxl) | Automated Excel workbook generation |
| Python (python-pptx) | Automated PowerPoint generation |

---

## Deliverables

### 1. Excel Workbook — `Client_Monthly_Report_Q1_2026.xlsx`

Four-tab client-ready performance workbook:

| Tab | Content |
|---|---|
| Plan Summary | KPI dashboard — AUM, weighted return, benchmark return, active return, fund-level performance table with outperform/underperform status |
| Monthly Returns Detail | Side-by-side fund vs benchmark returns for January, February, and March — color-coded by outperformance |
| Income & Accruals | Quarterly dividend and coupon income by fund, accrual verification status, exception notation |
| 5500 Reporting Data | Form 5500 Schedule of Assets — BOY value, contributions, earnings, distributions, EOY value, % of plan assets |

### 2. PowerPoint Presentation — `Client_Report_Q1_2026.pptx`

Six-slide client-facing quarterly report:

| Slide | Content |
|---|---|
| 1 | Title — plan name, period, AUM, participants, confidentiality notice |
| 2 | Plan Overview — KPIs and fund-level performance summary table |
| 3 | Fund Performance Detail — monthly fund vs benchmark returns for all 6 funds |
| 4 | Income & Accruals Summary — quarterly income by fund, accrual status |
| 5 | Exception Resolution Summary — all 4 exceptions flagged and resolved |
| 6 | Outlook & Next Steps — Q2 priorities and Q1 performance highlights |

---

## Solution Walkthrough

### Step 1 — Monthly Return Aggregation & Benchmarking
Compiled monthly fund returns for January, February, and March 2026 across all 6 funds. Each fund was benchmarked against its designated index:

| Fund | Benchmark | Q1 Return | Benchmark | Active Return |
|---|---|---|---|---|
| Alpha Growth Fund | S&P 500 | 7.51% | 6.98% | +0.53% |
| Beta Bond Fund | Bloomberg Aggregate | 3.56% | 3.28% | +0.28% |
| Gamma Balanced Fund | S&P 500 | 6.58% | 6.98% | -0.40% |
| Delta Large Cap Fund | Russell 1000 | 4.85% | 4.56% | +0.29% |
| Epsilon Small Cap Fund | Russell 2000 | 10.92% | 10.23% | +0.69% |
| Zeta Income Fund | Bloomberg Aggregate | 3.48% | 3.28% | +0.20% |

**Plan-level weighted return: +2.18% vs benchmark +1.97% — active return of +0.21%**

### Step 2 — Income & Accruals Verification
Reconciled quarterly dividend and coupon income postings against expected amounts for all 6 funds. One accrual discrepancy was identified and corrected:

- **Beta Bond Fund (TLT Coupon — March):** Posted $5,345 vs expected $5,570. Incorrect coupon rate applied. Reposted and verified prior to report finalization.

### Step 3 — Exception Resolution Summary
Carried forward the 4 exceptions identified during the March 31 reconciliation cycle — all resolved prior to NAV finalization and client report production:

- 2 price variances (TLT, IWM) — stale custodian prices corrected
- 1 cash break (Gamma Balanced) — pending dividend settlement confirmed
- 1 accrual error (Beta Bond TLT coupon) — incorrect rate reposted

**Resolution rate: 100% | Average resolution time: < 1 business day**

### Step 4 — Form 5500 Schedule of Assets
Compiled the annual Schedule of Assets for regulatory reporting:

| Metric | Total |
|---|---|
| Beginning of Year (BOY) Value | $4,137,175 |
| Contributions | $625,000 |
| Earnings | $312,718 |
| Distributions | $213,000 |
| End of Year (EOY) Value | $4,861,893 |

---

## Key Takeaways

- **4 of 6 funds outperformed** their respective benchmarks in Q1 2026 — Epsilon Small Cap Fund led with +0.69% active return and a 10.92% quarterly return
- **Gamma Balanced Fund underperformed** by -0.40% against the S&P 500 — flagged for investment committee review in Q2 outlook
- **Income accruals require monthly verification** — even a single incorrect coupon rate can cascade into NAV errors and client reporting discrepancies
- **Exception resolution speed is critical** — all 4 Q1 exceptions were resolved within 24 hours, ensuring NAV finalization and report delivery remained on schedule
- **Form 5500 preparation** requires a clean, auditable data trail from the beginning of plan year — reinforcing the importance of daily reconciliation discipline throughout the year

---
