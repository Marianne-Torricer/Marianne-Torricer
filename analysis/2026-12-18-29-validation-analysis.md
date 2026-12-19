# Stage 5 — Validation Analysis

**Scenario:** 29 — Cloud Migration  
**Prepared by:** Marianne Torricer  
**Course:** FIN 321 — International Finance and Securities  
**Date:** December 18, 2026  

## 1. Independent LLM Execution

An independent analysis was conducted in a fresh ChatGPT Temporary Chat using only the following two documents:

- [Stage 2 Technical Specification](../capabilities/fx-hedging/spec.md)
- [Stage 4 Market Data Memo](../data/2026-12-14-29-market-data-memo.md)

The Excel workbook was not provided to the independent LLM. No additional instructions or corrections were provided after the initial prompt.

The original prompt is recorded in the project prompt log.

## 2. Model Inputs

| Named Range | Value |
|---|---:|
| FC_AMT | EUR 5,300,000 |
| S0_in | 1.0754 USD/EUR |
| F0_in | 1.1705 USD/EUR |
| R_USD | 4.58% |
| R_FC | 3.130% |
| T_DAYS | 182 |
| BASIS | 360 |
| K_PUT | 1.0754 |
| K_CALL | 1.0754 |
| PREM_PUT | 0.0194 USD/EUR |
| PREM_CALL | 0.0296 USD/EUR |

## 3. Comparison Against the Excel Workbook

The independent LLM results were compared against the populated Stage 4 workbook at three settlement exchange rates.

All monetary amounts are expressed in USD.

| Scenario | Strategy | LLM Result | Workbook Result | Difference |
|---|---|---:|---:|---:|
| -5% | Forward | 6,203,650.00 | 6,203,650.00 | 0.00 |
| -5% | Money Market | 5,740,750.54 | 5,740,750.54 | 0.00 |
| -5% | Put | 5,594,419.26 | 5,594,419.26 | 0.00 |
| -5% | Call | 5,575,151.47 | 5,575,151.47 | 0.00 |
| -5% | Unhedged | 5,414,639.00 | 5,414,639.00 | 0.00 |
| Base | Forward | 6,203,650.00 | 6,203,650.00 | 0.00 |
| Base | Money Market | 5,740,750.54 | 5,740,750.54 | 0.00 |
| Base | Put | 5,594,419.26 | 5,594,419.26 | 0.00 |
| Base | Call | 5,860,132.47 | 5,860,132.47 | 0.00 |
| Base | Unhedged | 5,699,620.00 | 5,699,620.00 | 0.00 |
| +5% | Forward | 6,203,650.00 | 6,203,650.00 | 0.00 |
| +5% | Money Market | 5,740,750.54 | 5,740,750.54 | 0.00 |
| +5% | Put | 5,879,400.26 | 5,879,400.26 | 0.00 |
| +5% | Call | 5,860,132.47 | 5,860,132.47 | 0.00 |
| +5% | Unhedged | 5,984,601.00 | 5,984,601.00 | 0.00 |

Settlement exchange rates:

- EUR depreciation of 5%: 1.021630 USD/EUR
- Base case: 1.075400 USD/EUR
- EUR appreciation of 5%: 1.129170 USD/EUR

All 15 strategy outcomes agree to the nearest cent.

The call option represents a hypothetical payable hedge and is excluded from the receivable strategy rankings.

## 4. Discrepancy Diagnosis

Although the hedge outcomes agree, the independent LLM and workbook report different percentage deviations from covered interest parity.

| Metric | LLM | Workbook |
|---|---:|---:|
| Assigned forward | 1.1705 | 1.1705 |
| CIP-implied forward | 1.08316048 | 1.08316048 |
| Percentage deviation | 8.0634% | 7.4617% |
| Absolute rate difference | 0.08733952 | 0.08733952 |

The LLM calculated the percentage deviation relative to the CIP-implied forward:

(1.1705 - 1.08316048) / 1.08316048 = 8.0634%

The workbook result is consistent with measuring the difference relative to the assigned forward:

(1.1705 - 1.08316048) / 1.1705 = 7.4617%

The discrepancy concerns the percentage calculation convention rather than the underlying exchange-rate difference.

The final classification as an implementation error or specification ambiguity depends on the denominator explicitly required in the original specification.

Both results exceed the specified tolerance of 0.05%.

The financial impact is:

0.0873395215 × 5,300,000 = $462,899.46

This discrepancy does not change the numerical ranking of the hedge strategies. However, the assigned forward quote must be verified before execution.

