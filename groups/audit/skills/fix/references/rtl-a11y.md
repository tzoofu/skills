# RTL and Accessibility Check

Read-only. Findings here are UI trade-offs: they always go to **Needs you**, never auto-fixed.
Report `file:line | what goes wrong | proposed fix`. Test with real Hebrew strings, not lorem ipsum.

## RTL (Hebrew-first)

- **Direction**: `<html dir="rtl" lang="he">` (or per-locale); Compose uses `LayoutDirection.Rtl` from the locale, not hard-coded.
- **Physical vs logical**: `margin-left`, `padding-right`, `left:`, `text-align:left`, `float`, Tailwind `ml-/pr-/left-/text-left` break in RTL. Use `margin-inline-*`, `ps-/pe-/ms-/me-/start-/end-`, `text-start`. In Compose use `start`/`end`, never `left`/`right`.
- **Mirrored icons**: back/forward arrows, chevrons, progress, send, list bullets flip. Logos, clocks, media play, phone and checkmarks do not.
- **Mixed direction**: English names, numbers, URLs, emails and phone numbers inside Hebrew text need `<bdi>`/`dir="auto"` or Unicode isolates; check punctuation at line ends.
- **Layout**: flex/grid row order and absolute positions, sliders and carousels, drawers opening from the wrong side, scroll start position, tables and form label alignment.
- **Formatting**: dates, numbers, currency (`₪`), plurals and sorting via `Intl`/`Locale`, not string concatenation.
- **Text**: no clipped or overflowing strings (Hebrew words differ in length), fonts with Hebrew glyphs, no text baked into images.

## Accessibility

- Every control has an accessible name (`aria-label`, `contentDescription`, a real `<label>`); icon-only buttons included.
- Real elements (`button`, `a`, `input`) instead of clickable `div`s; headings in order; one `h1`.
- Keyboard: every action reachable, visible focus, no focus trap, logical tab order (RTL reverses it).
- Contrast at least 4.5:1 for text, 3:1 for large text and UI parts; state not shown by color alone.
- Touch targets at least 44px (48dp on Android); text scales to 200% without breaking.
- Images and decorative elements have `alt`/`contentDescription` or are hidden from assistive tech; forms show errors in text, tied to the field.
- Motion respects `prefers-reduced-motion`.

## Verifying

With the Playwright MCP, load key pages at desktop and mobile widths with `dir=rtl`, take a snapshot, and check the points above. Cite what you saw; never claim a visual defect from code alone.
