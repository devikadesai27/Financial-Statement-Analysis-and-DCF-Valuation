# Financial Statement Analysis and DCF Valuation

### A Comparative Financial Analysis of Ulta Beauty, Sally Beauty Holdings and Bath & Body Works

**Tools:** Microsoft Excel  
**Industry:** Specialty Retail  
**Analysis Period:** FY2024–FY2026  

---

## 1. Project Overview

This project evaluates the financial performance, operational efficiency, financial stability and investment potential of three publicly traded companies in the specialty retail industry.

- Ulta Beauty (NASDAQ: ULTA)
- Sally Beauty Holdings (NYSE: SBH)
- Bath & Body Works (NYSE: BBWI)

The analysis combines financial statement analysis, financial ratio analysis, industry benchmarking, stock performance evaluation and discounted cash flow (DCF) valuation to support data-driven investment decisions.

The project was conducted in two phases. The first phase focused on comparing the financial performance of the three companies and identifying the strongest candidate for long-term investment. The second phase focused on estimating the intrinsic value of the selected company, Ulta Beauty, and determining whether its market price was justified by its financial fundamentals.

---

## 2. Executive Summary

Ulta Beauty emerged as the strongest candidate for further valuation due to its superior return on assets, efficient asset utilization and relatively low financial debt.

However, the discounted cash flow valuation indicated that Ulta Beauty was trading above its estimated intrinsic value under the assumptions used in the analysis.

| Key Valuation Metric | Result |
|---|---:|
| Estimated Intrinsic Value per Share | $398.64 |
| Market Price per Share | $657.96 |
| Difference per Share | $259.32 |
| Implied Downside | 39.41% |
| Weighted Average Cost of Capital | 8.65% |
| Terminal Growth Rate | 2.50% |
| Enterprise Value | $19.24 Billion |
| Equity Value | $17.61 Billion |
| Investment Recommendation | Wait for a Lower Entry Price |

The findings demonstrate that a financially strong company can still be an unattractive investment at its prevailing market price.

---

## 3. Business Objectives

The primary objectives of this project were to answer the following business questions.

- Which company demonstrates the strongest financial performance?
- Which company utilizes its assets most efficiently?
- How do the companies perform relative to retail industry benchmarks?
- What factors contribute to differences in profitability and shareholder returns?
- How effectively do the companies manage inventory and working capital?
- How does historical stock performance align with financial performance?
- What is the estimated intrinsic value of Ulta Beauty?
- How sensitive is the valuation to changes in financial assumptions?
- Does the current market price represent an attractive long-term investment opportunity?

---

## 4. Repository Contents

| File | Description |
|---|---|
| [Financial_ratio_analysis.xlsx](Financial_ratio_analysis.xlsx) | Financial statements, comparative ratio analysis, vertical and horizontal analysis, industry benchmarking and financial exhibits |
| [Ulta Valuation.xlsx](Ulta%20Valuation.xlsx) | Financial forecasting, beta estimation, cost of capital calculations, DCF valuation and sensitivity analysis |
| README.md | Project documentation, methodology, results and business recommendations |

---

## 5. Tools and Analytical Techniques

### Tools

- Microsoft Excel
- Financial modeling
- Excel formulas and cell referencing
- Financial charts and visualizations
- Scenario and sensitivity tables
- Regression analysis

### Financial Analysis Techniques

- Vertical Analysis
- Horizontal Analysis
- Financial Ratio Analysis
- DuPont Analysis
- Industry Benchmarking
- Working Capital Analysis
- Stock Performance Analysis
- Capital Asset Pricing Model (CAPM)
- Weighted Average Cost of Capital (WACC)
- Discounted Cash Flow (DCF) Valuation
- Sensitivity and Scenario Analysis

---

## 6. Data Collection and Preparation

Financial information was collected from the companies' annual reports and SEC Form 10-K filings. Three years of historical financial statement data were collected to calculate financial ratios for the latest two fiscal years.

The following financial statements were used.

- Consolidated Balance Sheets
- Consolidated Statements of Income
- Consolidated Statements of Cash Flows

### Financial Reporting Periods

