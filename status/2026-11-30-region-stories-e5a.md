# 2026-11-30 region-stories: E5a globe land relief

- Change: in the globe shader (prototype/timemachine.html, land colour `lc`), land brightness is scaled by the Earth relief texture already in assets/globe/relief.png: 0.93 on the lowlands to 1.08 above about 2.5 km. Shapes, colours and the plate tints are unchanged.
- Judgement: the relief is present-day, so on deep-time continents this is a faint cue only, not a reconstruction. The strength (0.93 to 1.08) was chosen by eye and not measured on screen.
- Checks: `node tests/lint_js.mjs` passes. Functional browser suite: 28 of 28 (see the PR #66 update).
- Split: E5 is now E5a (done) and E5b (inland seas: label or stop drawing as dark holes), per the owner's split rule.
- Next: E5b on region-stories.
