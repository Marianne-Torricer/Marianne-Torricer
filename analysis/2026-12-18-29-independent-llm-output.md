Independent FX Hedging Analysis
Scenario 29 – Cloud Migration
Prepared for: CFO and Director of Treasury
Market data date: December 14, 2026
1. Executive summary
The company expects to receive €5,300,000 in 182 days from a Belgian telecommunications company. Since the company's functional currency is USD, depreciation of the euro would reduce the dollar value of the receivable.

Based on an independent review of the Technical Specification and Stage 4 Market Data Memo, the forward hedge is the preferred strategy, subject to confirmation that the assigned forward quote is executable.

The assigned forward rate of 1.1705 USD/EUR guarantees settlement proceeds of $6,203,650, exceeding the unhedged base-case proceeds by $504,030.

The analysis uses only the two supplied documents. The updated market data replaces the indicative inputs in the original technical specification, while the assigned forward rate and option premiums remain unchanged. GitHub+1

2. Model inputs
Variable	Value
EUR receivable	€5,300,000
Initial spot rate	1.0754 USD/EUR
Assigned forward rate	1.1705 USD/EUR
Annual USD interest rate	4.58%
Annual EUR interest rate	3.130%
Settlement horizon	182 days
Day-count convention	ACT/360
Put strike price	1.0754
Call strike price	1.0754
Put premium per EUR	$0.0194
Call premium per EUR	$0.0296
Sensitivity range	−5% to +5%
Sensitivity increment	1%
All market inputs are taken from the December 14 market data memo. GitHub

3. Preliminary calculations
The time fraction and interest accumulation factors are calculated using simple interest.

Time fraction
\[
T=\frac{182}{360}=0.50555556
\]
USD accumulation factor
\[
DF_{USD}=1+0.0458\left(\frac{182}{360}\right)
\]
\[
DF_{USD}=1.02315444
\]
EUR accumulation factor
\[
DF_{EUR}=1+0.0313\left(\frac{182}{360}\right)
\]
\[
DF_{EUR}=1.01582389
\]
These factors are used to calculate money-market proceeds and the future value of option premiums.
4. Independent hedge calculations
4.1. Unhedged position
Without hedging, the company converts the entire EUR receivable into USD at the prevailing settlement exchange rate.
\[
USD_{Unhedged}=5,300,000\times S_T
\]
Assuming the settlement exchange rate equals the initial spot rate:
\[
=5,300,000\times1.0754
\]
Base-case proceeds: $5,699,620.00

The company retains unlimited exchange-rate upside but remains fully exposed to EUR depreciation.
4.2. Forward hedge
The company agrees to sell €5,300,000 at the assigned forward rate of 1.1705 USD/EUR.
\[
USD_{Forward}=5,300,000\times1.1705
\]
Guaranteed proceeds: $6,203,650.00

Compared with the unhedged base case:
\[
6,203,650-5,699,620
\]
Hedge benefit: $504,030.00

The forward eliminates exchange-rate uncertainty, assuming the counterparty fulfills the contract.
4.3. Money-market hedge
The company borrows EUR today, converts the borrowed funds into USD, and invests the USD until settlement.

Step 1 — Borrow the present value of the EUR receivable.
\[
EUR_{Borrowed}=\frac{5,300,000}{1.01582389}
\]
\[
=\text{€}5,217,439.81
\]
Step 2 — Convert the borrowed EUR into USD.
\[
5,217,439.81\times1.0754
\]
\[
=\$5,610,834.77
\]
Step 3 — Invest the USD proceeds for 182 days.
\[
5,610,834.77\times1.02315444
\]
Guaranteed proceeds: $5,740,750.54

At maturity, the €5,300,000 receivable repays the EUR loan in full.

Compared with the unhedged base case:
\[
5,740,750.54-5,699,620
\]
Hedge benefit: $41,130.54
4.4. Currency put option
The company purchases a EUR put option, establishing a minimum exchange rate while retaining the opportunity to benefit from EUR appreciation.

Upfront premium
\[
5,300,000\times0.0194=\$102,820
\]
Future value of premium
\[
102,820\times1.02315444
\]
\[
=\$105,200.74
\]
Net settlement proceeds
\[
USD_{Put}=5,300,000\max(S_T,1.0754)
-105,200.74
\]
At the strike price:
\[
5,300,000\times1.0754-105,200.74
\]
Minimum guaranteed proceeds: $5,594,419.26

Compared with the unhedged base case:

Hedge benefit: −$105,200.74

