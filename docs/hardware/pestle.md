---
description: Swiveling gantry-mounted NEMA 14 + BMG rotational Bowden extruder minimizing PTFE length and Pressure Advance without direct-drive toolhead weight.
image: assets/images/img_pestle/PestleExploded3_Formatted.png
---

# Pestle Rotational Bowden

<span class="alch-pill">Beta (Rev 1.2)</span> <span class="alch-pill alch-pill--muted">Rotational Bowden</span> <span class="alch-pill alch-pill--muted">GPL v3.0</span>

Builders have argued Direct Drive versus Bowden for years, usually accepting a trade-off between toolhead weight and crisp Pressure Advance. **Pestle** splits the difference by mounting an ultra-lightweight extruder on the X-gantry (or wherever your frame fits it) on a free-rotating pivot, keeping the PTFE tube as short and straight as physically possible as the carriage moves.

![Pestle Rev 1.2 Exploded Assembly](../assets/images/img_pestle/PestleExploded3_Formatted.png){ .alch-showcase-img }

---

## Why Rotational Bowden Works

Because Pestle pivots dynamically toward the toolhead, it removes tight bend radii and excess slack from the filament path. Shorter, lower-friction PTFE routing lets you run lower Pressure Advance ceilings and tighter retraction values than a traditional fixed Bowden setup—all while keeping extruder mass off the print head and preserving the filament buffer that helps smooth out Issue `#6` (`#602`) artifacts.

Pestle shines especially well on Cartesian bedslingers, though it also drops cleanly onto CoreXY and custom frames.

---

## Verified Hardware Specs (`Rev 1.2`)

- **Stepper Motor:** Round `NEMA 14` pancake stepper (`36STH20-1004AHG` / `36STH20-1004AHG-9T`).
- **Extruder Internals:** Standard Bondtech `BMG` internals kit (quality clones acceptable).
- **CAD & Printable Files:** All `7` STL meshes (`61.25 cm³` combined printed volume) and the full `Pestle_Rev-1.2.step` assembly (`81.59 × 115.87 × 127.63 mm` outer envelope) live inside `Releases/1.2/`.
- **Filament Compatibility:** Feeds standard shop filaments including **PLA**, **PETG**, **ABS**, **ASA**, and **TPU**.
- **Firmware Compatibility:** **Klipper** and **Marlin**.

!!! warning "Required Structural Print Materials"
    Parts are modeled to account for **ABS** and **ASA** shrinkage. Because Pestle runs close to a heated bed and a hot stepper motor, **PLA** is not suitable for printing structural parts—and if you test **PETG**, watch the motor mount area closely and reduce stepper current to avoid softening.

---

## Inspiration & Repository Links

Pestle was inspired by the now-defunct Voron Jetpack, and we owe a sincere thanks to the [Voron Design](https://vorondesign.com/) team for everything they have contributed to open-source 3D printing.

- **GitHub Repository (Full BOM, CAD & Assembly Guide):** [github.com/Alchemical-3D/Pestle_Rotational_Bowden](https://github.com/Alchemical-3D/Pestle_Rotational_Bowden)
- **Rev 1.2 CAD & STL Releases:** [Releases/1.2/](https://github.com/Alchemical-3D/Pestle_Rotational_Bowden/tree/main/Releases/1.2)
- **License:** [GPL v3.0 (`LICENSE.md`)](https://github.com/Alchemical-3D/Pestle_Rotational_Bowden/blob/main/LICENSE.md)

***
*Documentation prepared with AI editorial assistance • Engineered & maintained by Alchemical-3D.*
