# Methodology Notes

## Counterparty Credit Review Workbook

### Ratio Selection
The ratios were selected to cover the five standard categories of financial analysis:
liquidity, leverage, profitability, efficiency, and cash flow. This mirrors the
approach used by credit rating agencies and commercial banks.

### Peer Comparison Method
The peer comparison uses the median ratio of the peer group as the benchmark.
The counterparty's percentile rank is calculated using the PERCENTRANK function.
Conditional formatting flags ratios that are significantly above or below the
peer median (green, yellow, red).

### Data Sources
The sample data in this workbook is drawn from public financial statements and
credit rating agency data. It is illustrative.

## Credit Limit & Exposure Monitor

### Exposure Register Design
The register is designed to be the single source of truth for counterparty exposure.
Each counterparty has an approved limit, a current exposure, and a calculated
utilization. The status field is calculated using IF formulas based on utilization
thresholds defined in the Lookup Tables tab.

### Escalation Logic
Accounts are flagged for review when utilization exceeds the watch threshold
(default 80%) or when the counterparty has a high risk score. The escalation
dashboard summarizes the flagged accounts for management review.

### Lookup Tables
Thresholds and tiers are stored in dedicated lookup tables so they can be updated
without changing formulas. This is a design choice to support maintainability and
auditability.