The put protects against significant EUR depreciation but requires an upfront premium and produces lower guaranteed proceeds than either the forward or money-market hedge.
4.5. Currency call option
The technical specification defines the call option as a hedge for a foreign currency payable rather than a receivable. Therefore, it is calculated separately as a hypothetical EUR payable strategy. GitHub


Upfront premium
\[
5,300,000\times0.0296=\$156,880
\]
Future value of premium
\[
156,880\times1.02315444
\]
\[
=\$160,512.47
\]
Net settlement cost
\[
USD_{Call}=5,300,000\min(S_T,1.0754)
+160,512.47
\]
At the strike price:
\[
5,300,000\times1.0754+160,512.47
\]
Maximum payable cost: $5,860,132.47

A purchased EUR call does not protect the company's actual receivable against EUR depreciation. Accordingly, it is excluded from the receivable hedge rankings.
5. Base-case comparison
USD settlement proceeds at 1.0754 USD/EUR$6,203,650.00
Highest proceeds — forward hedgeForward hedge

$6,203,650.00
Money-market hedge

$5,740,750.54
Unhedged position

$5,699,620.00
Put option

$5,594,419.26
Strategy	Base-case proceeds	Benefit vs. unhedged
Forward	$6,203,650.00	+$504,030.00
Money market	$5,740,750.54	+$41,130.54
Unhedged	$5,699,620.00	$0.00
Put option	$5,594,419.26	−$105,200.74
The hypothetical call option produces a base-case payable cost of $5,860,132.47 and is not directly comparable with receivable proceeds.
6. Covered interest parity (CIP)
Covered interest parity establishes the theoretical forward exchange rate using the initial spot exchange rate and the interest-rate differential.
\[
F_{CIP}=S_0
\frac{1+r_{USD}T}{1+r_{EUR}T}
\]
Substituting the updated market inputs:
\[
F_{CIP}=1.0754
\frac{1.02315444}{1.01582389}
\]
\[
\boxed{F_{CIP}=1.08316048}
\]
CIP comparison	Result
Initial spot rate	1.07540000
CIP-implied forward rate	1.08316048
Assigned forward rate	1.17050000
Exchange-rate difference	0.08733952
Assigned rate above CIP	8.0634%
CIP-implied proceeds	$5,740,750.54
Assigned forward proceeds	$6,203,650.00
Difference in proceeds	$462,899.46
CIP validation — failed
Permitted deviation0.05%
Calculated deviation8.0634%
The assigned forward quote substantially exceeds the parity-implied rate.
The difference exceeds the tolerance specified in the technical specification. The assigned forward quote must remain unchanged for the scenario analysis, but it should be independently confirmed before an actual transaction is executed.

The discrepancy does not necessarily establish an executable arbitrage opportunity because the model uses proxy interest rates and an assigned forward quote rather than simultaneous, executable market prices.
7. Sensitivity analysis
The settlement exchange rate is varied from 95% to 105% of the initial spot rate, using increments of 1%.
\[
S_T=1.0754(1+\Delta S)
\]
7.1. Settlement outcomes
All monetary values below are in USD, rounded to two decimal places. The call column represents a hypothetical payable cost; all other columns represent receivable proceeds.
Change	Settlement rate	Unhedged	Forward	Money market	Put option	Call cost
−5%	1.021630	5,414,639.00	6,203,650.00	5,740,750.54	5,594,419.26	5,575,151.47
−4%	1.032384	5,471,635.20	6,203,650.00	5,740,750.54	5,594,419.26	5,632,147.67
−3%	1.043138	5,528,631.40	6,203,650.00	5,740,750.54	5,594,419.26	5,689,143.87
−2%	1.053892	5,585,627.60	6,203,650.00	5,740,750.54	5,594,419.26	5,746,140.07
−1%	1.064646	5,642,623.80	6,203,650.00	5,740,750.54	5,594,419.26	5,803,136.27
0%	1.075400	5,699,620.00	6,203,650.00	5,740,750.54	5,594,419.26	5,860,132.47
+1%	1.086154	5,756,616.20	6,203,650.00	5,740,750.54	5,651,415.46	5,860,132.47
+2%	1.096908	5,813,612.40	6,203,650.00	5,740,750.54	5,708,411.66	5,860,132.47
+3%	1.107662	5,870,608.60	6,203,650.00	5,740,750.54	5,765,407.86	5,860,132.47
+4%	1.118416	5,927,604.80	6,203,650.00	5,740,750.54	5,822,404.06	5,860,132.47
+5%	1.129170	5,984,601.00	6,203,650.00	5,740,750.54	5,879,400.26	5,860,132.47
7.2. Hedge performance chart
Settlement proceeds by exchange-rate movement
USD millionsForwardMoney marketUnhedgedPut option
$5.3M$5.6M$5.8M$6M$6.3M−5%−4%−3%−2%−1%0%+1%+2%+3%+4%+5%
Overall winner11 of 11
Forward hedge
Best active hedge11 of 11
Forward hedge
7.3. Hedge profit relative to the unhedged position
Hedge profit is defined as the difference between hedged and unhedged settlement proceeds, rather than accounting profit.
Spot change	Forward benefit	Money-market benefit	Put benefit
−5%	$789,011.00	$326,111.54	$179,780.26
−4%	$732,014.80	$269,115.34	$122,784.06
−3%	$675,018.60	$212,119.14	$65,787.86
−2%	$618,022.40	$155,122.94	$8,791.66
−1%	$561,026.20	$98,126.74	−$48,204.54
0%	$504,030.00	$41,130.54	−$105,200.74
+1%	$447,033.80	−$15,865.66	−$105,200.74
+2%	$390,037.60	−$72,861.86	−$105,200.74
+3%	$333,041.40	−$129,858.06	−$105,200.74
+4%	$276,045.20	−$186,854.26	−$105,200.74
+5%	$219,049.00	−$243,850.46	−$105,200.74
The forward hedge provides the highest proceeds in every tested scenario. Even when the EUR appreciates by 5%, the forward produces an additional $219,049 compared with remaining unhedged.
7.4. Interactive exchange-rate stress test
The following calculator extends beyond the required sensitivity range to demonstrate when alternative strategies become more favorable.
EUR appreciation / depreciation0.0%
−20%
0%
+20%
Settlement exchange rate1.075400 USD/EUR
Forward

