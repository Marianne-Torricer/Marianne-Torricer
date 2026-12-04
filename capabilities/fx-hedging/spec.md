# FX Transaction Hedge Model — Technical Specification
## Scenario 29: Cloud Migration

- Created by: Marianne Torricer
- Date: 2026-12-04
- Version: 0.2
- Role: Treasury Analyst
- Audience: CFO / Director of Treasury
- LLM Used: ChatGPT for drafting, formula review, and revisions.
- Companion Workbook: model.xlsx (Stage 3)

## 1. Problem Statement

Our company is a U.S.-based cloud-migration consultancy that expects to receive EUR 5,300,000 from a Belgian telecommunications company in 182 days. The company's functional currency is USD, creating exposure to fluctuations in the EUR/USD exchange rate. This model compares an unhedged position, a forward contract, a money-market hedge, and a currency put option. The objective is to protect USD proceeds while evaluating the cost and upside potential of each strategy.

## 2. Inputs (Known Variables)

### 2.1 Core Inputs

| Named Range | Value | Unit | Stage 4 Source |
|---|---:|---|---|
| FC_AMT | 5300000 | EUR | Scenario 29 |
| S0_in | 1.1600 | USD/EUR | Market spot quote |
| F0_in | 1.1705 | USD/EUR | Assigned forward quote |
| R_USD | 4.00% | Annual rate | Federal Reserve H.15 |
| R_FC | 2.00% | Annual rate | ECB market data |
| T_DAYS | 182 | Days | Scenario 29 |
| BASIS | 360 | Days | ACT/360 |
| K_PUT | 1.1600 | USD/EUR | Equal to S0_in |
| K_CALL | 1.1600 | USD/EUR | Equal to S0_in |
| PREM_PUT | 0.0194 | USD per EUR | Scenario 29 |
| PREM_CALL | 0.0296 | USD per EUR | Scenario 29 |

The spot rate, interest rates, and strike prices are indicative placeholders, replaced with live market data at Stage 4. The assigned forward quote and option premiums remain unchanged.

### 2.2 Derived Values

- DF_USD = 1 + R_USD * T_DAYS / BASIS
- DF_FC = 1 + R_FC * T_DAYS / BASIS
- FV_PREM_PUT = -PREM_PUT * FC_AMT * DF_USD
- FV_PREM_CALL = -PREM_CALL * FC_AMT * DF_USD
- STEP_FRAC = 0.01
- S_T_grid = settlement spot rates from 95% to 105% of S0_in.
- USD_NO_HEDGE = FC_AMT * S_T

## 3. Assumptions & Constraints

- All exchange rates are quoted in USD per EUR.
- The model uses a single settlement horizon of 182 days.
- USD and EUR interest rates use simple interest and ACT/360.
- The assigned forward rate remains fixed at 1.1705 USD/EUR.
- Both option strikes equal the initial spot rate.
- Option premiums are paid upfront in USD and carried forward at R_USD to settlement.
- No option contract multiplier is applied.
- Transaction costs, taxes, bid-ask spreads, and counterparty risk are excluded.
- Future exchange rates are evaluated using a deterministic sensitivity grid.
- Differences between forward and money-market proceeds are evaluated using covered interest rate parity.

## 4. Calculation Flow

### Step 1 — Derived Inputs

- DF_USD = 1 + R_USD * T_DAYS / BASIS
- DF_FC = 1 + R_FC * T_DAYS / BASIS
- FV_PREM_PUT = -PREM_PUT * FC_AMT * DF_USD
- FV_PREM_CALL = -PREM_CALL * FC_AMT * DF_USD

### Step 2 — Forward Hedge

- USD_FWD = FC_AMT * F0_in
- Forward proceeds remain constant across settlement exchange rates.

### Step 3 — Money-Market Hedge

- EUR borrowing = FC_AMT / DF_FC
- USD conversion = EUR borrowing * S0_in
- USD_MM = USD conversion * DF_USD

The EUR receivable repays the foreign currency loan at settlement.

### Step 4 — Currency Put Option

- Upfront premium = FC_AMT * PREM_PUT
- Put payoff = MAX(0, K_PUT - S_T) * FC_AMT
- USD_PUT = MAX(S_T, K_PUT) * FC_AMT + FV_PREM_PUT

The put establishes a minimum USD outcome while preserving upside potential.

### Step 5 — Sensitivity Calculations

For each settlement exchange rate:

