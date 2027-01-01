# ADVAN A048 — Assetto Corsa Tyre File Generator

Standalone browser tool (zero dependencies, works offline) that generates Assetto Corsa `tyres.ini` and all 8 associated `.lut` files anchored to a `235/45R17` Yokohama ADVAN A048 semislick base tyre.

**Live Site:** https://ansumannayak2006.github.io/ac-a048-tyre-generator/

## Features
- **Square & Staggered (F / R)** setups with custom width (`mm`), aspect ratio (`%`), rim diameter (`in`), optional rim width (`J` stretch/pinch scaling), cold pressures, and filename prefix.
- Generates `tyres.ini` + `tyre_<W>_dy.lut`, `tyre_<W>_dx.lut`, `tyre_<W>_camber_spring.lut`, `tyre_semi_dcamber.lut`, `tyre_semi_fl.lut`, `tyre_semi_fs.lut`, `tyre_semi_perfcurve.lut`, and `tyre_semi_wearcurve.lut`.
- **Live Canvas charts** comparing base `235/45R17` vs generated curves (DY, DX, Camber Spring).
- **Delta table** and built-in warnings for outer-diameter shifts (`BASEY` / `ROD_LENGTH`), rim stretch/pinch, and **AWD F/R diameter mismatch (`> 0.5%`)**.
- **One-click ZIP export** (pure client-side JS) plus single-file copy/download.

## Realism & Limits
- Exact geometry (`RADIUS` and Kunos `+1"` `RIM_RADIUS` lip rule).
- Scales vertical stiffness (`RATE`), `DAMP`, `ANGULAR_INERTIA`, `FLEX_GAIN`, `RELAXATION_LENGTH`, peak slip angle, and contact-patch load-reference grip (`~+1%` μ per `+20 mm` width, adjustable via dropdown).
- Keeps rubber-compound curves (`perfcurve`, `wearcurve`, `fl`, `fs`, and default `dcamber`) anchored to the base A048 compound.
- Base high-speed grip sits ~`11–17%` above Kunos's legacy `lotus_exige_240` A048 due to modern CSP-style `SPEED_SENSITIVITY=0.0010` and gentler high-load falloff.
- Always double-check ride height (`BASEY` / `ROD_LENGTH`), fender clearance, and hot pressures (`~30 psi` target) in AC's *Suspensions / Car Physics* app.