$6,203,650.00
Benefit vs. unhedged: $504,030.00
Money market

$5,740,750.54
Benefit vs. unhedged: $41,130.54
Put option

$5,594,419.26
Benefit vs. unhedged: -$105,200.74
Unhedged

$5,699,620.00
Benefit vs. unhedged: $0.00
Hypothetical call payable cost

$5,860,132.47
Overall winnerForward
Best active hedgeForward
Reset to base case
8. Break-even exchange rates
8.1. Forward versus unhedged
\[
5,300,000S_T=6,203,650
\]
\[
\boxed{S_T=1.1705}
\]
The EUR must appreciate by approximately 8.84% before remaining unhedged becomes more profitable than the forward hedge.
8.2. Money market versus unhedged
\[
S_T=\frac{5,740,750.54}{5,300,000}
\]
\[
\boxed{S_T=1.08316048}
\]
The unhedged position outperforms the money-market hedge when the settlement rate exceeds this value.
8.3. Put option versus forward
\[
S_T=F_0+PREM_{PUT}\times DF_{USD}
\]
\[
=1.1705+0.0194(1.02315444)
\]
\[
\boxed{S_T=1.19034920}
\]
The EUR must appreciate by approximately 10.69% before the put option outperforms the forward.
8.4. Put option versus money market
\[
S_T=F_{CIP}+PREM_{PUT}\times DF_{USD}
\]
\[
\boxed{S_T=1.10300967}
\]
The put option outperforms the money-market hedge above this exchange rate.
8.5. Put option versus unhedged
\[
S_T=K_{PUT}-PREM_{PUT}\times DF_{USD}
\]
\[
\boxed{S_T=1.05555080}
\]
The put provides a net financial benefit relative to remaining unhedged when the settlement rate falls below this threshold.
8.6. Call option versus unhedged payable
\[
S_T=K_{CALL}+PREM_{CALL}\times DF_{USD}
\]
\[
\boxed{S_T=1.10568537}
\]
Above this rate, the hypothetical call hedge reduces the total cost of a EUR payable relative to leaving it unhedged.
Break-even summary
Strategy comparison	Break-even rate
Put vs. unhedged	1.055551
Money market vs. unhedged	1.083160
Put vs. money market	1.103010
Call vs. unhedged payable	1.105685
Forward vs. unhedged	1.170500
Put vs. forward	1.190349
There is no settlement-rate break-even between the forward and money-market hedges because both produce fixed proceeds, with the assigned forward consistently exceeding the money-market outcome.
9. Risk and strategy comparison
Characteristic	Unhedged	Forward	Money market	Put option
Downside protection	None	Full	Full	Limited by net floor
Upside participation	Full	None	None	Retained, less premium
Upfront option premium	None	None	None	$102,820
Borrowing required	No	No	Yes	No
Settlement certainty	Low	High	High	Minimum proceeds known
Minimum within tested range	$5,414,639	$6,203,650	$5,740,751	$5,594,419
Maximum within tested range	$5,984,601	$6,203,650	$5,740,751	$5,879,400
The forward offers the strongest combination of settlement certainty and USD proceeds under the assigned scenario inputs.
10. Model validation
Forward proceeds equal $6,203,650
PASS
Upfront put premium equals $102,820
PASS
Upfront call premium equals $156,880
PASS
EUR loan repayment equals €5,300,000
PASS
Forward and money market agree within 0.05%
FAIL
Put floor calculation is consistent
PASS
Sensitivity grid contains 11 equally spaced rows
PASS
Forward proceeds remain constant
PASS
Money-market proceeds remain constant
PASS
Option premiums carried forward to settlement
PASS
Consistent ACT/360 calculation
PASS
Numerical validation results

