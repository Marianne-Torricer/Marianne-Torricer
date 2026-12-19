# Stage 5 – FX Hedging Decision Memo

**To:** Chief Financial Officer (CFO)  
**From:** Marianne Torricer, Financial Analyst  
**Date:** December 18, 2026  
**Subject:** Foreign Exchange Hedging Recommendation  
**Scenario:** 29 – Cloud Migration  

## A. Exposure Summary

The company expects to receive EUR 5,300,000 from a Belgian telecommunications company in 182 days. As the company's functional currency is the U.S. dollar, fluctuations in the EUR/USD exchange rate create uncertainty regarding the final USD proceeds.

The market data collected during Stage 4 establishes a reference spot exchange rate of 1.0754 USD/EUR. At this rate, the receivable has an equivalent value of $5,699,620. However, depreciation of the euro before settlement could reduce the amount received and negatively affect cash flow and financial planning.

The objective is to identify a hedging strategy that protects the company against unfavorable exchange rate movements while considering cost, liquidity, flexibility, and budget certainty.

## B. Hedge Outcomes

Five strategies were evaluated using the populated financial model and independently generated LLM analysis.

| Strategy | Base-Case USD Outcome |
|---|---:|
| Forward Contract | $6,203,650.00 |
| Money-Market Hedge | $5,740,750.54 |
| Put Option | $5,594,419.26 |
| Call Option (Hypothetical Payable Cost) | $5,860,132.47 |
| Unhedged Receivable | $5,699,620.00 |

### Forward Contract

The forward contract provides guaranteed proceeds of $6,203,650 at the assigned forward exchange rate of 1.1705 USD/EUR, assuming the counterparty performs and the quote is executable. This represents an improvement of $504,030 compared to the unhedged base-case outcome.

The primary advantage is certainty regarding the amount the company will receive at settlement. However, entering into a forward contract also eliminates the opportunity to benefit from euro appreciation beyond the contracted exchange rate.

### Money-Market Hedge

The money-market hedge provides guaranteed proceeds of approximately $5,740,750.54 under the modeled borrowing and investment rates. This strategy protects the receivable by borrowing euros, converting the borrowed funds into dollars, and investing the proceeds until settlement.

Although it provides exchange rate certainty, it requires additional borrowing and investment transactions. These requirements may affect liquidity, credit availability, and administrative costs.

### Put Option

The put option establishes minimum net proceeds of $5,594,419.26 while preserving the opportunity to benefit from favorable exchange rate movements.

The upfront premium is $102,820, with a settlement-equivalent cost of approximately $105,200.74. While the option provides greater flexibility than the forward contract, the premium reduces the company's guaranteed proceeds.

### Call Option

The call option was evaluated as a hypothetical hedge for a euro-denominated payable rather than the company's existing receivable.

Although it is useful for protecting a company against increasing foreign currency costs, it does not directly address the depreciation risk associated with this receivable. Therefore, it is not considered an appropriate primary hedging strategy for this scenario.

### Unhedged Position

Remaining unhedged allows the company to benefit fully from euro appreciation without incurring an option premium or entering into a hedging agreement.

However, this approach exposes the entire receivable to unfavorable currency movements and creates uncertainty regarding future cash flows.

## C. Sensitivity Interpretation

The sensitivity analysis evaluates the impact of euro depreciation and appreciation relative to the Stage 4 spot exchange rate.

| Strategy | EUR Depreciation (-5%) | Base Case | EUR Appreciation (+5%) |
|---|---:|---:|---:|
| Settlement Exchange Rate | 1.021630 | 1.075400 | 1.129170 |
| Forward Contract | $6,203,650.00 | $6,203,650.00 | $6,203,650.00 |
| Money-Market Hedge | $5,740,750.54 | $5,740,750.54 | $5,740,750.54 |
| Put Option | $5,594,419.26 | $5,594,419.26 | $5,879,400.26 |
| Call Option (Payable Cost) | $5,575,151.47 | $5,860,132.47 | $5,860,132.47 |
| Unhedged Receivable | $5,414,639.00 | $5,699,620.00 | $5,984,601.00 |

Under a 5% depreciation of the euro, the unhedged receivable declines to $5,414,639, while the forward contract maintains proceeds of $6,203,650. This represents a difference of $789,011.

