# Alinor Procurement Calculator

Are we paying above market? How much cash would longer payment terms free up? What share of our spend has no backup supplier?

Alinor Procurement Calculator covers 20 ways to evaluate a deal, compare suppliers and understand procurement spend. Ask a question, paste figures or upload a spreadsheet. Each result shows the formula, inputs and unit.

## Calculations

| Area | Calculation | Formula | Unit |
|---|---|---|---|
| Negotiation | BATNA Value | Best alternative value − current offer value | currency |
| Negotiation | Negotiation Leverage Ratio | Your alternatives / their alternatives | ratio |
| Negotiation | Concession Cost | Value given up / value gained | ratio |
| Negotiation | Win-Win Index | (Buyer savings + supplier margin retained) / total deal value | % |
| Supplier risk | Risk-Adjusted Savings | Gross savings × (1 − failure probability) | currency |
| Supplier risk | Supplier Concentration Risk | Sum of squared supplier spend shares | index |
| Supplier risk | Single-Source Exposure | Sole-supplier spend / total category spend | % |
| Supplier risk | Contract Value at Risk | Contract value × non-compliance probability | currency |
| Sustainability | Carbon Cost per Unit | Total emissions / units purchased | emissions per unit |
| Sustainability | Supplier ESG Score Weighting | Sum of score × weight per criterion | score points |
| Sustainability | Sustainable Spend Ratio | Certified supplier spend / total spend | % |
| Cash flow | Days Payable Outstanding | Accounts payable / COGS × 365 | days |
| Cash flow | Working Capital Impact | DPO change × average daily spend | currency |
| Cash flow | Early Payment Discount Value | Discount rate × invoice value × 365 / days early | annualized currency |
| Cash flow | Cash Conversion Cycle | DIO + DSO − DPO | days |
| Pricing and spend | Should-Cost Variance | (Should-cost − actual price) / should-cost | % |
| Pricing and spend | Category Spend Growth Rate | (This year − last year) / last year | % |
| Pricing and spend | Price Index vs Market | Your price / market benchmark price | ratio |
| Pricing and spend | Supplier Innovation Value | Supplier improvement value / total contract value | % |
| Pricing and spend | Total Addressable Spend | Total spend − non-addressable spend | currency |

The calculator uses the figures, assumptions and benchmarks you supply. It never invents prices, probabilities, certifications, emissions factors or supplier margins, and it reports a result as unavailable, with the reason, when an input is missing or inconsistent.

## Example questions

- "Are we paying above or below market?"
- "Are we relying too heavily on a few suppliers?"
- "How much cash would we free up by paying ten days later?"
- "What's the annualized value of this early payment discount?"

## Components

- One skill, `procurement-calculations`, with a formula catalog (`references/metrics.json`), calculation and validation rules (`references/calculation-rules.md`) and example questions (`references/prompts.json`).
- The plugin contains only Markdown, JSON and image files. It ships no scripts or executables.

## What the plugin runs, sends and stores

- The plugin runs nothing itself. To calculate a result, Claude follows the rules in `calculation-rules.md` and may write and run its own calculation code in the conversation's code tool, under the same permissions as any other request.
- The plugin makes no network requests and sends no data to Alinor or any other service.
- It has no MCP servers, hooks, agents or connectors. It does not connect to your ERP, access an Alinor account or place orders.
- It stores nothing. It works only with figures and files you provide in the conversation.

## Setup

No configuration or credentials are needed.

## Support

https://alinor.ai/faq/

## License

Proprietary. Copyright (c) 2026 Alinor. All rights reserved. See `LICENSE`.
