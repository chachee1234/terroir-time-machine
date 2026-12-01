# 2026-12-01 region-stories: E5b inland seas, colour part

- Change: in the globe shader (prototype/timemachine.html, after `ocean`), the Caspian (lon 46.5–54.5, lat 36.5–47.2) and the Black Sea (lon 27.5–41.6, lat 41–46.5) are drawn in one lake colour instead of the dark deep-water colour. The change applies only to the stylised map (not present-day relief, not plate-model mode), and land is untouched.
- Judgement: the boxes are rough and may include a little coast. Colour chosen by eye, not measured on screen.
- Checks: `node tests/lint_js.mjs` passes. Functional browser suite: 28 of 28.
- Split: E5b is now E5b (colour, done) and E5c (labels, next). E4 was also split into E4a and E4b in AUTOPILOT.md, both ticked (they were done on 2026-11-29 but not ticked).
- Owner check on the Mac: the Caspian and Black Sea on the globe at deep time.
