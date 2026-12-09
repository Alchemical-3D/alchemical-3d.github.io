# 3D Printing Hardware & Maker Ecosystem

Most consumer 3D printer upgrades bolt heavier parts onto an already overworked gantry, then ask firmware to hide the ringing. Our hardware projects take the opposite approach—strip mass off the moving toolhead, stiffen the motion system where it actually flexes, and put the documentation out in the open so any maker can build and modify every piece in their own workshop.

Most Alchemical-3D hardware repositories ship under **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (`CC BY-NC-SA 4.0`)**, while **Pestle** ships under **GPL v3.0**.

---

## Hardware Lineup

| Project | Role | Status | License | Repository |
| :--- | :--- | :---: | :---: | :--- |
| **[Alembic Toolhead](alembic.md)** | Ultra-lightweight compressed-air CoreXY toolhead | Alpha | `CC BY-NC-SA 4.0` | [Alembic_Toolhead](https://github.com/Alchemical-3D/Alembic_Toolhead) |
| **[Pneuma Remote Air](pneuma.md)** | Stationary dual-pump pneumatic part-cooling unit | Alpha | `CC BY-NC-SA 4.0` | [Pneuma_Remote_Air](https://github.com/Alchemical-3D/Pneuma_Remote_Air) |
| **[A3DP Gantry Assembly](a3dp-gantry.md)** | Milled-aluminum CoreXY `2GT` belt-drive gantry kit | Active | `CC BY-NC-SA 4.0` | [A3DP_Gantry_Assembly](https://github.com/Alchemical-3D/A3DP_Gantry_Assembly) |
| **[Pestle Rotational Bowden](pestle.md)** | Swiveling `NEMA 14` + `BMG` short-path Bowden extruder | Beta (`Rev 1.2`) | `GPL v3.0` | [Pestle_Rotational_Bowden](https://github.com/Alchemical-3D/Pestle_Rotational_Bowden) |

---

## How the Subsystems Fit Together

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#1E1E24", "primaryColor": "#282830", "primaryTextColor": "#F5F5F7", "textColor": "#F5F5F7", "tertiaryTextColor": "#F5F5F7", "primaryBorderColor": "#FF3985", "lineColor": "#808080", "secondaryColor": "#363642", "tertiaryColor": "#141417", "edgeLabelBackground": "#141417"}, "flowchart": {"nodeSpacing": 24, "rankSpacing": 30, "curve": "basis", "padding": 12}}}%%
flowchart LR
    Pneuma["Pneuma Dual-Pump Unit (Stationary)"] -->|"6mm OD x 4mm ID Pneumatic Tube"| Alembic["Alembic Toolhead (Twin 5mm Al Tubes)"]
    A3DP["A3DP CoreXY Gantry (2GT + MGN12H)"] -->|"Carriage Mount"| Alembic
    Pestle["Pestle Rotational Bowden (Optional Drive)"] -->|"Short Swiveling PTFE"| Alembic

    classDef brandPink fill:#282830,stroke:#FF3985,stroke-width:2.5px,color:#FFFFFF;
    classDef brandCrimson fill:#282830,stroke:#C90448,stroke-width:2.5px,color:#F5F5F7;
    classDef brandGunmetal fill:#24242B,stroke:#595959,stroke-width:2px,color:#F5F5F7;

    class Alembic brandPink;
    class Pneuma brandCrimson;
    class A3DP,Pestle brandGunmetal;
```

---

## Before You Print Structural Parts

High-temperature polymers like **ABS**, **ASA**, and **PC** contract as they cool, which matters a lot on bearing bores, heat-set inserts, and pneumatic O-ring seats. Before starting any full build, run the **[Alchemical 20mm Calibration Cube](../resources/extras.md)** and check the **[Maker-Tools Filament Guide](../resources/maker-tools.md)** so your tolerances land cleanly on the first print.

***
*Documentation prepared with AI editorial assistance • Engineered & maintained by Alchemical-3D.*
