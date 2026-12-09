---
description: Stationary dual-pump remote pneumatic part-cooling unit with Klipper switching between ambient room air and warm chamber air.
image: assets/images/img_pneuma/Pneuma_Complete_Ext.png
---

# Pneuma Remote Air Cooling

<span class="alch-pill alch-pill--crimson">Alpha</span> <span class="alch-pill alch-pill--muted">Dual-Pump Pneumatic</span> <span class="alch-pill alch-pill--muted">CC BY-NC-SA 4.0</span>

Pneuma is a stationary, remote pneumatic cooling unit built to pull part-cooling mass completely off your printer's moving gantry. Paired with the [Alembic Toolhead](alembic.md), it feeds pressurized, focused air directly to the nozzle at noise levels comparable to conventional fan setups—giving you higher accelerations without trading away bridge and overhang quality.

![Pneuma Complete External Assembly](../assets/images/img_pneuma/Pneuma_Complete_Ext.png){ .alch-showcase-img }

---

## Dual-Pump Architecture

Earlier Pneuma prototypes ran a single pump with a direct-acting solenoid valve to swap air sources. The current design replaces that layout with **two dedicated diaphragm vacuum pumps**, giving Klipper clean, independent control over two separate air regimes:

- **`MODE=COOL` (`pump_cool`):** Pulls external ambient room air for maximum thermal extraction on **PLA**, **PETG**, and fast bridging profiles.
- **`MODE=WARM` (`pump_warm`):** Pulls warm internal chamber air so **ABS**, **ASA**, and warp-sensitive engineering filaments get sharp surface cooling without cold-draft delamination.
- **`MODE=DUAL` / `MODE=OFF`:** Supported natively inside `Pneuma_Control.cfg` through standard `M106` / `M107` slicer commands.

![Pneuma Exploded Assembly](../assets/images/img_pneuma/Pneuma_Explode.png){ .alch-showcase-img }

---

## Minimum Pump Specifications & Klipper Safety

When sourcing diaphragm pumps for `pump_cool` and `pump_warm`, verify they meet these baseline specs from `BOM.md`:

- **Flow Rate:** Greater than `10 L/min` (for part cooling)
- **Pressure:** `70 kPa` or better
- **Vacuum:** `-40 kPa` or better

!!! danger "Fail-Safe `shutdown_speed` Distinction (`Pneuma_Control.cfg`)"
    Both `[fan_generic pump_cool]` and `[fan_generic pump_warm]` set `shutdown_speed: 0` (`min_power: 0.15`, `max_power: 1.0`) so the part-cooling pumps de-energize if Klipper enters an MCU shutdown or fault state. Keep in mind though, dedicated **hotend heatsink fans (`[heater_fan]`)** on your toolhead must remain at `shutdown_speed: 1` so the heatsink keeps shedding residual heat during a fault.

---

## Repository & Build Documentation

- **GitHub Repository:** [github.com/Alchemical-3D/Pneuma_Remote_Air](https://github.com/Alchemical-3D/Pneuma_Remote_Air)
- **Bill of Materials:** [BOM.md](https://github.com/Alchemical-3D/Pneuma_Remote_Air/blob/main/BOM.md)
- **Print Settings:** [Print_Settings.md](https://github.com/Alchemical-3D/Pneuma_Remote_Air/blob/main/Print_Settings.md)
- **Assembly Guide:** [Assembly_Guide.md](https://github.com/Alchemical-3D/Pneuma_Remote_Air/blob/main/Assembly_Guide.md)
- **Klipper Config & Macros:** [Firmware/Pneuma_Control.cfg](https://github.com/Alchemical-3D/Pneuma_Remote_Air/blob/main/Firmware/Pneuma_Control.cfg)

***
*Documentation prepared with AI editorial assistance • Engineered & maintained by Alchemical-3D.*