- USD_NO_HEDGE = FC_AMT * S_T
- USD_FWD = FC_AMT * F0_in
- USD_MM = (FC_AMT / DF_FC) * S0_in * DF_USD
- USD_PUT = MAX(S_T, K_PUT) * FC_AMT + FV_PREM_PUT
- Hedge profit = Strategy proceeds - USD_NO_HEDGE
- Overall winner = ARGMAX of all four strategies.
- Best active hedge = ARGMAX of forward, money market, and put.

### Step 6 — Summary Metrics

- USD_FLOOR_PUT = MIN(USD_PUT) across S_T_grid.
- USD_BASE_k = proceeds for each strategy when S_T = S0_in.
- Put versus forward break-even = F0_in + PREM_PUT * DF_USD, provided the put floor is below forward proceeds.
- Parity forward rate = S0_in * DF_USD / DF_FC.

### Step 7 — Payable Variant

For a foreign currency payable, the company would buy foreign currency forward, borrow USD and invest in EUR for the money-market hedge, or purchase a currency call option.

- USD_CALL = MIN(S_T, K_CALL) * FC_AMT - FV_PREM_CALL

The preferred payable strategy minimizes USD outlay. Scenario 29 is a receivable, so the put is the primary option hedge.

## 5. Outputs

### Workbook Tab Architecture

- Cover: Project information and model purpose.
- Legend/Key: Input, assumption, formula, and link colors.
- Inputs: Named ranges, values, units, and sources.
- Forward Hedge: Locked-in USD proceeds.
- Money-Market Hedge: Borrowing, conversion, and investment calculations.
- Option Hedge: Premiums, option payoffs, and net proceeds.
- Sensitivity: Strategy comparison, hedge profits, winner labels, and chart.
- Notes: Assumptions, sources, access dates, and validation checks.

### Required Outputs

- USD proceeds for all four strategies.
- Minimum put option proceeds.
- Base-case proceeds at S_T = S0_in.
- Hedge profit relative to the unhedged position.
- Overall winner and best active hedge for each scenario.
- Break-even exchange rates.
- Sensitivity table and comparison chart.

### 5.1 Computed Base-Case Values

Base-case results will be recorded and verified after the Stage 3 workbook is built.

## 6. Model Review — What Worked & What to Improve

### 6.1 Specification Strengths

- Standardized named ranges make formulas reproducible.
- The three-step money-market calculation explains each transaction.
- The sensitivity grid compares certainty and upside potential.

These are design strengths, not verified workbook results.

### 6.2 Improvements and Known Risks

- Carry option premiums forward to settlement using R_USD.
- Use BASIS consistently instead of hard-coded day-count denominators.
- Record market data sources and access dates.
- Verify interest rate parity without changing the assigned forward quote.
- Include hedge-profit columns and strategy winner labels.

### 6.3 Validation Rules

- Verify all required named ranges and units.
- Confirm forward proceeds equal USD 6,203,650.
- Confirm upfront put premium equals USD 102,820.
- Confirm upfront call premium equals USD 156,880.
- Verify the EUR loan repayment equals FC_AMT.
- Check whether forward and money-market proceeds agree within 0.05%.
- Investigate any parity difference without changing the assigned quote.
- Verify put proceeds at the strike equal K_PUT * FC_AMT + FV_PREM_PUT.
- Verify the sensitivity grid contains 11 equally spaced rows.
- Check that forward and money-market proceeds remain constant.
- Confirm formulas contain no cell-address references in this specification.
- Use yellow inputs, blue assumptions, black formulas, and green cross-tab links.

## 7. Sensitivity Plan

- Test settlement exchange rates from 95% to 105% of S0_in.
- Use STEP_FRAC of 1%, producing 11 rows.
- Compare no hedge, forward, money market, and put option.
- Create a line chart with settlement exchange rates on the x-axis and USD proceeds on the y-axis.
- Calculate hedge profit for each active strategy.
- Identify the overall winner and best active hedge at each exchange rate.
- Evaluate downside protection, upside potential, and break-even points.

## 8. Limitations & Next Steps

### Limitations

- Only full-notional, single-maturity hedging is considered.
- Partial and dynamic hedging are excluded.
- Counterparty and settlement risks are excluded.
- Option premiums are assigned inputs rather than calculated using an option pricing model.
- Tax and hedge accounting effects are excluded.

### Next Steps

- Stage 3: Build and audit the Excel workbook.
- Stage 4: Populate the model with documented market data.
- Stage 5: Validate results and prepare the CFO decision memo.

## Appendix A — Change Log

| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-12-04 | Initial AI-assisted specification draft |
| 0.2 | 2026-12-04 | Revised premium treatment, day-count basis, sensitivity grid, validation rules, and output requirements after reviewing the technical specification template |
