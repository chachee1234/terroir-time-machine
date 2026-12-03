# 2026-12-03 region-stories: E6 soil section readability

- Change: each soil layer in the section column has a small sand, silt and clay bar beside its label (same colours as the tour summary: sand pale, silt tan, clay red). The section note now shows two lines, with a More / Less toggle for the rest (`#xsNote.clamp`, `#xsMore`). The note's first sentence now says what the bars are.
- Checks: `node tests/lint_js.mjs` passes. Functional browser suite: 28 of 28 (the soil test and the tour test both ran).
- Not checked on screen: how the bars look at phone width and how the two-line clamp reads with long notes. Owner check on the Mac.
- Next queue item: E7 is owner's-Mac only (skipped in cloud runs), so the next cloud step is the first item after it: the next region queue item (S2 Petaluma Gap needs E2, blocked) — see AUTOPILOT.md.
