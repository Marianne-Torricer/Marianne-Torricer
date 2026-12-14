# Stage 4 – Market Data Memo

**Scenario:** 29 – Cloud Migration  
**Date:** December 14, 2026  
**Prepared by:** Marianne Torricer  
**Role:** Treasury Analyst  
**Audience:** CFO and Director of Treasury  

## 1. Market Data and Input Sources

The purpose of this stage is to update the FX hedging workbook using market data and evaluate the available hedging strategies for the EUR 5,300,000 receivable due in 182 days.

| Input | Value | Source / Rationale |
|---|---:|---|
| FC_AMT | EUR 5,300,000 | Assigned Scenario 29 |
| S0_in | 1.0754 | ECB reference rate |
| F0_in | 1.1705 | Assigned bank forward quote |
| R_USD | 4.58% | Six-month US Treasury yield proxy |
| R_FC | 3.130% | Six-month Euribor proxy |
| T_DAYS | 182 | Assigned Scenario 29 |
| K_PUT | 1.0754 | At-the-money strike |
| K_CALL | 1.0754 | At-the-money strike |
| PREM_PUT | 0.0194 | Assigned scenario premium |
| PREM_CALL | 0.0296 | Assigned scenario premium |
| BASIS | 360 | Course ACT/360 convention |

### Market Data Sources

**EUR/USD Spot Rate**

- Source: Bank of Finland / European Central Bank
- Observation date: December 14, 2026
- Retrieval date: December 14, 2026
- Retrieval time: Approximately 10:38 AM HST
- Value: 1.0754 USD/EUR
- URL: https://www.suomenpankki.fi/en/statistics/interest-rates-and-exchange-rates/exchange-rates/

**USD Interest Rate**

- Source: U.S. Department of the Treasury
- Observation date: December 14, 2026
- Retrieval date: December 14, 2026
- Retrieval time: Approximately 12:21 PM HST, based on the workbook update
- Value: 4.58%
- Proxy: Six-month Treasury yield
- URL: https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?field_tdr_date_value=2026&type=daily_treasury_yield_curve

**EUR Interest Rate**

- Source: Bank of Finland, historical Euribor data
- Observation date: December 14, 2026
- Retrieval date: December 14, 2026
- Retrieval time: Approximately 10:57 AM HST
- Value: 3.130%
- Proxy: Six-month Euribor, ACT/360
- URL: https://www.suomenpankki.fi/

The six-month interest rates were selected because their maturity closely matches the 182-day exposure. These rates are market proxies and may differ from actual corporate borrowing and investment rates.

The assigned forward quote
