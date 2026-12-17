# TCS vs Infosys, Wipro and HCLTech: peer benchmark and DCF

A learning project, not investment advice. **The data is real and public**: each company's results for the year to 31 March 2026 (FY26) and NSE share prices on 11 December 2026. Every input in the workbook carries a source ID that links to a filing or news page (26 sources).

**Files**
- `TCS_Peer_Benchmark_and_DCF.xlsx`: raw data and sources, a peer benchmark, DCF assumptions, bear, base and bull DCFs, a valuation summary with a sensitivity table, takeaways and a glossary. All results are formulas; the yellow cells are judgement calls you can change.
- `TCS_Peer_Benchmark_and_DCF.pptx`: a 7-slide summary with speaker notes.

**What the data shows**
- TCS has the best core operating margin of the four, 25.0% excluding one-offs against a peer average of 18.7%, and the highest return on equity, 45%.
- It is also the only one of the four shrinking in constant currency (-2.4%, against Infosys +3.1% and HCLTech +3.9%). A weaker rupee lifted everyone's rupee growth.
- TCS trades at 19.5x reported profit (18.1x before one-off charges), above Infosys (16.6x) and Wipro (14.8x) and below HCLTech (25.0x).
- The base-case DCF gives about Rs 2,358 per share, roughly 11% below the Rs 2,647 market price. Bear case Rs 1,774, bull case Rs 3,086, probability-weighted (25/50/25) Rs 2,394. A discount rate near 11% instead of 11.7% would justify today's price.

**Method:** five years of free cash flow to the firm, discounted at a 11.7% WACC (7.38% risk-free rate, beta 0.8, equity risk premium 5.5%), plus a terminal value at 5% growth (74% of enterprise value). Cash is added; leases, borrowings and minority interests are deducted. The value is dated 31 March 2026, rolled forward to 11 December 2026 at the cost of equity, less the Rs 55 per share of dividends paid since March.

**Checks:** the DCF was rebuilt independently from the raw inputs and matches the workbook to the rupee. TCS figures were checked against its FY26 results release and fact sheet, and the TCS, Infosys and HCLTech prices against a market report for 11 December 2026.

**Limits**
- The model uses the March 2026 balance sheet and FY26 results. TCS has since reported Q2 FY27 revenue up 11.2% in rupees, above the 5.5% growth assumed for FY27, so the base case may be conservative. Refresh the base year before relying on the value.
- Beta, the equity risk premium and all forecasts are judgement calls, not sourced facts. Treat the sensitivity table as more important than any single number.
- Share prices come from a market-wrap website, not directly from NSE. Wipro's margin is its IT Services segment margin, and a few peer figures are derived (flagged in the `Raw_Data` notes).
