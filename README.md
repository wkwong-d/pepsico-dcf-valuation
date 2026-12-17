# PepsiCo DCF Valuation

A discounted cash flow valuation of **PepsiCo (PEP)** in Excel, using FY2025 accounts and a five-year forecast. It values the shares at **$185.54**, which is 29% above the $143.52 share price on 31 December 2025.

This was part of a university group valuation project. I did the whole DCF analysis.

**Open the model:** [`pepsico_dcf.xlsx`](pepsico_dcf.xlsx)

## Result
| US$ millions | |
|---|---|
| Present value of free cash flows, 2026–2030 | 46,486 |
| Present value of terminal value | 252,267 |
| **Enterprise value** | **298,753** |
| Less debt and non-controlling interests | (53,169) |
| Plus cash | 9,159 |
| **Equity value** | **254,743** |
| Diluted shares (millions) | 1,373 |
| **Value per share** | **$185.54** |

![Unlevered free cash flow, 2023 to 2030](charts/free_cash_flow.png)

## Key assumptions
| Input | Value | How it was set |
|---|---|---|
| Sales growth | 3.1% rising to 4.1% | Forecast for each of PepsiCo's six segments, weighted by sales |
| EBIT margin | 16.4% rising to 17.3% | Analyst consensus; the 2025 margin was 14.4% |
| CapEx and D&A | 5.6% and 3.4% of sales | Four-year averages |
| Working capital | Uses 0.2% of sales a year | Cautious: in line with 2024 and 2025 |
| Tax rate | 21.15% | Between the recent effective rate and a country-by-country build-up |
| Cost of equity | 7.69% | CAPM, with a beta of 0.72 from 40 years of monthly returns |
| After-tax cost of debt | 4.27% | Yields on three long-dated PepsiCo bonds |
| **WACC** | **6.96%** | 79% equity, 21% debt, at market value |
| **Terminal growth** | **3.27%** | Between long-run GDP growth plus inflation in its markets (4.03%) and an industry benchmark (2.5%) |

## Sensitivity
Value per share for different discount rates and terminal growth rates:

| WACC | 2.75% | 3.00% | **3.27%** | 3.50% | 3.75% |
|---|---|---|---|---|---|
| 6.50% | $186 | $200 | $217 | $234 | $256 |
| 6.75% | $173 | $184 | $199 | $213 | $232 |
| **6.96%** | $162 | $173 | **$186** | $198 | $214 |
| 7.25% | $150 | $159 | $170 | $181 | $194 |
| 7.50% | $140 | $148 | $158 | $167 | $179 |

24 of the 25 cases are above the share price.

## What could change the answer
The table above only moves two inputs. Other assumptions matter just as much:

![Value per share when one assumption changes](charts/stress_tests.png)

- **Margin recovery carries the upside.** If the EBIT margin stays at its 2025 level, the value is $141, about the same as the share price.
- **The discount rate may be low.** The equity risk premium uses S&P 500 price returns, without dividends. Adding about 2 points for dividends raises WACC to 8.1% and lowers the value to $134.
- **Most of the value is far away.** The terminal value is 84% of enterprise value.

So the 29% upside depends on PepsiCo rebuilding its margins and on a low cost of capital.

## What's in the workbook
| Sheet | What it does |
|---|---|
| DCF | Forecast, free cash flow and valuation |
| Growth | Segment sales growth and terminal growth |
| Tax | Long-run tax rate |
| WACC | Cost of equity, cost of debt and weights |
| Sensitivity | WACC against terminal growth |
| Stress tests | The three cases in the chart above |

Everything is linked with live formulas. Change any blue cell and the value per share updates.

## Sources
PepsiCo 10-K filings, Bloomberg (consensus margins, returns and bond yields) and the IMF World Economic Outlook, October 2025.

*A student project, not investment advice.*