| Company | Previous Fiscal Year | Latest Fiscal Year |
|---|---|---|
| Ulta Beauty | FY2024 | FY2025 |
| Sally Beauty Holdings | FY2025 | FY2026 |
| Bath & Body Works | FY2024 | FY2025 |

The companies follow different fiscal reporting calendars. The analysis uses the latest two available fiscal years for each company.

### Data Preparation

The following steps were performed to improve consistency and comparability across companies.

- Extracted historical financial information from annual reports.
- Standardized financial statement line items across companies.
- Accounted for differences in financial reporting units.
- Classified operating and non-operating assets and liabilities.
- Calculated average balance sheet values using beginning and ending balances.
- Applied a consistent 365-day assumption for working capital calculations.
- Calculated industry medians using retail industry financial data.
- Linked financial statement inputs to Excel formulas to support reproducibility.

---

# Part I — Comparative Financial Statement Analysis

## 7. Vertical and Horizontal Analysis

### Vertical Analysis

Vertical analysis was performed to evaluate the financial structure of each company and compare companies of different sizes.

Income statement accounts were expressed as a percentage of net sales, while balance sheet accounts were expressed as a percentage of total assets.

**Income Statement**

Vertical Percentage = Financial Statement Item / Net Sales × 100

**Balance Sheet**

Vertical Percentage = Financial Statement Item / Total Assets × 100

This analysis helped identify differences in cost structures, operating expenses, asset composition and financing strategies.

### Horizontal Analysis

Horizontal analysis was conducted to evaluate year-over-year changes in financial performance.

Percentage Change = (Current Year Value − Previous Year Value) / Previous Year Value × 100

### Key Findings

Ulta Beauty reported approximately 9.7% growth in net sales, increasing from $11.30 billion to $12.39 billion. Despite this growth, operating income declined from approximately $1.56 billion to $1.53 billion.

Gross profit margin improved from 38.84% to 39.10%, while operating expenses increased from 24.99% to 26.73% of net sales.

This indicated that rising operating expenses contributed significantly to the decline in profitability despite revenue growth.

---

## 8. Financial Ratio Analysis

Financial ratios were calculated across five major categories.

- Profitability
- Asset Management and Productivity
- Liquidity
- Solvency
- Operating Returns

### 8.1 Profitability Analysis

Profitability ratios were used to evaluate each company's ability to generate earnings from its revenue, assets and shareholder investments.

| Financial Metric | Ulta Beauty | Sally Beauty | Bath & Body Works | Retail Median |
|---|---:|---:|---:|---:|
| Gross Profit Margin | 39.10% | 52.05% | 43.74% | 32.74% |
| Net Profit Margin | 9.31% | 5.36% | 8.90% | 1.50% |
| Return on Assets | 17.74% | 6.93% | 13.06% | 2.21% |
| Return on Equity | 43.59% | 23.77% | N/M | 6.74% |

*N/M indicates that the ratio is not meaningful because Bath & Body Works reported negative shareholders' equity.*

### Key Findings

- Ulta Beauty achieved the highest return on assets among the three companies.
- All three companies reported net profit margins above the retail industry median.
- Sally Beauty reported the highest gross profit margin but the lowest net profit margin.
- Bath & Body Works maintained relatively strong profitability despite declining financial performance.
- Differences in the classification of store-related expenses affect gross margin comparisons across companies.

### Year-over-Year Profitability Trends

| Company | Previous Net Profit Margin | Latest Net Profit Margin | Change |
|---|---:|---:|---:|
| Ulta Beauty | 10.63% | 9.31% | -1.32 pp |
| Sally Beauty | 5.29% | 5.36% | +0.07 pp |
| Bath & Body Works | 10.92% | 8.90% | -2.02 pp |

*pp = Percentage Points*

Bath & Body Works experienced the largest decline in net profit margin, while Sally Beauty demonstrated a slight improvement.

---

## 9. DuPont Analysis

The DuPont framework was used to identify the underlying drivers of return on equity by separating profitability, asset utilization and financial leverage.

### Formula

**ROE = Net Profit Margin × Asset Turnover × Financial Leverage**

