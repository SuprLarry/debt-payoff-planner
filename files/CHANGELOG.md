# Changelog

All notable changes to this project will be documented in this file.

## [v7.0.0] - 2026-03-25

### Added
- Multi-loan management with add/delete functionality
- Avalanche, Snowball, and Manual payoff strategy simulation
- Real-time strategy comparison engine with one-tap switching
- Payment growth tracking with rollover visualization
- Month-by-month payment timeline (up to 24 months displayed)
- Debt vs. Invest short-term comparison with configurable APY/APM and compounding
- Long-term decision impact comparison (lump sum, monthly contribution, or both)
- Cash-flow-aware assumptions toggle (after-debt vs. before-debt monthly budgeting)
- Expandable long-form math panels for every calculation
- Income & cash section (passive income, available cash, paycheck)
- One-time lump sum payment distribution
- Collapsible card-based UI sections
- Budget feasibility warnings when minimums exceed budget
- Flash animations on metric changes
- Mobile-first responsive layout with desktop grid enhancements

### Technical
- Single-file architecture — HTML, CSS, and JS in one document
- Pure vanilla JavaScript with no external dependencies
- CSS custom properties for theming
- Responsive grid layout with 820px breakpoint
- 360-month simulation ceiling as a safety cap
