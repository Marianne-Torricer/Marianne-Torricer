# AI Prompt Log

## 2026-10-28 — Stage 0 portfolio skeleton
- **Asked AI to do:** Generate the missing Stage 0 GitHub portfolio structure and starter files based on the instructor's instructions, without changing my existing biography or resume.
- **AI produced:** Draft AGENTS.md, CLAUDE.md, .gitignore, this prompt log, and folder README.md placeholders.
- **My review:** I reviewed the generated files and corrected the AI session logging instructions in AGENTS.md. I also moved the portfolio files into my correct GitHub repository and updated .gitignore to exclude temporary files.
- - **Verification:** I checked that the required folders and files appeared in my GitHub repository, confirmed that my original README.md and RESUME.md were preserved, and successfully committed and pushed the changes to GitHub.


## 2026-12-04 — Stage 2 Model Specification

- **Asked AI to do:** Assist with drafting the FX hedging model specification for Scenario 29: Cloud Migration.
- **AI produced:** Draft specification, hedging formulas, sensitivity analysis plan, validation rules, and project README.
- **My review:** Revised the sensitivity range, option premium treatment, and interest rate parity checks with AI assistance.
- **Verification:** Confirmed that spec.md and README.md were committed to the correct GitHub folder. Market inputs remain placeholders, and the Excel model has not yet been built or tested.

## 2026-12-07 — Stage 3 AI-Assisted Build and Audit

- **Asked AI to do:** Build the Excel FX hedging model based on the Stage 2 technical specification for Scenario 29: Cloud Migration, assist with validation checks, and prepare the audit report.
- **AI produced:** Excel workbook, hedging calculations, sensitivity analysis, chart, validation checks, and draft audit report.
- **My review:** Reviewed the forward hedge, money-market hedge, option hedge, sensitivity analysis, and named input ranges. Identified an interest rate parity discrepancy of 0.095%, exceeding the 0.05% tolerance. Retained the assigned forward rate and documented the failed check.
- **Verification:** Temporarily changed the spot rate from 1.1600 to 1.2000 and confirmed that the sensitivity table and chart recalculated automatically. Restored the original spot rate, saved the workbook, and uploaded model.xlsx and the audit report to GitHub. Individual formulas were not exhaustively inspected.

## 2026-12-13 — Stage 3 Follow-Up Audit and Corrections

- **Asked AI to do:** Assist with reviewing the Excel validation formulas and updating the audit report following the professor's feedback.
- **AI produced:** Suggested corrections to the put-at-strike and grid-spacing validation formulas.
- **My review:** Updated cells B8, C8, B10, and C10 on the Notes worksheet. The original put validation did not directly check the sensitivity table result, and the original grid-spacing validation did not independently check all ten intervals. Both validation checks were revised.
- **Verification:** The corrected workbook was uploaded to GitHub, and the audit report was updated. The interest rate parity discrepancy of approximately 0.095% remains documented as a failed check because it exceeds the 0.05% tolerance. The assigned financial inputs were retained. Final verification of the uploaded workbook remains pending.

## 2026-12-14 — Stage 4 Market Data and Model Verification

- **Asked AI to do:** Assist with identifying market data sources, updating the FX hedging workbook for Scenario 29, reviewing calculations, and preparing the market data memo.

- **AI produced:** Guidance on updating market inputs, comparing hedging strategies, interpreting validation results, and drafting the market data memo.

- **My review:** Updated the EUR/USD spot rate to 1.0754, the USD interest rate to 4.58%, and the EUR interest rate to 3.130%. Reviewed the forward hedge, money-market hedge, option hedge, and sensitivity analysis.

- **Verification:** Compared the Excel results with the professor's FX Hedging Lab. The forward and money-market hedge results matched within rounding. The put option difference was explained by the workbook carrying the premium forward to settlement. The interest rate parity check remained a FAIL, and the assigned forward quote was retained. Uploaded the updated workbook and market data memo to GitHub. Final source verification remains pending.

## Stage 5 – Independent Validation and Decision Memo

**Date:** December 18, 2026  
**Scenario:** 29 – Cloud Migration  
**AI Tool:** ChatGPT (Fresh Temporary Chat)  
**Purpose:** Independent hedge analysis, model validation, and executive recommendation.

### Prompt 1 – Independent LLM Execution

Using only the following two documents, independently compute all hedge outcomes and recommend a hedging strategy to the CFO.

Technical Specification:
https://github.com/Marianne-Torricer/Marianne-Torricer/blob/main/capabilities/fx-hedging/spec.md

Market Data Memo:
https://github.com/Marianne-Torricer/Marianne-Torricer/blob/main/data/2026-12-14-29-market-data-memo.md

Compute the forward, money-market, put option, call option, and unhedged outcomes. Include sensitivity analysis, the CIP-implied forward rate, calculations, assumptions, and any ambiguities identified in the documents.

### Independent Execution Process

The prompt was submitted in a fresh conversation using only the Stage 2 technical specification and Stage 4 market-data memo. Workbook results and previous calculations were not provided during the independent execution.

The original response was preserved separately for transparency and reproducibility.

### Follow-Up Analysis and AI Assistance

After completing the independent execution, ChatGPT was used in a separate conversation to:

- Compare the independent LLM results against the existing Excel workbook.
- Identify and investigate numerical discrepancies.
- Organize arithmetic calculations for hand verification.
- Analyze the covered interest parity discrepancy.
- Develop the technical specification retrospective.
- Draft and organize the CFO decision memo.
- Assist with Markdown formatting and repository organization.

### Validation Findings

The independent LLM and Excel workbook produced matching hedge outcomes across the three selected exchange rate scenarios.

A discrepancy was identified in the percentage calculation of the covered interest parity deviation. The independent LLM reported 8.0634%, while the workbook reported 7.4617%. The difference reflects alternative denominators rather than a difference in the underlying exchange rate gap.

The analysis supported a conditional forward contract recommendation, subject to confirmation of the executable bank quote and contractual terms.

### Stage 5 Deliverables

- [Original Independent LLM Response](analysis/2026-12-18-29-independent-llm-output.md)
- [Validation Analysis](analysis/2026-12-18-29-validation-analysis.md)
- [CFO Decision Memo](docs/decisions/2026-12-18-29-hedge-decision-memo.md)
