# Contributing to Debt Payoff Planner Premium

## How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

## Development Setup

1. Clone your fork
2. Open `index.html` in a browser
3. Edit the file — all HTML, CSS, and JS live in a single file
4. Refresh the browser to see changes

No build tools, package managers, or dev servers required.

## Code Style

- The project is a single HTML file by design — keep it that way unless there's a strong reason to split
- Use CSS custom properties (defined in `:root`) for colors and shadows
- Keep JavaScript in the single IIFE at the bottom of the file
- Use `const` and `let` — no `var`
- Format currency with the `money()` helper
- Parse numeric inputs with the `num()` helper
- Prefix DOM query helpers: `$()` for single elements, `$$()` for collections

## Reporting Bugs

Please open an issue with:
- A clear description of the bug
- Steps to reproduce
- Expected vs actual behavior
- Screenshots if applicable
- Browser and device info (this is a mobile-first app, so platform matters)

## Feature Requests

Open an issue with the "enhancement" label describing:
- The feature you'd like
- Why it would be useful
- Any implementation ideas
