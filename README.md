# Debt Payoff Planner

A free, single-file offline web app for comparing **Avalanche** (highest interest rate first) versus **Snowball** (smallest balance first) debt payoff order in Australian dollars (A$).

- **Try it free in your browser:** https://airt-gallery.github.io/debt-payoff-planner/
- **More free AiRT Official builds:** https://github.com/airt-gallery

## Features

- Enter multiple debts with balance (A$), annual interest rate (% p.a.) and minimum monthly repayment (A$).
- Add an extra monthly repayment using quick-tap chips (A$0, +A$100, +A$200, +A$350, +A$500) or a custom amount, with automatic rollover of cleared minimum repayments into the next priority debt.
- Switch between **Avalanche (highest rate first)** and **Snowball (smallest balance first)** tabs and view a side-by-side comparison of debt-free timeline, total interest and first debt cleared.
- Three live summary cards: **Debt-free in** (months/years + estimated date), **Total interest** (with savings vs minimums only), and **Total balance**.
- Numbered visual payoff order bars showing the month each debt clears and its estimated interest.
- Pre-loaded with a made-up three-debt household demo (Store Card, Credit Card, Car Loan).
- Live-editable debt cards, Add a debt form, two-tap Remove, Copy plan as plain text, Load demo and two-tap Reset all.
- Runs from one `index.html` file with no accounts, no bank logins, no internet, and no external fonts, scripts or images. Data stays on your device in `localStorage`.

## Notes

- **General guide only — not financial advice.** Estimates use simple monthly interest and assume steady repayments with no extra fees or new spending. All demo figures are made up.
- Built by MSTR BLDR for **AiRT Official**, sponsored by [BizWithAi.ai](https://bizwithai.ai/training.html).
