# DCF Valuation Calculator

A simple, fully-client-side discounted cash flow model. Project free cash flows,
discount them to present value, and back into an intrinsic share price — with a
live sensitivity table that shows how much the answer depends on your assumptions.

**Live demo:** https://tannerfitz.github.io/dcf-calculator/

## Inputs
- Last fiscal year revenue, shares outstanding, net debt
- Optional current stock price (for over/undervalued comparison)
- Revenue growth Y1–Y5 (independent per year)
- Operating margin, tax rate, capex as % of revenue
- WACC and terminal growth rate

## Outputs
- Year-by-year projected revenue, operating income, NOPAT, capex, FCF, PV
- Terminal value and PV of terminal value
- Enterprise value → equity value → **fair value per share**
- Comparison to current price (% over/undervalued)
- 5×5 sensitivity table varying WACC and terminal growth
- Bar chart of nominal vs. present-value FCF over the 5-year forecast

## Stack
Pure HTML + JS + Chart.js. No backend. Deployed via GitHub Pages.

## Caveats
This is a simplified DCF — real models add depreciation/amortization back to NOPAT
and subtract working-capital changes. The valuation framework is identical.
