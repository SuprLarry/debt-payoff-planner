# Formulas & Simulation Logic

This document covers the core math and algorithmic logic behind the Debt Payoff Planner.

## Debt Simulation

### Monthly Interest
```
monthly_rate = APR / 100 / 12
interest = balance × monthly_rate
```

### Payment Priority (per month)
1. Accrue interest on all open loans
2. Pay the minimum on every open loan
3. Distribute remaining budget to the highest-priority loan (determined by strategy)
4. If a loan clears mid-distribution, cascade the remainder to the next target

### Strategy Ordering
- **Avalanche**: Sort by APR descending (ties broken by lowest balance)
- **Snowball**: Sort by balance ascending (ties broken by highest APR)
- **Manual**: Sort by user-assigned priority number ascending

### Lump Sum
Applied before the monthly loop begins. Distributed in strategy priority order — each loan absorbs as much as possible before passing the remainder to the next.

### Feasibility Check
If the sum of all minimum payments exceeds the monthly budget, the strategy is marked infeasible and the simulation halts.

### Safety Cap
Simulation stops after 360 months (30 years) regardless.

## Debt vs. Invest Comparison (Short-Term)

### Investment Future Value
```
periodic_rate = APY / compounds_per_year
periods = compounds_per_year × (months / 12)
ending_value = principal × (1 + periodic_rate) ^ periods
```

### Debt-Side Projected Value
Uses the APR of the first loan targeted by the selected strategy:
```
monthly_rate = target_loan_APR / 100 / 12
projected_value = amount × (1 + monthly_rate) ^ months
```

### APY ↔ APM Conversion
```
APM = ((1 + APY/100) ^ (1/12) - 1) × 100
APY = ((1 + APM/100) ^ 12 - 1) × 100
```

## Long-Term Decision Impact

### Monthly Investment Rate
```
monthly_rate = (1 + APY) ^ (1/12) - 1
```

### Lump Sum Growth
```
ending_value = principal × (1 + monthly_rate) ^ months
```

### Future Value of Monthly Contributions
```
FV = payment × ((1 + monthly_rate) ^ months - 1) / monthly_rate
```

### Invest-Now Path
- Lump part: full `compareAmount` grown for entire timeframe
- Monthly part: `investNowMonthlyContribution` contributed every month for entire timeframe

### Debt-First Path
- Lump part: only the `leftover` (compareAmount minus what was needed for payoff) grown for entire timeframe
- Monthly part: full `debtFirstMonthlyContribution` contributed only for months remaining after payoff

### Cash-Flow Assumptions
- **After-debt mode**: Monthly contribution is extra cash beyond required debt payments — invest-now path uses the full amount
- **Before-debt mode**: Monthly contribution is total cash — invest-now path subtracts current required debt payments from the monthly contribution to keep things fair