Under a 5% appreciation scenario, the unhedged position increases to $5,984,601. However, it remains $219,049 below the assigned forward contract outcome.

The money-market hedge also provides consistent proceeds regardless of exchange rate movements, although its guaranteed amount is lower than that of the assigned forward contract.

The put option offers downside protection while allowing participation in favorable currency movements. However, its premium reduces net proceeds and makes it less attractive under the current modeled scenarios.

Overall, the sensitivity analysis demonstrates that the forward contract provides the highest receivable proceeds across the modeled range. This does not mean that the forward will outperform every possible future exchange rate, particularly if the euro appreciates substantially beyond the contracted rate.

## D. Recommendation and Covered Interest Parity

I recommend hedging 100% of the EUR 5,300,000 receivable through a forward contract, subject to confirmation that the assigned forward rate is available and executable.

The forward contract provides guaranteed USD proceeds of $6,203,650, which exceeds the money-market hedge by approximately $462,899.46 and the unhedged base-case outcome by $504,030.

However, the covered interest parity (CIP) analysis identifies a significant difference between the assigned forward rate and the theoretical forward rate implied by the Stage 4 market data.

| Metric | Result |
|---|---:|
| Assigned Forward Rate | 1.17050000 |
| CIP-Implied Forward Rate | 1.08316048 |
| Exchange Rate Difference | 0.08733952 USD/EUR |
| Difference on EUR 5,300,000 Receivable | $462,899.46 |
| Percentage Difference Relative to CIP | 8.0634% |

The workbook reports a percentage deviation of approximately 7.4617%, as it uses the assigned forward rate as the denominator. Both percentage calculations represent the same underlying exchange rate difference.

The substantial parity gap may result from combining an assigned scenario forward rate with subsequently collected market data. Additionally, the U.S. Treasury yield and Euribor rate are reference-rate proxies rather than confirmed, executable corporate borrowing and investment rates.

Therefore, this difference should not be interpreted as a confirmed arbitrage opportunity.

Before executing the recommended hedge, the treasury department should obtain a current bank quote and confirm the quotation direction, settlement date, transaction costs, collateral requirements, and counterparty terms.

If the assigned forward rate remains available, the forward contract is the preferred strategy under the modeled conditions. If the executable forward rate is materially lower and closer to the CIP-implied rate, the company should reassess the available strategies using updated transaction costs and actual borrowing and investment rates.

## E. Executive Justification

From a financial management perspective, the company's priority should be protecting the value of the receivable and maintaining predictable cash flows rather than attempting to profit from uncertain exchange rate movements.

The forward contract supports this objective by establishing a predetermined amount of USD proceeds. This allows management to prepare more accurate budgets, allocate financial resources, and reduce uncertainty surrounding future obligations.

Compared to the money-market hedge, the forward contract does not require the same initial borrowing and investment transactions. This may help preserve borrowing capacity and simplify treasury operations, although actual collateral and credit requirements should be confirmed.

The forward contract also avoids the upfront premium associated with the put option under the modeled terms. While the put option offers greater flexibility, its premium reduces guaranteed proceeds. That flexibility may be valuable if management expects substantial euro appreciation and is willing to accept the associated cost.

Remaining unhedged provides the greatest exposure to favorable currency movements but also introduces the greatest uncertainty regarding settlement proceeds. Given the size of the receivable, this uncertainty could have a meaningful impact on financial planning.

Overall, the forward contract offers the strongest combination of cash-flow stability, budget certainty, and modeled financial proceeds. The recommendation remains conditional upon verification of the assigned forward rate and confirmation that the contractual terms align with the company's financial objectives.

## Supporting Documents

- [Stage 2 – Technical Specification](../../capabilities/fx-hedging/spec.md)
- [Stage 4 – Market Data Memo](../../data/2026-12-14-29-market-data-memo.md)
- [FX Hedging Financial Model](../../capabilities/fx-hedging/model.xlsx)
- [Stage 5 – Validation Analysis](../../analysis/2026-12-18-29-validation-analysis.md)
- [Independent LLM Output](../../analysis/2026-12-18-29-independent-llm-output.md)
