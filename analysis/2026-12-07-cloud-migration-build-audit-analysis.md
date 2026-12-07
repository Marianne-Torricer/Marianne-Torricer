# Stage 3 — AI-Assisted Build and Audit

## Scenario 29: Cloud Migration

**Author:** Marianne Torricer  
**Date:** December 7, 2026  
**Course:** FIN 321 — International Business Finance  
**AI Tool:** ChatGPT

## 1. Model Overview

The Excel workbook was developed using the Stage 2 technical specification. The company expects to receive EUR 5,300,000 in 182 days. The model compares an unhedged position, a forward hedge, a money-market hedge, and a currency option hedge.

## 2. Audit Findings

### Finding 1 — Forward Hedge

- Checked the forward hedge formula and its named ranges.
- Confirmed that the formula uses FC_AMT and F0_in rather than a hardcoded result.
- Verified forward proceeds of $6,203,650.
- No correction was necessary.

### Finding 2 — Interest Rate Parity Discrepancy

- Forward hedge proceeds: $6,203,650.00.
- Money-market hedge proceeds: $6,209,540.86.
- Difference: $5,890.86, or approximately 0.095%.
- The difference exceeds the specified tolerance of 0.05%.

The assigned forward rate was retained. The failed validation check was documented rather than modifying the inputs to force the model to pass.

### Finding 3 — Option Hedge

- Verified the displayed put premium of $102,820.
- Verified the displayed call premium of $156,880.
- Reviewed minimum net put proceeds of $6,043,100.75.
- Reviewed the put-versus-forward break-even exchange rate of 1.1903.

The sensitivity table demonstrated that the put option provides downside protection while retaining upside potential.

### Finding 4 — Automatic Recalculation

The spot exchange rate was temporarily changed from 1.1600 to 1.2000.

The sensitivity table and chart automatically updated. The sensitivity range changed from 1.1020–1.2180 to 1.1400–1.2600, while forward proceeds remained constant at $6,203,650.

The original spot rate of 1.1600 was restored after testing.

### Finding 5 — Named Ranges

Excel Name Manager was used to inspect the core named input ranges, including the foreign currency amount, exchange rates, interest rates, option premiums, strike prices, settlement days, and day-count basis.

The inspected named ranges referenced the corresponding input cells.

## 3. Model Assumptions and Limitations

- ACT/360 day-count convention.
- Simple interest calculations.
- Option premiums carried forward to settlement.
- No transaction costs, taxes, bid-ask spreads, or counterparty risk.
- Indicative market inputs remain subject to Stage 4 verification.
- Not every individual formula was independently inspected.

## 4. Conclusion

The workbook was reviewed through numerical checks, named-range inspection, sensitivity analysis, and automatic recalculation testing. The original inputs were restored, and the workbook was saved.

The interest rate parity discrepancy remains documented as an unresolved validation exception. No assigned input was changed to force the validation to pass.