Where:

- Net Profit Margin = Net Income / Net Sales
- Asset Turnover = Net Sales / Average Total Assets
- Financial Leverage = Average Total Assets / Average Shareholders' Equity

### Results

| Component | Ulta Beauty | Sally Beauty | Bath & Body Works |
|---|---:|---:|---:|
| Net Profit Margin | 9.31% | 5.36% | 8.90% |
| Asset Turnover | 1.91x | 1.29x | 1.47x |
| Financial Leverage | 2.46x | 3.43x | N/M |
| Return on Assets | 17.74% | 6.93% | 13.06% |
| Return on Equity | 43.59% | 23.77% | N/M |

### Business Insights

Ulta Beauty generated the highest return on equity among companies with positive equity, supported by stronger profitability and efficient asset utilization.

Sally Beauty relied more heavily on financial leverage to generate shareholder returns. Its reduction in financial leverage contributed to a decline in ROE despite relatively stable operating performance.

Bath & Body Works reported negative shareholders' equity, limiting the usefulness of traditional equity-based ratios.

---

## 10. Working Capital and Operational Efficiency

Working capital analysis was performed to evaluate how effectively each company manages inventory, receivables and supplier payments.

The following metrics were calculated.

- Days Inventory Outstanding (DIO)
- Days Sales Outstanding (DSO)
- Days Payables Outstanding (DPO)
- Cash Conversion Cycle (CCC)

### Formula

**Cash Conversion Cycle = DIO + DSO − DPO**

### Results

| Metric | Ulta Beauty | Sally Beauty | Bath & Body Works | Retail Median |
|---|---:|---:|---:|---:|
| Days Inventory Outstanding | 100.33 | 202.67 | 63.75 | 41.53 |
| Days Sales Outstanding | 7.65 | 10.10 | 9.64 | 10.04 |
| Days Payables Outstanding | 30.22 | 43.89 | 35.73 | 34.78 |
| Cash Conversion Cycle | 77.77 | 168.89 | 37.67 | 24.65 |
| Asset Turnover | 1.91x | 1.29x | 1.47x | 1.33x |
| PP&E Turnover | 9.27x | 13.12x | 6.47x | 3.45x |

### Key Findings

- Bath & Body Works demonstrated the most efficient working capital management among the three companies, with a cash conversion cycle of approximately 38 days.
- Sally Beauty maintained inventory for approximately 203 days, resulting in a significantly longer cash conversion cycle.
- Ulta Beauty demonstrated the highest overall asset turnover, generating approximately $1.91 in sales for every dollar invested in average total assets.
- All three companies reported longer cash conversion cycles than the broader retail industry median.

### Business Implication

Improving inventory turnover represents an opportunity to release working capital, reduce inventory holding costs and improve cash flow, particularly for Sally Beauty.

---

## 11. Liquidity and Solvency Analysis

Liquidity and solvency ratios were evaluated to assess the companies' ability to meet short-term obligations and manage long-term financial commitments.

| Financial Metric | Ulta Beauty | Sally Beauty | Bath & Body Works |
|---|---:|---:|---:|
| Current Ratio | 1.41x | 2.37x | 1.27x |
| Quick Ratio | 0.36x | 0.45x | 0.71x |
| Debt-to-Equity Ratio | 0.02x | 0.89x | N/M |
| Operating Cash Flow to Debt | 24.13x | 0.41x | 0.28x |
| Times Interest Earned | N/M | 5.79x | 4.20x |

### Key Findings

- Ulta Beauty maintained relatively low financial debt and strong operating cash flow coverage.
- Sally Beauty reported the highest current ratio, although its considerably lower quick ratio indicated dependence on inventory.
- Sally Beauty improved its debt-to-equity ratio from 1.09x to 0.89x.
- Bath & Body Works reported the highest quick ratio among the three companies but faced challenges associated with negative shareholders' equity.

The analysis highlighted the importance of evaluating multiple liquidity measures, particularly in inventory-intensive retail businesses.

---

## 12. Operating Performance Analysis

Operating performance was evaluated using return on net operating assets to separate operating efficiency from financing decisions.

