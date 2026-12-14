# Stage 4 – Market Data Memo

**Scenario:** 29 – Cloud Migration  
**Date:** December 14, 2026  
**Prepared by:** Marianne Torricer  
**Role:** Treasury Analyst  
**Audience:** CFO and Director of Treasury  
**Status:** Draft – final market data verification pending

## 1. Market Data and Input Sources

The purpose of this stage is to update the FX hedging workbook with market data and evaluate the available hedging strategies for the EUR 5,300,000 receivable due in 182 days.

| Input | Value | Source / Rationale |
|---|---:|---|
| FC_AMT | EUR 5,300,000 | Assigned Scenario 29 |
| S0_in | 1.0754 | ECB reference rate via Bank of Finland, December 14, 2026 |
| F0_in | 1.1705 | Assigned bank forward quote |
| R_USD | 4.55% | Six-month US Treasury yield proxy; final verification pending |
| R_FC | 3.130% | Six-month Euribor proxy; final verification pending |
| T_DAYS | 182 | Assigned Scenario 29 |
| K_PUT | 1.0754 | At-the-money strike based on updated spot rate |
| K_CALL | 1.0754 | At-the-money strike based on updated spot rate |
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

- Source: US Department of the Treasury
- Working observation date: December 11, 2026
- Working value: 4.55%
- URL: https://home.treasury.gov/resource-center/data-chart-center/interest-rates
- Final market-close observation and retrieval timestamp pending.

The six-month Treasury yield was selected as a proxy because its maturity is close to the 182-day settlement period. It is a government yield rather than an actual corporate deposit rate.

**EUR Interest Rate**

- Source: Bank of Finland / Euribor
- Working value: 3.130%
- URL: https://www.suomenpankki.fi/en/statistics/interest-rates-and-exchange-rates/
- Final observation date and retrieval timestamp pending.

The six-month Euribor rate was selected because its maturity closely matches the settlement period and provides a reference for euro-denominated borrowing costs.

The original option premiums were retained from Scenario 29 because reliable market option quotes are not readily available through public sources. Both option strikes were updated to the current spot rate.

## 2. Covered Interest Parity

The theoretical forward rate was calculated using the following formula:

F_CIP = S0 × (1 + R_USD × T/360) / (1 + R_FC × T/360)

Using the current working inputs:

| Measure | Result |
|---|---:|
| Assigned forward quote | 1.1705 |
| CIP-implied forward | 1.0830 |
| Rate difference | Approximately 0.0875 USD/EUR |
| Forward proceeds | $6,203,650.00 |
| Money-market proceeds | $5,739,899.56 |
| USD difference | $463,750.44 |
| Parity difference relative to quoted forward | 7.4754% |
| Parity status | FAIL |

The parity difference exceeds the workbook's tolerance of 0.05%. The original bank quote was retained rather than replaced with the theoretical forward rate.

The difference is substantial and should be reviewed with the instructor before relying on the quoted forward for the final recommendation. Differences in the selected interest rate proxies and observation dates should also be considered.

## 3. Workbook Population and Validation

The spot rate and interest rates were updated through the existing named-range input cells. The put and call strikes were linked to the updated spot rate, while the original scenario premiums were retained.

The sensitivity table recalculated across eleven settlement scenarios, ranging from a 5% decrease to a 5% increase in the current exchange rate.

The resulting exchange rates ranged from approximately 1.0216 to 1.1292 USD/EUR.

The forward and money-market hedge proceeds remained constant across the sensitivity scenarios, while the unhedged and put hedge proceeds changed with the settlement exchange rate.

No structural formula changes were made during the initial population of the workbook.

## 4. FX Hedging Lab Cross-Check

The workbook was compared against the professor's FX Hedging Lab using the same working inputs.

Source: https://adamwstauffer.github.io/ai-lms/fxlab.html

Test date: December 14, 2026, approximately 10:34 AM HST.

| Calculation | Excel | FX Lab |
|---|---:|---:|
| Forward proceeds | $6,203,650 | $6,203,650 |
| EUR borrowed | 5,217,440 | 5,217,440 |
| USD converted | $5,610,835 | $5,610,835 |
| Money-market proceeds | $5,739,900 | $5,739,900 |
| CIP-implied forward | 1.0830 | 1.0830 |
| Put hedge floor | $5,594,435 | $5,596,800 |

The forward and money-market calculations matched the FX Lab within rounding differences.

A difference of $2,365.15 was identified in the put hedge calculation. The FX Lab subtracts the original premium of $102,820, while the workbook carries the premium forward to settlement, resulting in a settlement-value premium of $105,185.15.

The difference is consistent with the two models using different premium timing conventions. The workbook's treatment reflects the opportunity cost of paying the premium upfront. However, the required convention must be confirmed against the course specification before the discrepancy can be considered fully resolved.

Both models identified the forward hedge as the strategy with the highest proceeds across all eleven sensitivity scenarios using the current working inputs.

## 5. Preliminary Findings

Based on the current results, the forward hedge provides the highest USD proceeds and eliminates uncertainty surrounding the settlement exchange rate.

However, the significant difference between the assigned forward quote and the CIP-implied forward requires further review. The quoted forward should be confirmed before making a final recommendation.

The money-market hedge also provides predictable proceeds, while the put option provides downside protection and allows participation in a favorable movement of the euro.

These findings will support the final decision memo in Stage 5.

## 6. Outstanding Verification

- Confirm final market-close interest rates and retrieval timestamps.
- Update the workbook if the verified rates differ from the working inputs.
- Review the parity discrepancy and request a bank requote if necessary.
- Confirm the required option premium timing convention.
- Repeat the FX Lab comparison using the final inputs.
- Update prompt-log.md to document AI assistance.
- Commit the completed memo and populated workbook to GitHub.