10/11 passed
The failed CIP validation reflects an inconsistency between the assigned forward quote and the updated market inputs, rather than an arithmetic error.

Workbook-specific checks, including named ranges, cell formatting, and formula implementation, cannot be independently verified using only the two supplied documents.
11. Assumptions, ambiguities, and limitations
Issue	Interpretation and implication
Original versus updated inputs	December 14 market inputs supersede the indicative December 4 inputs.
Assigned forward quote	The 1.1705 rate is retained as instructed, despite its significant deviation from CIP.
Interest-rate proxies	Treasury yields and Euribor may differ from actual corporate investment and borrowing rates.
Option premium consistency	Premiums remain fixed even though spot rates and option strikes have changed. Their market fair value cannot be verified.
Call option applicability	Calculated as a hypothetical payable hedge, not ranked against receivable strategies.
Option settlement	Exercise is assumed to occur at maturity, consistent with the terminal payoff formulas.
Premium treatment	Premiums are paid upfront and carried forward at the USD interest rate.
Receivable certainty	The full EUR receivable is assumed to arrive on the scheduled settlement date.
Transaction costs	Bid-ask spreads, fees, taxes, and counterparty risks are excluded.
Sensitivity range	The ±5% grid is deterministic and does not establish probabilities or maximum possible losses.
Hedging scope	Only full-notional hedges are evaluated. Partial hedging is excluded.
An additional ambiguity concerns the notation DF_USD and DF_FC. Although the abbreviation DF commonly refers to a discount factor, the specification defines these variables as interest accumulation factors. The calculations follow the explicit formulas rather than the conventional interpretation of the abbreviation.

The retrieved market data memo also ends with an incomplete sentence concerning the assigned forward quote. No missing content has been assumed or reconstructed.
12. CFO recommendation
I recommend hedging 100% of the €5,300,000 receivable through the assigned forward contract, subject to verification of the quoted exchange rate and contractual terms. I'm not a financial advisor; this recommendation is based on the supplied scenario and model assumptions.
Recommended hedgeSell EUR forward / Buy USD
Hedge notional€5,300,000
Hedge ratio100%
Forward rate1.1705
Maturity182 days
Contractual USD proceeds$6,203,650.00
Additional proceeds over the money-market hedge: $462,899.46
The forward hedge eliminates exchange-rate uncertainty, requires no option premium under the model, and generates the highest USD proceeds across all 11 sensitivity scenarios. It also allows the company to forecast its future cash flows with greater certainty.

However, the 8.0634% deviation from covered interest parity is material. Before execution, Treasury should confirm the forward quote, quotation direction, maturity date, counterparty terms, and any associated costs.

If the assigned forward rate is unavailable, the company should obtain an executable forward quote and reassess it against the money-market hedge. The money-market strategy represents a reasonable alternative for achieving settlement certainty, provided the assumed borrowing and investment rates are available.
13. Conclusion
The independent analysis confirms that the assigned forward hedge is the most favorable strategy under the documented inputs. It secures $6,203,650 in USD proceeds, exceeding the unhedged base case by $504,030 and the money-market hedge by $462,899.46.

The put option provides flexibility and downside protection but is less attractive because of its premium and lower guaranteed proceeds. The call option is appropriate only for the hypothetical payable variant.

The primary issue requiring further investigation is the substantial discrepancy between the assigned forward rate and the CIP-implied forward rate. Therefore, the forward recommendation remains conditional upon quote verification.
14. Source documents
Only the following two documents were used for the analysis. No external market data, companion workbook results, or additional assumptions about future exchange-rate probabilities were incorporated.
1. Torricer, M. (2026, December 4). FX Transaction Hedge Model — Technical Specification, Scenario 29: Cloud Migration (Version 0.2). Technical Specification
2. Torricer, M. (2026, December 14). Stage 4 – Market Data Memo: Scenario 29 – Cloud Migration. Market Data Memo
All numerical outcomes were independently calculated from the documented inputs, with intermediate calculations retained at full precision and final monetary results rounded to two decimal places.