### Key Metrics

- Net Operating Assets (NOA)
- Net Operating Profit After Tax (NOPAT)
- Net Operating Profit Margin (NOPM)
- Net Operating Asset Turnover (NOAT)
- Return on Net Operating Assets (RNOA)

### Formulas

**NOA = Operating Assets − Operating Liabilities**

**NOPM = NOPAT / Net Sales**

**NOAT = Net Sales / Average Net Operating Assets**

**RNOA = NOPAT / Average Net Operating Assets**

**RNOA = NOPM × NOAT**

### Results

| Metric | Ulta Beauty | Sally Beauty | Bath & Body Works |
|---|---:|---:|---:|
| Net Operating Profit Margin | 9.32% | 6.55% | 11.55% |
| Net Operating Asset Turnover | 3.06x | 1.67x | 2.62x |
| Return on Net Operating Assets | 28.52% | 10.97% | 30.21% |

### Business Insights

Bath & Body Works generated the highest return on net operating assets, primarily supported by its higher operating profit margin.

Ulta Beauty demonstrated the strongest operating asset utilization, generating approximately $3.06 in sales for every dollar invested in average net operating assets.

Sally Beauty recorded the lowest operating returns, suggesting opportunities to improve profitability and operating asset efficiency.

---

## 13. Industry Benchmarking

Industry benchmarking was performed using Compustat retail industry financial data.

Companies classified under Standard Industrial Classification (SIC) codes ranging from 5200 to 5990 were selected to establish a broader retail comparison group.

Industry medians were calculated for individual financial ratios to reduce the influence of extreme observations.

### Benchmarking Results

| Metric | Ulta Beauty | Retail Median |
|---|---:|---:|
| Net Profit Margin | 9.31% | 1.50% |
| Return on Assets | 17.74% | 2.21% |
| Return on Equity | 43.59% | 6.74% |
| Asset Turnover | 1.91x | 1.33x |
| Debt-to-Equity Ratio | 0.02x | 0.96x |
| Cash Conversion Cycle | 77.77 Days | 24.65 Days |

Ulta Beauty significantly outperformed the broader retail industry across profitability and asset utilization metrics while maintaining relatively low financial debt.

However, its longer cash conversion cycle indicated potential opportunities to improve inventory and working capital management.

---

## 14. Stock Performance Analysis

Historical stock performance was evaluated over a three-year period from November 2023 to November 2026.

The SPDR S&P 500 ETF Trust (SPY) was used as a market benchmark.

| Company | Three-Year Return | Performance vs. SPY |
|---|---:|---:|
| Sally Beauty Holdings | +91.11% | +25.64 pp |
| SPY | +65.47% | Benchmark |
| Ulta Beauty | +50.83% | -14.64 pp |
| Bath & Body Works | -36.88% | -102.35 pp |

### Key Findings

- Sally Beauty generated the highest stock return, outperforming the market benchmark.
- Ulta Beauty delivered positive stock returns but underperformed SPY despite its superior return on assets.
- Bath & Body Works experienced a significant decline in stock value, consistent with weakening profitability.
- Historical stock returns only partially aligned with the companies' financial performance.

The results demonstrate that stock performance can differ considerably from accounting-based measures of financial performance.

---

## 15. Company Selection for Valuation

Based on the comparative financial analysis, Ulta Beauty was selected for further valuation.

The selection was supported by the following factors.

- Highest return on assets among the three companies.
- Strong asset utilization.
- Relatively low financial debt.
- Strong operating cash flow relative to financial debt.
- Profitability above retail industry benchmarks.
- Potential for future business expansion and revenue growth.

Although Ulta Beauty demonstrated strong financial fundamentals, declining profit margins and increasing operating expenses remained important considerations.

A discounted cash flow valuation was subsequently performed to determine whether these financial strengths justified the company's market price.

---

# Part II — Ulta Beauty Discounted Cash Flow Valuation

## 16. Valuation Methodology

A parsimonious discounted cash flow model was developed to estimate the intrinsic value of Ulta Beauty.

