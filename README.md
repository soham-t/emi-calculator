# Home loan EMI planner

A single-page, forward-looking home loan payment planner.

- Inputs: current interest rate, moratorium end month, total loan disbursed and principal prepaid (₹ lakh).
- Before the moratorium ends it shows interest-only (pre-EMI) payments; from the first EMI it recalculates the EMI every month from the balance, rate and months left, so the loan end date stays fixed.
- Any change applies from the next payment date. The schedule always starts at the next payment after today (12, 24 or 36 months).
- Every change is kept in a dated history so EMI principal already repaid can be replayed.
- Inputs are saved only in the visitor's browser (localStorage). Nothing is sent anywhere and no loan figures are stored in this repository.

Open `index.html` in any browser, or publish with GitHub Pages (Settings → Pages → Deploy from branch `main`, folder `/`).
