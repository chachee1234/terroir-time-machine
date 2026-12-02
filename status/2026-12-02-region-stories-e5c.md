# 2026-12-02 region-stories: E5c inland sea labels

- Change: "Caspian Sea" and "Black Sea" labels (`#seaC`, `#seaB`, class `pin`) on the stylised globe. Each label sits at a fixed unit-sphere point (lon/lat in the same convention as the globe shader) and shows only when that point faces the camera and the map is stylised (no present-day relief, no plate model). They are hidden in the block view.
- Judgement: label points are approximate centres (Caspian 50.5 E, 41.5 N; Black Sea 34.5 E, 43.5 N), chosen by eye.
- Checks: `node tests/lint_js.mjs` passes. Functional browser suite: 28 of 28.
- Not checked on screen: label placement at different zooms and on a phone. Owner check on the Mac.
- E5 is complete (E5a, E5b, E5c). Next queue item: E6 (soil section readability).