The model uses revenue growth as the primary forecasting driver while maintaining net operating profit margin and net operating asset turnover at their FY2025 levels.

The valuation was conducted using the following steps.

1. Establish historical financial inputs.
2. Forecast future revenue.
3. Estimate future operating profitability.
4. Forecast net operating assets.
5. Calculate free cash flow to the firm.
6. Estimate the weighted average cost of capital.
7. Calculate terminal value.
8. Discount future cash flows to their present value.
9. Calculate enterprise value and equity value.
10. Estimate intrinsic value per share.
11. Perform sensitivity and scenario analysis.

---

## 17. Base-Year Financial Inputs

FY2025, which ended on January 31, 2026, was used as the base year for the valuation.

| Financial Input | FY2025 |
|---|---:|
| Net Sales | $12,392.82 Million |
| NOPAT | $1,154.89 Million |
| Ending Net Operating Assets | $4,437.88 Million |
| Net Operating Profit Margin | 9.32% |
| Net Operating Asset Turnover | 2.79x |
| Net Non-Operating Obligations | $1,634.43 Million |
| Shares Outstanding | 44.166 Million |

The valuation model uses ending net operating assets to calculate NOAT, while the comparative ratio analysis uses average net operating assets. This explains the difference between the two reported NOAT values.

---

## 18. Financial Forecasting

A four-year financial forecast was developed covering FY2026 through FY2029, followed by a terminal period.

### Revenue Growth Assumptions

| Fiscal Year | Revenue Growth |
|---|---:|
| FY2026 | 7.95% |
| FY2027 | 6.00% |
| FY2028 | 5.00% |
| FY2029 | 5.00% |
| Terminal Period | 2.50% |

The FY2026 growth assumption was based on the midpoint of Ulta Beauty's updated management guidance.

Growth was gradually reduced in subsequent years to reflect a transition toward sustainable long-term growth.

### Forecasting Formulas

**Forecasted Sales = Previous Year Sales × (1 + Growth Rate)**

**Forecasted NOPAT = Forecasted Sales × NOPM**

**Forecasted NOA = Forecasted Sales / NOAT**

**Change in NOA = Current Year NOA − Previous Year NOA**

**FCFF = NOPAT − Change in NOA**

### Financial Forecast Results

All financial values are presented in USD millions.

| Financial Metric | FY2026 | FY2027 | FY2028 | FY2029 |
|---|---:|---:|---:|---:|
| Revenue Growth | 7.95% | 6.00% | 5.00% | 5.00% |
| Net Sales | 13,378.05 | 14,180.73 | 14,889.77 | 15,634.26 |
| NOPAT | 1,246.70 | 1,321.51 | 1,387.58 | 1,456.96 |
| Ending NOA | 4,790.69 | 5,078.13 | 5,332.04 | 5,598.64 |
| Increase in NOA | 352.81 | 287.44 | 253.91 | 266.60 |
| Free Cash Flow | 893.89 | 1,034.07 | 1,133.68 | 1,190.36 |
| Present Value of FCFF | 822.75 | 876.03 | 883.98 | 854.31 |

### Forecast Insights

- Revenue was projected to increase from $12.39 billion in FY2025 to $15.63 billion in FY2029.
- NOPAT was projected to reach approximately $1.46 billion by FY2029.
- Free cash flow was projected to increase from $893.89 million in FY2026 to approximately $1.19 billion in FY2029.
- Slower revenue growth reduced incremental reinvestment requirements relative to operating profit.

---

## 19. Beta Estimation

Beta was estimated to measure Ulta Beauty's systematic risk relative to the broader market.

Published beta estimates were collected from seven financial data providers and supplemented with an independently calculated regression estimate.

The regression used daily stock and market returns from January 2023 through December 2025.

| Source | Beta |
|---|---:|
| Yahoo Finance | 0.830 |
| Google Finance | 0.830 |
| MarketWatch | 0.840 |
| CNBC | 0.810 |
| Finviz | 0.810 |
| Morningstar | 0.810 |
| S&P Capital IQ | 0.830 |
| Regression Estimate | 0.834 |
| **Average Beta** | **0.824** |

