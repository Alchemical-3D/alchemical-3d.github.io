---
description: Ultra-lightweight compressed-air CoreXY toolhead delivering pinpoint nozzle cooling through twin 5mm formed aluminum tubes.
image: assets/images/img_alembic/alembic_face.png
---

# Alembic Toolhead

<span class="alch-pill alch-pill--crimson">Alpha</span> <span class="alch-pill alch-pill--muted">Compressed Air</span> <span class="alch-pill alch-pill--muted">CC BY-NC-SA 4.0</span>

> *The machine you are building now will be a reflection of the effort committed to assembling it. Attention to detail is directly related to both the performance of the machine and its longevity.*

Alembic is an ultra-lightweight CoreXY toolhead engineered for the Alchemical-3D ecosystem and A3DP gantry kits. Instead of strapping bulky radial fans or heavy CPAP hoses directly onto the X-carriage, Alembic routes high-speed compressed air through a rigid manifold straight to the nozzle exit.

![Alembic Toolhead Front View](../assets/images/img_alembic/alembic_face.png){ .alch-showcase-img }

---

## Scalpel vs. Sledgehammer Cooling

Conventional fan shrouds and CPAP blowers rely on high-volume, wide-pattern air wash—essentially swinging a sledgehammer at the whole print zone, which adds moving mass and cools parts of the bed you don't want chilled. Alembic takes the **scalpel** approach instead.

High-velocity air enters the manifold through a single `6mm OD x 4mm ID` pneumatic feed tube and splits into twin `5mm OD x 3mm ID` formed aluminum nozzle tubes. That focused stream penetrates the thermal boundary layer right at the molten extrusion path, giving you sharp bridging, clean overhangs, and a wide-open view of the nozzle tip.

![Alembic Toolhead Angled View](../assets/images/img_alembic/alembic_angle_down.png){ .alch-showcase-img }

---

## Verified Architecture & Hardware Support

- **Cooling Delivery:** `6mm OD x 4mm ID` pneumatic feed tube feeding twin `5mm OD x 3mm ID` formed aluminum nozzle tubes (pairs with [Pneuma Remote Air](pneuma.md) for stationary dual-pump air supply).
- **Direct Hotend Support:** Ships with dedicated fan baffles, BDsensor retainers, and shims for both the **Takoto** (`Fan_Baffle_Takoto.stl`) and **Dragon** (`Fan_Baffle_Dragon.stl`) hotends.
- **Gantry Compatibility:** Built to drop cleanly onto the [A3DP Gantry Assembly](a3dp-gantry.md) and standard CoreXY carriage layouts.
- **Required Print Materials:** Because the manifold sits right above the hotend inside an enclosed chamber and clamps pressurized O-ring seals under bolt load, structural parts require **ABS**, **ASA**, or **PC** (`CF`/`GF`-filled variants also work well with a hardened nozzle).

!!! warning "Active Alpha Development"
    Alembic is currently in active **Alpha** with proven working builds, so expect staged refinements as it moves toward Beta. Check `ALPHA_&_DIRECTION.md` in the repository before ordering parts or cutting aluminum tubes.

---

## Repository & Build Documentation

- **GitHub Repository:** [github.com/Alchemical-3D/Alembic_Toolhead](https://github.com/Alchemical-3D/Alembic_Toolhead)
- **Alpha Roadmap & Support Matrix:** [ALPHA_&_DIRECTION.md](https://github.com/Alchemical-3D/Alembic_Toolhead/blob/main/ALPHA_%26_DIRECTION.md)
- **Bill of Materials:** [BOM.md](https://github.com/Alchemical-3D/Alembic_Toolhead/blob/main/BOM.md)
- **Print Settings:** [Print_Settings.md](https://github.com/Alchemical-3D/Alembic_Toolhead/blob/main/Print_Settings.md)
- **Step-by-Step Assembly Guide:** [Assembly_Guide.md](https://github.com/Alchemical-3D/Alembic_Toolhead/blob/main/Assembly_Guide.md)

***
*Documentation prepared with AI editorial assistance • Engineered & maintained by Alchemical-3D.*
