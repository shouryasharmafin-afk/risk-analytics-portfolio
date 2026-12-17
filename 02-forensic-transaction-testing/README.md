# Forensic Transaction Testing (Meridian Components, fictional)

**Data:** 2,501 synthetic payments (about ₹17.3 crore) made between April 2025 and March 2026, with 157 vendors and 80 employees in the master data. Meridian Components is a fictional company.

**File:** `Meridian_Analysis_Corrected.xlsx` (payments, vendors, employees, approval policy, test log, pivots, Benford's law test, scorecard, control findings).

**Tests run:** duplicate invoices, same amount and date with different invoice numbers, payments just under the ₹50,000 approval limit, round amounts, weekend payments, payments before a vendor was onboarded, vendor bank accounts that match employee accounts, the same person approving and posting, and first-digit (Benford) patterns.

**Result:** about ₹89.5 lakh of potential exposure across seven counted findings, each linked to a failed control with a recommended fix (see the `control` sheet). Two further observations are already inside those amounts, and one vendor with an unnatural first-digit pattern (₹33.2 lakh of payments) is flagged but not counted because confidence is low. Of 97 round-amount payments, 69 were judged routine.

**Status:** the findings memo and slide deck are still to be added. A comparison against the planted-issues answer key is still to be done.
