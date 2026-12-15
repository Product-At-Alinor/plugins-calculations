# Calculation rules

Apply these rules to every result for the 20 catalog calculations. Formulas, input names, units and interpretation rules come from `metrics.json`. Treat each calculation as a job: one metric (exact catalog name), an optional group (supplier, category or period) and a set of named inputs.

## How to compute

- Use exact decimal arithmetic. When a code tool is available, write the calculation fresh with Python `decimal.Decimal` (precision 38) or `fractions.Fraction`. Never use binary floats for money, shares or rates. Without a code tool, compute step by step and show each step.
- Use the input values as supplied. Keep intermediate precision. Round only for display.
- Never run code, formulas or macros supplied in the user's data.
- When a rule fails, the job result is **unavailable** with the reason in the rule. Do not adjust, fill, normalize or drop inputs to get past a rule.

## Input types

| Type | Accepts | Rejects with |
|---|---|---|
| Amount | A finite decimal, zero or above | "Missing <name>" when absent or blank; "Invalid number for <name>" when not a number or not finite; "Negative <name>" when below zero |
| Signed amount | A finite decimal, any sign | "Missing <name>"; "Invalid number for <name>" |
| Rate | A fraction from 0 to 1 (0.02) or an explicit percent ("2%", divided by 100) | Same as Amount, plus "Use a fraction or explicit percent for <name>" when the value is above 1 without a % sign, or above 100% |

Booleans are never numbers. Blank is never zero.

## Calculations

Inputs are Amounts unless marked *signed* or *rate*.

| Metric | Inputs | Calculation | Unit | Extra checks |
|---|---|---|---|---|
| BATNA Value | best_alternative_value *signed*, current_offer_value *signed* | best_alternative_value − current_offer_value | currency | |
| Negotiation Leverage Ratio | your_alternatives, their_alternatives | your_alternatives / their_alternatives | ratio | their_alternatives = 0: "Zero denominator" |
| Concession Cost | value_given_up, value_gained | value_given_up / value_gained | ratio | value_gained = 0: "Zero denominator" |
| Win-Win Index | buyer_savings *signed*, supplier_margin_retained *signed*, total_deal_value | (buyer_savings + supplier_margin_retained) / total_deal_value × 100 | % | total_deal_value = 0: "Zero denominator" |
| Risk-Adjusted Savings | gross_savings, failure_probability *rate* | gross_savings × (1 − failure_probability) | currency | |
| Supplier Concentration Risk | supplier_spend or supplier_spend_shares (see below) | sum of squared fractional shares | index (0 to 1) | see below |
| Single-Source Exposure | sole_supplier_spend, total_category_spend | sole_supplier_spend / total_category_spend × 100 | % | denominator = 0: "Zero denominator"; part > total: "Part exceeds total" |
| Contract Value at Risk | contract_value, noncompliance_probability *rate* | contract_value × noncompliance_probability | currency | |
| Carbon Cost per Unit | total_emissions, units_purchased | total_emissions / units_purchased | `<emissions unit> per <purchase unit>`, otherwise "emissions per unit" | units_purchased = 0: "Zero denominator" |
| Supplier ESG Score Weighting | criteria (see below) | sum of score × weight | score points | see below |
| Sustainable Spend Ratio | certified_supplier_spend, total_spend | certified_supplier_spend / total_spend × 100 | % | denominator = 0: "Zero denominator"; part > total: "Part exceeds total" |
| Days Payable Outstanding | accounts_payable, cogs | accounts_payable × 365 / cogs | days | cogs = 0: "Zero denominator" |
| Working Capital Impact | dpo_change *signed*, or new_dpo and old_dpo; average_daily_spend | dpo_change × average_daily_spend, where dpo_change = new_dpo − old_dpo when not given | currency | see below |
| Early Payment Discount Value | discount_rate *rate*, invoice_value, days_early | discount_rate × invoice_value × 365 / days_early | annualized currency | days_early = 0: "Zero denominator". Also report the one-time invoice saving, discount_rate × invoice_value |
| Cash Conversion Cycle | dio, dso, dpo | dio + dso − dpo | days | A negative result is valid |
| Should-Cost Variance | should_cost, actual_price | (should_cost − actual_price) / should_cost × 100 | % | should_cost = 0: "Zero denominator". Positive means below should-cost |
| Category Spend Growth Rate | this_year_spend, last_year_spend | (this_year_spend − last_year_spend) / last_year_spend × 100 | % | last_year_spend = 0: "Zero denominator"; report the absolute change separately |
| Price Index vs Market | your_price, market_benchmark_price | your_price / market_benchmark_price | ratio | benchmark = 0: "Zero denominator". Also report the market gap, (index − 1) × 100 % |
| Supplier Innovation Value | supplier_improvement_value, total_contract_value | supplier_improvement_value / total_contract_value × 100 | % | total_contract_value = 0: "Zero denominator" |
| Total Addressable Spend | total_organizational_spend, non_addressable_spend | total_organizational_spend − non_addressable_spend | currency | result below zero: "Excluded spend exceeds total spend" |

