# Data Dictionary

## Workbook 1: Counterparty Credit Review

| Field | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| Corporation | String | Legal name | American States Water Co. |
| Rating Agency | String | S&P, Moody's, Fitch | Standard & Poor's Ratings Services |
| Rating | String | Credit rating | A- |
| Rating Date | Date | Date of rating | 2010-07-30 |
| CIK | String | SEC Central Index Key | 1056903 |
| Binary Rating | Integer | 1 = investment grade, 0 = below | 1 |
| SIC Code | String | Industry classification | 4941 |
| Sector | String | Sector name | Utils |
| Ticker | String | Stock ticker | AWR |
| Current Ratio | Decimal | Current assets / current liabilities | 1.1507 |
| Long-term Debt / Capital | Decimal | Long-term debt / total capital | 0.4551 |
| Debt/Equity Ratio | Decimal | Total debt / total equity | 0.8847 |
| Gross Margin | Decimal | Gross profit / revenue | 77.623 |
| Operating Margin | Decimal | Operating income / revenue | 19.4839 |
| EBIT Margin | Decimal | EBIT / revenue | 19.4839 |
| EBITDA Margin | Decimal | EBITDA / revenue | 28.9834 |
| Pre-Tax Profit Margin | Decimal | Pre-tax income / revenue | 13.6093 |
| Net Profit Margin | Decimal | Net income / revenue | 8.3224 |
| Asset Turnover | Decimal | Revenue / total assets | 0.3173 |
| ROE | Decimal | Net income / shareholder equity | 8.1724 |
| Return On Tangible Equity | Decimal | Net income / tangible equity | 8.1978 |
| ROA | Decimal | Net income / total assets | 2.6385 |
| ROI | Decimal | Net income / invested capital | 4.453 |
| Operating Cash Flow Per Share | Decimal | Operating cash flow / shares | 1.9957 |
| Free Cash Flow Per Share | Decimal | Free cash flow / shares | -0.1333 |

## Workbook 2: Credit Limit & Exposure Monitor

| Field | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| source_id | String | Unique counterparty identifier | E00838 |
| src_revenue | Decimal | Counterparty revenue | 5295398 |
| src_debt_ratio | Decimal | Debt ratio | 0.33 |
| src_liquidity | Decimal | Liquidity ratio | 1.73 |
| src_credit_score | Integer | Credit score | 610 |
| src_bankrupt | Integer | Bankruptcy flag (0/1) | 0 |
| Approved Limit | Decimal | Maximum approved credit exposure | $10,000,000 |
| Current Exposure | Decimal | Current outstanding exposure | $7,500,000 |
| Utilization | Decimal | Current Exposure / Approved Limit | 75% |
| Status | Enum | Within limit / Approaching / Over | Approaching |
| Review Flag | Boolean | Yes/No | Yes |