## 5. Hand-Verification Calculations

The following calculations use named-range notation and simple-interest ACT/360 conventions. Intermediate calculations retain full precision.

### 5.1 Interest Accumulation Factors

T = T_DAYS / BASIS

T = 182 / 360 = 0.50555556

DF_USD = 1 + (R_USD × T)

DF_USD = 1 + (0.0458 × 182 / 360)

DF_USD = 1.0231544444

DF_FC = 1 + (R_FC × T)

DF_FC = 1 + (0.0313 × 182 / 360)

DF_FC = 1.0158238889

### 5.2 Forward Hedge

USD_FWD = FC_AMT × F0_in

USD_FWD = 5,300,000 × 1.1705

USD_FWD = $6,203,650.00

### 5.3 Money-Market Hedge

**Step 1 — Borrow the present value of the EUR receivable.**

EUR_BORROW = FC_AMT / DF_FC

EUR_BORROW = 5,300,000 / 1.0158238889

EUR_BORROW = EUR 5,217,439.81

**Step 2 — Convert the borrowed EUR into USD.**

USD_CONVERT = EUR_BORROW × S0_in

USD_CONVERT = 5,217,439.812128 × 1.0754

USD_CONVERT = $5,610,834.77

**Step 3 — Invest the USD proceeds until settlement.**

USD_MM = USD_CONVERT × DF_USD

USD_MM = 5,610,834.773963 × 1.0231544444

USD_MM = $5,740,750.54

At maturity, the EUR receivable repays the accumulated EUR loan of EUR 5,300,000.

### 5.4 Put Option Hedge

At the 5% depreciation scenario:

S_T = 1.0754 × 0.95 = 1.021630

Since S_T is below K_PUT, the put option is exercised.

Gross proceeds:

FC_AMT × K_PUT

5,300,000 × 1.0754 = $5,699,620.00

Upfront premium:

FC_AMT × PREM_PUT

5,300,000 × 0.0194 = $102,820.00

Future value of premium:

102,820 × 1.0231544444 = $105,200.74

Net put proceeds:

USD_PUT = 5,699,620.00 - 105,200.74

USD_PUT = $5,594,419.26

### 5.5 Hand-Verification Summary

| Outcome | Recomputed Result | Workbook Result | Difference |
|---|---:|---:|---:|
| Forward proceeds | 6,203,650.00 | 6,203,650.00 | 0.00 |
| Money-market proceeds | 5,740,750.54 | 5,740,750.54 | 0.00 |
| Put proceeds at -5% | 5,594,419.26 | 5,594,419.26 | 0.00 |

## 6. Covered Interest Parity Verification

F_CIP = S0_in × (DF_USD / DF_FC)

F_CIP = 1.0754 × (1.0231544444 / 1.0158238889)

F_CIP = 1.08316048 USD/EUR

The assigned forward rate exceeds the CIP-implied rate by approximately 0.08733952 USD/EUR.

The difference in proceeds is $462,899.46. Potential explanations include the use of an assigned scenario quote alongside updated market data, differences between proxy interest rates and executable borrowing and investment rates, and differences in quotation timing.

The gap should not be interpreted as an executable arbitrage opportunity without confirming actual market prices and transaction costs.

## 7. Technical Specification Retrospective

The independent execution demonstrated that the technical specification and market-data memo were sufficient to reproduce the principal hedge outcomes. All five strategies produced consistent results across the three selected settlement scenarios.

Nevertheless, the percentage discrepancy in the covered interest parity calculation revealed the importance of explicitly defining the denominator used when measuring deviations. A revised specification should state the complete parity deviation formula, including the denominator, rounding convention, and tolerance.

The independent LLM also identified potential confusion surrounding DF_USD and DF_FC. Although DF commonly refers to a discount factor, the model uses these named ranges as interest accumulation factors. A revised specification should clarify this distinction directly in the inputs table.

The market-data memo was also reported by the independent LLM as ending with an incomplete sentence concerning the assigned forward quote. This should be checked against the original committed document.

Another improvement would be to explicitly distinguish receivable strategies from hypothetical payable strategies. The call option calculation should remain separate from the receivable strategy rankings.

Finally, the workbook cover still describes the market data as pending, even though the Stage 4 inputs have been populated. The cover should be updated to accurately reflect the workbook's current status.

Overall, the independent execution supports the reproducibility of the hedge model while identifying documentation improvements that would make future implementations clearer and easier to audit.

## 8. Independent LLM Output

[Original independent LLM response — Appendix A](2026-12-18-29-independent-llm-output.md)
