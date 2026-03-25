# 🚀 Debt Payoff Planner Premium

A premium, mobile-first debt payoff planner with rollover logic, real-time strategy comparison, payment growth tracking, and an optional debt-vs-invest decision engine — all in a single HTML file with zero dependencies.

## ✨ Features

- **Multi-loan management** — Add, edit, and delete loans with balance, APR, and minimum payment fields
- **Three payoff strategies** — Avalanche (highest APR first), Snowball (lowest balance first), and Manual (custom priority order)
- **Real-time comparison engine** — Side-by-side strategy cards showing months to payoff, total interest, and first payoff milestone with one-tap switching
- **Payment growth tracking** — Visualizes the snowball/avalanche rollover effect as loans are cleared and freed payments cascade into the next target
- **Month-by-month timeline** — Detailed breakdown of each payment period including interest, principal, rollover amounts, and payment path
- **Debt vs. Invest comparison** — Compare using a lump sum to pay debt vs. investing it over the same timeframe with configurable APY, APM, and compounding frequency
- **Long-term decision impact** — Extended comparison modeling lump sum, monthly contributions, or both over a multi-year horizon with cash-flow-aware assumptions
- **Show-your-work math** — Expandable long-form math sections throughout so every number can be verified
- **Income & cash tracking** — Optional fields for monthly passive income, available cash, and paycheck amounts
- **Lump sum support** — Apply a one-time extra payment distributed across loans by strategy priority
- **Mobile-first responsive design** — Collapsible card-based UI with smooth animations, optimized for phones and tablets
- **Zero dependencies** — Pure HTML, CSS, and vanilla JavaScript in a single file

## 🛠️ Tech Stack

- HTML5
- CSS3 (CSS custom properties, responsive grid, gradients, animations)
- Vanilla JavaScript (no frameworks or libraries)

## 📦 Quick Start

1. Clone the repo
   ```bash
   git clone https://github.com/YOUR_USERNAME/debt-payoff-planner.git
   ```
2. Open `index.html` in any browser
3. Start adding your loans and comparing strategies

No build step, no dependencies, no server required.

## 📖 Usage

1. **Set your income & cash** — Enter monthly passive income, available cash, and optional paycheck in the top section
2. **Configure your strategy** — Set your total monthly debt budget, optional lump sum, and pick a starting strategy
3. **Add your loans** — Click "Add Loan" and fill in name, balance, APR, and minimum payment for each debt
4. **Compare strategies** — The comparison engine instantly shows Avalanche vs. Snowball vs. Manual with a "Best by math" badge on the winner — tap any card to switch
5. **Review the timeline** — Scroll through the month-by-month breakdown to see exactly where every dollar goes
6. **Run the invest comparison** — Open "Payoff vs Invest Comparison" to model whether your money works harder paying debt or invested at a given return rate
7. **Check long-term impact** — Configure the extended comparison to see how the decision plays out over 5, 10, or 20+ years

## 🧮 How the Math Works

Every calculation section includes an expandable "Show long-form math" panel. Key formulas:

- **Monthly interest** = balance × (APR ÷ 12 ÷ 100)
- **Investment future value** = principal × (1 + rate ÷ compounds)^(compounds × years)
- **Debt-side projected value** = amount × (1 + monthly rate)^months
- **Rollover logic** = after each loan clears, its minimum payment cascades to the next target in priority order

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## 📄 License

This project is licensed under the MIT License — see [LICENSE](LICENSE).

## 📋 Changelog

See [CHANGELOG.md](CHANGELOG.md) for version history.
