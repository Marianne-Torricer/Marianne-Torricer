---
type: brief
engagement: fx-hedging
capability: fx-hedging
date: 2026-11-12
status: committed
title: "Executive Brief – FX Hedging: Cloud Migration"
scenario: cloud-migration
llm_used: ChatGPT
hypothesis: "I expect the forward contract to guarantee $6,203,650 in proceeds, while the put option will provide higher net proceeds if the settlement exchange rate exceeds 1.1899 USD/EUR after accounting for the premium."
---
# Executive Brief – FX Hedging: Cloud Migration
**Created:** November 12, 2026

**Updated:** December 4, 2026

**Version:** 1.1

**LLM:** ChatGPT
## Executive Summary

Our company faces foreign exchange risk from a €5.3 million receivable due in 182 days. This analysis will compare a forward contract, a money-market hedge, and a currency put option to determine which strategy provides the best balance between predictable dollar proceeds and potential gains.

## Background & Objectives
Our company is a U.S.-based cloud-migration consultancy that is expecting to receive €5.3 million from a Belgian telecommunications company in 182 days. Since the payment will be made in euros, one of our main concerns is how much that payment will be worth in U.S. dollars when we receive it.
The biggest risk is that the euro could weaken against the U.S. dollar during those six months. Based on the indicative forward exchange rate of 1.1705, the payment would be worth $6,203,650 if we locked in that rate. However, if the euro drops to 1.10 by the time we receive the payment and we do not hedge, we would only receive $5,830,000. That is a difference of $373,650, which could have a significant impact on our company's cash flow and overall profitability.
## Methods
To help manage this risk, I will look at three different hedging strategies and compare how each one could protect our company.

**Forward Contract:** This allows us to lock in an exchange rate today for the payment we will receive in six months. The main advantage is that we would know exactly how much we will receive in U.S. dollars. However, if the euro strengthens, we would not be able to benefit from the higher exchange rate.

**Money-Market Hedge:** This involves borrowing euros now, converting them into U.S. dollars, and investing those dollars until the payment is received. This can also help us secure a predictable amount, but it requires borrowing money and depends on the interest rates available.

**Currency Put Option:** This gives us the option to exchange our euros at a predetermined rate without requiring us to do so. It would protect us if the euro weakens while still allowing us to benefit if it strengthens. The downside is that we would need to pay an upfront premium of $102,820. The strike price will equal the spot exchange rate at inception. The minimum net proceeds will be €5,300,000 multiplied by the strike price, minus the $102,820 premium.
## Limitations & Next Steps
For this analysis, I am assuming that the Belgian company will pay the full €5.3 million in 182 days and that our main priority is protecting the amount we receive in U.S. dollars. I will also need to research actual exchange rates and interest rates to make sure the financial model uses reliable information.
I expect the forward contract to provide predictable proceeds of $6,203,650. Assuming the put strike is below 1.1899 USD/EUR, I expect the put option to provide higher net proceeds when the settlement exchange rate exceeds 1.1899. At a settlement rate of 1.2000, I expect the put to generate $6,257,180 after deducting the premium. If an independent calculation using the same assumptions produces a different break-even rate, my prediction would be challenged. I will also compare the money-market hedge to determine whether it provides better guaranteed proceeds.
In Stage 2, I will plan out the Excel model, including the formulas and information needed to compare each strategy. In Stage 3, I will use AI to help build the model and review the calculations to make sure everything is correct.
In Stage 4, I will gather actual market data from reliable sources and update the model. Finally, in Stage 5, I will check the results, compare the three strategies, and prepare a final recommendation based on which approach would be most beneficial for our company. Before making the final recommendation, I will independently verify the workbook calculations against the original scenario, market data, and hand-calculated hedge proceeds. I will also check whether the forward and money-market hedge results are consistent with covered interest rate parity and investigate any differences.

## References

- FIN 321 FX Hedging Project, Scenario 29: Cloud Migration.
- Market exchange rates and interest rate sources will be added in Stage 4.