The average beta was used in the Capital Asset Pricing Model to estimate the cost of equity.

A beta below 1 indicates that the stock historically exhibited lower sensitivity to market movements over the measured periods.

---

## 20. Cost of Capital Estimation

### 20.1 Cost of Equity

The Capital Asset Pricing Model (CAPM) was used to estimate the required rate of return for equity investors.

**Cost of Equity = Risk-Free Rate + Beta × Equity Risk Premium**

| Input | Value |
|---|---:|
| Risk-Free Rate | 4.92% |
| Beta | 0.824 |
| Equity Risk Premium | 5.00% |
| **Cost of Equity** | **9.04%** |

### 20.2 Cost of Debt

The cost of debt was estimated by incorporating financial debt and operating lease liabilities.

Imputed lease interest was calculated using average operating lease liabilities and the company's disclosed lease discount rate.

**After-Tax Cost of Debt = Pre-Tax Cost of Debt × (1 − Tax Rate)**

| Input | Value |
|---|---:|
| Operating Lease Discount Rate | 4.60% |
| Pre-Tax Cost of Debt | 4.62% |
| Tax Rate | 21.00% |
| **After-Tax Cost of Debt** | **3.65%** |

### 20.3 Weighted Average Cost of Capital

WACC was calculated using the relative weights of equity and debt, including operating lease liabilities.

**WACC = (Equity Weight × Cost of Equity) + (Debt Weight × After-Tax Cost of Debt)**

| Component | Value |
|---|---:|
| Equity Weight | 92.68% |
| Debt Weight | 7.32% |
| Cost of Equity | 9.04% |
| After-Tax Cost of Debt | 3.65% |
| **WACC** | **8.65%** |

The estimated WACC was used as the discount rate for the projected free cash flows and terminal value.

---

## 21. Terminal Value Calculation

The Gordon Growth Model was used to estimate the value of cash flows beyond the explicit forecast period.

A perpetual growth rate of 2.50% was assumed.

**Terminal Value = Terminal Year FCFF / (WACC − Terminal Growth Rate)**

The terminal value was discounted back to the valuation base using the four-year discount factor.

| Terminal Value Input | Value |
|---|---:|
| Terminal Growth Rate | 2.50% |
| WACC | 8.65% |
| Terminal Year FCFF | $1,353.42 Million |
| Present Value of Terminal Value | $15,803.52 Million |
| Terminal Value Contribution | 82.14% |

Approximately 82% of the estimated enterprise value was attributable to cash flows beyond the four-year forecast period.

This highlights the importance of long-term growth and discount rate assumptions in determining intrinsic value.

---

## 22. DCF Valuation Results

Enterprise value was calculated by adding the present value of forecasted free cash flows and the present value of terminal cash flows.

Net non-operating obligations were subsequently deducted to determine equity value.

### Valuation Formulas

**Enterprise Value = PV of Forecasted FCFF + PV of Terminal Value**

**Equity Value = Enterprise Value − Net Non-Operating Obligations**

**Intrinsic Value per Share = Equity Value / Shares Outstanding**

### Final Valuation

| Valuation Component | Amount |
|---|---:|
| Present Value of Forecasted FCFF | $3,437.08 Million |
| Present Value of Terminal Value | $15,803.52 Million |
| Enterprise Value | $19,240.59 Million |
| Net Non-Operating Obligations | $1,634.43 Million |
| Equity Value | $17,606.17 Million |
| Shares Outstanding | 44.166 Million |
| **Intrinsic Value per Share** | **$398.64** |
| Market Price per Share | $657.96 |
| **Implied Downside** | **39.41%** |

*Calculations were performed using unrounded values in Excel. Displayed figures may differ slightly due to rounding.*

### Interpretation

The estimated intrinsic value of $398.64 per share was approximately 39.41% below the December 9, 2026 closing price of $657.96.

The valuation suggested that the market price reflected expectations of stronger future growth, higher profitability, lower investment risk or a combination of these factors.

---

## 23. Sensitivity Analysis

Sensitivity analysis was conducted to evaluate how changes in key valuation assumptions affected the estimated intrinsic value.

