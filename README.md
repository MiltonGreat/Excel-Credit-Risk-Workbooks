# Excel-Based Credit & Operational Risk Workbooks

**Two practical Excel workbooks for credit assessment and exposure monitoring.**

## What This Is

This repository contains two Excel workbooks built to demonstrate practical credit risk and operational risk analysis:

1. **Counterparty Credit Review Workbook** — A structured credit assessment tool with counterparty profiling, financial ratio analysis, and peer comparison.
2. **Credit Limit & Exposure Monitor** — An exposure monitoring tool with a register of counterparties, limit utilization tracking, excess flagging, and an escalation dashboard.

These workbooks are designed to be used by a credit risk analyst or a first-line risk team. They are not theoretical exercises. They are tools that can be populated with real data and used to support credit decisions and monitoring.

## Why These Workbooks Matter

Credit risk analysis is not just about building models. It is about applying structured judgment to financial data: comparing ratios across peers, assessing counterparty creditworthiness, monitoring exposure against limits, and flagging exceptions for review. These workbooks demonstrate that discipline in a transparent, auditable format.

## Workbook 1: Counterparty Credit Review Workbook

**Purpose:** Assess the creditworthiness of a corporate counterparty using financial ratio analysis and peer benchmarking.

**Tabs:**
- **Counterparty Profile** — Basic information about the counterparty (name, sector, rating, ticker, CIK).
- **Ratio Analysis** — A structured set of financial ratios (liquidity, leverage, profitability, efficiency) with formulas and commentary fields.
- **Peer Comparison** — The counterparty's ratios compared to a peer group, with percentile ranking and visual indicators.

**What It Demonstrates:**
- Financial statement analysis
- Ratio calculation and interpretation
- Peer benchmarking methodology
- Structured credit assessment documentation

## Workbook 2: Credit Limit & Exposure Monitor

**Purpose:** Track credit exposure against approved limits, identify excesses, and flag accounts for review.

**Tabs:**
- **Exposure Register** — A register of counterparties with fields for approved limit, current exposure, utilization, and status.
- **Escalation Dashboard** — A summary view showing utilization by counterparty, excess flags, and accounts requiring review.
- **Lookup Tables** — Reference tables for limit tiers, escalation thresholds, and review cadence.

**What It Demonstrates:**
- Exposure monitoring and limit tracking
- Conditional formatting and data validation for exception flagging
- Dashboard design for management review
- Audit trail design (who reviewed what, when)

## Key Design Choices

| Choice | Why |
| :--- | :--- |
| **Formulas over hardcoded values** | Every calculated field uses formulas so the workbook updates when data changes. |
| **Data validation on input fields** | Prevents invalid entries and ensures data quality. |
| **Conditional formatting for exceptions** | Over-limit accounts are flagged in red; approaching-limit accounts in yellow. |
| **Separate lookup tables** | Thresholds and tiers are stored in dedicated tabs so they can be updated without changing formulas. |
| **Comment fields** | Each counterparty has a field for analyst commentary, creating an audit trail. |

## Limitations

These workbooks are portfolio demonstrations. The data is sample data. They are not production tools and have not been audited or validated for use in a regulated institution. The methodology is documented, but the workbooks are intended to demonstrate capability, not to serve as a compliance solution.

## How to Use This Repository

- Review the README and workbook guide to understand the structure.
- Download the workbooks and open them in Excel.
- Review the formulas, conditional formatting, and data validation rules.
- Use the screenshots in the `screenshots/` folder for a quick visual overview.

## About the Author

**Milton Wani** is a governance, risk, and controls professional based in Montreal, with a portfolio of credit risk, model risk, and AI governance artifacts. He holds a Masters of Public Administration and a Diploma in Public Accountancy, and is a CompTIA Security+ certification holder.

[LinkedIn] | [GitHub] | [Portfolio]