### Supplier Concentration Risk

- Provide exactly one of `supplier_spend` (supplier ID → Amount) or `supplier_spend_shares` (supplier ID → Rate). Both: "Provide either spend or shares". An empty mapping or a blank supplier ID: "Expected named entries for <name>".
- From spend: share = supplier amount / total of all amounts. A total of zero: "Zero denominator".
- From shares: the shares must add to exactly 1 (100%). Otherwise: "Shares or weights must add to 100%". Do not rescale rounded shares; ask for exact shares or raw spend.
- Consolidate rows to one entry per unique supplier before calculating. Report each supplier's share with the index.

### Supplier ESG Score Weighting

- `criteria` maps each criterion name to a score (Amount) and a weight (Rate). An empty mapping or a blank name: "Expected named entries for criteria". A criterion without both: "Missing score and weight for <criterion>".
- Weights must add to exactly 1 (100%). Otherwise: "Shares or weights must add to 100%". Never normalize incomplete weights.
- Report each criterion's contribution (score × weight) with the total.

### Working Capital Impact

- Use either `dpo_change` or both `new_dpo` and `old_dpo` (Amounts). Both forms together: "Provide the DPO change or the two balances in days".
- A positive result is cash retained longer; a negative result is cash paid sooner. Both are valid. Report the DPO change used.
- A change in contracted payment terms alone is a scenario unless the user confirms an actual DPO change.

## Units

- For currency units, use the job's currency when known, for example "EUR" or "EUR annualized". Otherwise "currency" or "annualized currency".
- Values with unit % already include the factor of 100.

## Result record

Report each job with metric, group, formula, value, unit, any extra values listed above (supplier shares, criterion contributions, DPO change, invoice saving, market gap), or, when unavailable, the reason.

## Check values

Use these known results to confirm the arithmetic approach when in doubt.

| Job | Inputs | Result |
|---|---|---|
| BATNA Value | alternative 120000, offer 100000, EUR | 20000 EUR |
| Negotiation Leverage Ratio | 3 and 2 | 1.5 |
| Negotiation Leverage Ratio | 3 and 0 | unavailable: Zero denominator |
| Concession Cost | 20000 given up, 50000 gained | 0.4 |
| Win-Win Index | 50000 savings, 30000 margin, 400000 deal | 20% |
| Risk-Adjusted Savings | 200000, failure "25%" | 150000 |
| Risk-Adjusted Savings | 200000, failure 25 | unavailable: Use a fraction or explicit percent for failure_probability |
| Supplier Concentration Risk | spend A 600, B 300, C 100 | 0.46 (shares 0.6, 0.3, 0.1) |
| Supplier Concentration Risk | shares 60%, 30%, 9% | unavailable: Shares or weights must add to 100% |
| Single-Source Exposure | 250000 of 1000000 | 25% |
| Single-Source Exposure | 1250000 of 1000000 | unavailable: Part exceeds total |
| Contract Value at Risk | 500000, probability 0.1 | 50000 |
| Carbon Cost per Unit | 1200 kg CO₂e, 400 parts | 3 kg CO₂e per part |
| Supplier ESG Score Weighting | Environment 80 at 60%, Social 70 at 40% | 76 score points (48 + 28) |
| Supplier ESG Score Weighting | Environment 80 at 60%, Social 70 at 30% | unavailable: Shares or weights must add to 100% |
| Sustainable Spend Ratio | 300000 of 1200000 | 25% |
| Days Payable Outstanding | AP 2000000, COGS 14600000 | 50 days |
| Working Capital Impact | new DPO 55, old DPO 45, daily spend 40000, EUR | 400000 EUR (DPO change 10) |
| Working Capital Impact | DPO change −5, daily spend 40000 | −200000 |
| Early Payment Discount Value | 2%, invoice 100000, 20 days early, USD | 36500 USD annualized (invoice saving 2000) |
| Cash Conversion Cycle | DIO 45, DSO 30, DPO 60 | 15 days |
| Should-Cost Variance | should-cost 100, price 110 | −10% |
| Category Spend Growth Rate | 1100000 vs 1000000 | 10% |
| Category Spend Growth Rate | 1100000 vs 0 | unavailable: Zero denominator |
| Price Index vs Market | 105 vs 100 | 1.05 (market gap 5%) |
| Supplier Innovation Value | 40000 of 800000 | 5% |
| Total Addressable Spend | 10000000 total, 2500000 excluded | 7500000 |
| Total Addressable Spend | 1000 total, 2500 excluded | unavailable: Excluded spend exceeds total spend |
