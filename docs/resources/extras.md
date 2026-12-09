# Extras — Alchemical 20mm Calibration Cube

<span class="alch-pill">Active</span> <span class="alch-pill alch-pill--muted">Calibration</span> <span class="alch-pill alch-pill--muted">CC BY-NC 4.0</span>

Inspired by the **Voron** Calibration Cube, the **Alchemical 20mm Calibration Cube** (`20.00 × 20.00 × 20.00 mm`) gives you a quick, all-in-one health check of your printer and filament profile before committing spool time to tight-tolerance Alchemical-3D hardware.

---

## What It Tests in One Print

- **Dimensional Accuracy:** Measure X, Y, and Z outer faces against the `20.00 mm` nominal envelope.
- **Overhangs:** Check surface quality across angled overhang geometry.
- **Bridging:** Inspect unsupported horizontal bridge spans.
- **Pressure Advance:** Evaluate corner crispness and extrusion transitions.
- **Circular Accuracy:** Check roundness on curved and cylindrical features.

---

## Verified STL Manifest

| File | Outer Envelope (`X × Y × Z`) | Solid Volume | Notes |
| :--- | :---: | :---: | :--- |
| `Alch_Cube_20mm_V4.stl` | `20.00 × 20.00 × 20.00 mm` | `4.40 cm³` | Calibration cube mesh (`V4`) |
| `Alchemical_20mm_Cube.stl` | `20.00 × 20.00 × 20.00 mm` | `4.35 cm³` | Calibration cube mesh ([Printables #318865](https://www.printables.com/model/318865-alchemical_20mm_cube)) |

---

## Dialing In Polymer Shrinkage

Structural polymers like **ABS**, **ASA**, and **PC** contract as they cool. Measuring shrinkage before printing bearings, O-ring grooves, and heat-set bores saves you from reprinting structural parts later:

1. Slice and print the cube using the exact filament, chamber temperature, and `Print_Settings.md` profile you plan to run for your build.
2. Let the cube cool completely to room temperature, then measure X, Y, and Z with calipers (avoiding first-layer elephant's foot).
3. Calculate your per-axis slicer scale multiplier as `scale_factor = 20.00 / measured_mm`, then enter that compensation into your slicer's shrinkage or XY/Z scaling settings.

---

## Download & Repository Links

- **GitHub Repository:** [github.com/Alchemical-3D/Extras](https://github.com/Alchemical-3D/Extras)
- **Printables Release (`#318865`):** [Alchemical_20mm_Cube on Printables](https://www.printables.com/model/318865-alchemical_20mm_cube)
- **License:** Creative Commons Attribution-NonCommercial 4.0 International (`CC BY-NC 4.0`)

***
*Documentation prepared with AI editorial assistance • Engineered & maintained by Alchemical-3D.*