Three primary variables were evaluated.

- Revenue Growth
- Weighted Average Cost of Capital
- Terminal Growth Rate

### 23.1 Sensitivity to Revenue Growth and WACC

The following table presents estimated intrinsic values per share under different combinations of revenue growth and discount rates.

Revenue growth changes were applied to each of the four forecast years.

| Revenue Growth Change | 7.65% WACC | 8.15% WACC | 8.65% WACC | 9.15% WACC | 9.65% WACC |
|---|---:|---:|---:|---:|---:|
| -2 pp | $456.62 | $412.41 | $375.39 | $343.95 | $316.91 |
| -1 pp | $471.16 | $425.27 | $386.85 | $354.23 | $326.19 |
| Base Case | $486.10 | $438.48 | **$398.64** | $364.80 | $335.72 |
| +1 pp | $501.46 | $452.07 | $410.74 | $375.66 | $345.51 |
| +2 pp | $517.23 | $466.02 | $423.17 | $386.81 | $355.57 |

### 23.2 Sensitivity to Terminal Growth

| Terminal Growth Rate | Intrinsic Value per Share |
|---|---:|
| 2.00% | $376.78 |
| 2.50% | $398.64 |
| 3.00% | $424.36 |

### 23.3 Alternative Revenue Growth Scenarios

| Scenario | Intrinsic Value per Share |
|---|---:|
| Base Case | $398.64 |
| Alternative Declining Growth | $400.40 |
| Constant Historical CAGR | $406.21 |
| Most Favorable Tested WACC and Terminal Growth | $576.21 |

### Key Findings

- Increasing annual revenue growth by two percentage points increased intrinsic value to $423.17 per share.
- Reducing WACC by one percentage point increased intrinsic value to $486.10 per share.
- Increasing terminal growth from 2.50% to 3.00% increased intrinsic value to $424.36 per share.
- The highest estimated value across the tested scenarios was $576.21 per share, which remained below the observed market price.

The results demonstrated that the investment conclusion remained consistent across the scenarios evaluated.

---

## 24. Reverse Valuation Analysis

A reverse valuation analysis was performed to identify the assumptions required to justify the observed market price of $657.96.

Each assumption was evaluated independently while holding the remaining assumptions constant.

| Financial Assumption | Base Case | Required to Justify Market Price |
|---|---:|---:|
| Terminal Growth Rate | 2.50% | 5.40% |
| WACC | 8.65% | 6.40% |
| Net Operating Profit Margin | 9.32% | 14.20% |

The results indicated that the observed market price would require substantially stronger long-term financial performance or a lower required rate of return than assumed in the base-case valuation.

These values represent implied market expectations under the model rather than forecasts.

---

## 25. Business Recommendations

### Ulta Beauty

- Improve operating expense management to protect profit margins.
- Monitor the financial impact of business expansion and acquisitions.
- Improve inventory management and working capital efficiency.
- Maintain disciplined capital allocation to preserve strong returns on assets.

### Sally Beauty Holdings

- Reduce inventory holding periods to improve cash conversion.
- Continue reducing financial leverage.
- Improve operating efficiency to translate gross profitability into stronger net earnings.

### Bath & Body Works

- Address declining profitability and increasing operating expenses.
- Maintain efficient working capital management.
- Evaluate capital allocation and financing strategies to improve long-term financial stability.

---

## 26. Investment Recommendation

Based on the financial statement analysis, Ulta Beauty demonstrated strong operating fundamentals, efficient asset utilization and relatively low financial debt.

However, the DCF valuation indicated that its estimated intrinsic value was significantly below the observed market price.

**Final Recommendation: Wait for a more attractive entry price.**

The investment decision could be reconsidered if the following conditions occur.

- Sustained improvement in operating profitability.
- Higher-than-expected revenue growth.
- Improved operating asset efficiency.
- A reduction in the required rate of return.
- A market price closer to the estimated intrinsic value.

---

## 27. Limitations and Future Improvements

The analysis is subject to several limitations.

