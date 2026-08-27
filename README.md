# ATUWORKS — AGPS 3093 course materials

## shadow-sweep.html — Structural Shadow Sweep

Single-file teaching animation for the greenhouse orientation lab: computes how
structural shadows move in an east–west vs north–south oriented 30×96 ft house
(plan view, real solar geometry) and integrates the light each bench cell
receives into daily light integrals, season totals, and days-to-finish per
bench zone.

- Fully self-contained: no network, no build step, no storage. Runs from a
  Blackboard file drop, a USB stick, or `file://`.
- Solar geometry (declination, altitude, azimuth, shadow projection) is
  physically computed and commented for audit in the `SOLAR GEOMETRY` section.
- Built-in self-test: at 45°N on Dec 21 (10:00–14:00 solar), E–W member shadow
  bands travel ≈ 0.5 building-heights, N–S members ≈ 3.3. Shown in the page's
  audit panel and logged to the console.
- Stated approximations are listed in the page's "Model notes" section.
