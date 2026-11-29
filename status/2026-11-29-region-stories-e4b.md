# 2026-11-29 region-stories: E4b camera for Volcano and Caldera

- Change: in `driveLocalCam` (prototype/timemachine.html), the camera distance is multiplied by `lerp(1, 0.4, band(a, 3.45, 2.84, 0.1))`, so from about 3.45 to 2.84 Ma (Volcano, Caldera) the view comes in to 40% of the usual distance, and the eruption fills about a third of the frame. Outside that window nothing changes.
- Interpretation: "about a third of the frame" is read as the eruption filling about a third of the frame width. The 0.4 factor is a judgement and was not measured on screen.
- Checks: `node tests/lint_js.mjs` passes. Functional browser suite: see the result recorded in the PR #66 update.
- Not checked: a headless screenshot at the Volcano and Caldera steps, and how the frame looks on a phone. Owner should look at these on the Mac.
- Next: E5 globe relief (region-stories, per AUTOPILOT.md).