- The valuation assumes constant operating profitability and asset turnover throughout the forecast period.
- Approximately 82% of enterprise value is attributable to terminal cash flows, creating sensitivity to long-term assumptions.
- Different fiscal reporting periods affect direct comparisons between companies.
- Differences in accounting classifications may influence profitability comparisons.
- The valuation combines FY2025 financial statements with December 2026 market information and management guidance.
- Operating lease liabilities were included in debt while lease interest remained embedded in operating expenses, potentially producing a conservative valuation.
- The cost of capital and per-share valuation calculations use share counts from different reporting dates.

### Potential Future Enhancements

- Develop an interactive Power BI financial performance dashboard.
- Automate financial statement extraction using Python and SEC financial data.
- Incorporate Monte Carlo simulation to evaluate valuation uncertainty.
- Develop optimistic, base-case and pessimistic operating margin forecasts.
- Compare DCF valuation results with market-based valuation multiples.
- Expand the peer group to include additional specialty retail companies.

---

## 28. Excel Workbook Structure

### Financial Ratio Analysis Workbook

| Worksheet | Purpose |
|---|---|
| Ratio Analysis | Financial ratios and peer comparisons |
| Financial Statements | Historical financial statement data |
| Vertical & Horizontal | Common-size and year-over-year analysis |
| Exhibits | Financial charts and comparative visualizations |
| Retail Data | Industry benchmarking data |
| Notes | Assumptions, methodology and data sources |

### Ulta Valuation Workbook

| Worksheet | Purpose |
|---|---|
| Base year and Growth | Historical inputs and revenue growth assumptions |
| Cost of Capital | CAPM, cost of debt and WACC calculations |
| Beta | Published beta estimates and regression analysis |
| DCF Valuation | Financial forecasts, discounted cash flows and intrinsic value |
| Sensitivity | Scenario analysis and valuation sensitivity tables |

---

## 29. Skills Demonstrated

### Financial Analytics

- Financial Statement Analysis
- Financial Modeling
- Corporate Valuation
- Investment Analysis
- Revenue Forecasting
- Profitability Analysis
- Working Capital Management
- Cost of Capital Estimation
- Industry Benchmarking

### Business and Data Analytics

- Data Collection and Preparation
- Data Validation
- Comparative Analysis
- Regression Analysis
- Trend Analysis
- Scenario Modeling
- Sensitivity Analysis
- Financial Data Visualization
- Business Decision Support
- Data-Driven Recommendations

### Technical Skills

- Microsoft Excel
- Formula-Based Financial Modeling
- Cross-Worksheet Referencing
- Financial Charts and Tables
- Statistical Analysis

---

## 30. Data Sources and References

- [Ulta Beauty Annual Report – Form 10-K](https://www.sec.gov/Archives/edgar/data/1403568/000110465926035243/ulta-20260131x10k.htm)
- [Sally Beauty Holdings Annual Report – Form 10-K](https://www.sec.gov/Archives/edgar/data/1368458/000136845826000020/sbh-20260930.htm)
- [Bath & Body Works Annual Report – Form 10-K](https://www.sec.gov/Archives/edgar/data/701985/000070198526000008/bbwi-20260131.htm)
- S&P Compustat
- S&P Capital IQ
- Morningstar
- Yahoo Finance
- Google Finance
- MarketWatch
- CNBC
- Finviz
- U.S. Treasury
- Aswath Damodaran Financial Data
- Historical stock and market returns provided through course materials

---

## 31. Conclusion

This project demonstrates the importance of integrating financial statement analysis, industry benchmarking, financial forecasting and corporate valuation when evaluating investment opportunities.

Ulta Beauty emerged as a financially strong company with superior asset utilization and competitive profitability. However, the discounted cash flow analysis indicated that its market price exceeded the estimated value supported by the projected cash flows.

The project highlights the distinction between identifying a financially strong business and identifying an attractive investment opportunity.

By combining historical financial information with forward-looking financial modeling, the analysis provides a structured framework for evaluating business performance, financial risk and investment potential.


---

*Disclaimer: This project was completed for academic and educational purposes. The financial analysis and valuation reflect the assumptions and information available during the project period and do not constitute financial advice.*
