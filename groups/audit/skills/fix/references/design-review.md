# Design Review (report-only)

Never edit UI from this file. Every finding goes to **Needs you** with 3-4 variants so the user
chooses. Judge from the running app (Playwright MCP screenshots at desktop and mobile widths), not
from code alone.

## Signs of generic, AI-looking UI

- Default purple/blue gradients, glowing shadows, glassmorphism everywhere.
- Emoji used as icons; mixed icon sets or stroke weights.
- Inconsistent spacing, radius, font sizes, or one-off colors that are not tokens.
- Weak hierarchy: everything the same weight, no clear primary action, walls of cards.
- Every card has the same shape and a colored edge or accent border (never propose adding these).
- Placeholder copy, lorem ipsum, "Welcome back!" boilerplate, unrealistic sample data.
- Missing states: empty, loading, error, disabled, long text, one item vs. hundreds.
- Desktop-first layouts that break on mobile; RTL ignored (see `references/rtl-a11y.md`).

## Reporting

For each finding: where it is (screen, component), what looks wrong and why, and **3-4 variants**
(for example: minimal, denser, more expressive) each with the trade-off in one line, plus your
recommendation. Do not implement any variant until the user picks one.
