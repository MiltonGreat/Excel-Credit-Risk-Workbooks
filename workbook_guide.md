# Workbook Guide

## Workbook 1: Counterparty Credit Review Workbook

### Tab: Counterparty Profile

This tab captures the basic information about the counterparty being assessed.

| Field | Description |
| :--- | :--- |
| Corporation | Legal name of the counterparty |
| Ticker | Stock ticker (if public) |
| CIK | SEC Central Index Key |
| SIC Code | Standard Industrial Classification code |
| Sector | Industry sector |
| Rating Agency | S&P, Moody's, Fitch, etc. |
| Rating | Credit rating (e.g., A-, BBB+) |
| Rating Date | Date of the rating |
| Binary Rating | 1 = investment grade, 0 = below investment grade |

### Tab: Ratio Analysis

This tab calculates and displays key financial ratios for the counterparty.

| Ratio Category | Ratios Included |
| :--- | :--- |
| **Liquidity** | Current Ratio |
| **Leverage** | Long-term Debt / Capital, Debt/Equity Ratio |
| **Profitability** | Gross Margin, Operating Margin, EBIT Margin, EBITDA Margin, Pre-Tax Profit Margin, Net Profit Margin |
| **Efficiency** | Asset Turnover, ROE, Return on Tangible Equity, ROA, ROI |
| **Cash Flow** | Operating Cash Flow Per Share, Free Cash Flow Per Share |

Each ratio has a formula, a peer median benchmark, and a commentary field for the analyst to explain the result.

### Tab: Peer Comparison

This tab compares the counterparty's ratios to a peer group.

| Feature | Description |
| :--- | :--- |
| Peer Median | Median ratio value for the peer group |
| Percentile Rank | Where the counterparty falls relative to peers |
| Visual Indicator | Conditional formatting: green (above median), yellow (near median), red (below median) |
| Commentary | Analyst notes on significant deviations |

---

## Workbook 2: Credit Limit & Exposure Monitor

### Tab: Exposure Register

This tab is the core register of counterparties and their exposure.

| Field | Description |
| :--- | :--- |
| Source ID | Unique counterparty identifier |
| Revenue | Counterparty revenue |
| Debt Ratio | Debt-to-equity or debt-to-assets ratio |
| Liquidity | Current ratio or similar liquidity measure |
| Credit Score | Internal or external credit score |
| Bankrupt | Binary flag (0 = no, 1 = yes) |
| Approved Limit | Maximum credit exposure approved |
| Current Exposure | Current outstanding exposure |
| Utilization | Current Exposure / Approved Limit |
| Status | Within limit / Approaching limit / Over limit |
| Review Flag | Yes/No based on utilization and risk factors |
| Commentary | Analyst notes |

### Tab: Escalation Dashboard

This tab summarizes the exposure register for management review.

| Feature | Description |
| :--- | :--- |
| Total Exposure | Sum of all current exposure |
| Total Approved Limit | Sum of all approved limits |
| Overall Utilization | Total Exposure / Total Approved Limit |
| Count by Status | Number of counterparties within, approaching, and over limit |
| Top 10 Exposures | Largest exposures by counterparty |
| Accounts Requiring Review | Filtered list of accounts flagged for review |
| Visual Indicators | Conditional formatting for over-limit (red) and approaching-limit (yellow) |

### Tab: Lookup Tables

This tab stores reference data used by the other tabs.

| Lookup Table | Purpose |
| :--- | :--- |
| Limit Tiers | Defines limit ranges by counterparty tier (e.g., Tier 1: $10M+, Tier 2: $5M–$10M) |
| Escalation Thresholds | Defines utilization thresholds for escalation (e.g., 80% = watch, 100% = escalate) |
| Review Cadence | Defines how often each tier should be reviewed (e.g., monthly, quarterly) |
