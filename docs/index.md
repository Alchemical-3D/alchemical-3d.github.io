---
title: Alchemical-3D — Open-Source 3D Hardware & Local AI Tooling
template: home.html
hide:
  - navigation
  - toc
---

# Welcome to Alchemical-3D

Alchemical-3D started because the consumer 3D printing space had settled into shipping the same recycled parts under new names. We wanted to push past that mold by building practical, open-source engineering upgrades—some straightforward, some shamelessly over-engineered—and putting every file out in the open for makers to build, test, and modify.

Over time, that same engineering mindset grew into a second pillar. Today, Alchemical-3D spans both **local-first AI engineering tools** and **high-performance 3D printing hardware**, built on the same core rule: no lock-in, no telemetry bloat, and full ownership on your own desk.

---

## AI Engineering & Local Tooling

Zero-telemetry Python tooling designed to make cloud AI coding assistants faster, cheaper, and verifiable on real engineering work.

<div class="grid cards" markdown>

-   :material-cog-outline:{ .lg .middle } **Apprentice — Local AI Sidecar** <span class="alch-pill">r1.2.0 Beta</span>

    ---

    Pure Python `3.10+` local helper that filters massive files, diffs, logs, and test runs before anything crosses to the cloud. Starts immediately in `0-GPU` mode on any machine and scales automatically onto local GPUs (`llama.cpp`, LM Studio, or Ollama) while verifying every quote on disk.

    [:octicons-arrow-right-24: Explore Apprentice](ai/apprentice.md) · [Latest Release](https://github.com/Alchemical-3D/Apprentice/releases/latest) · [GitHub](https://github.com/Alchemical-3D/Apprentice)

-   :material-dna:{ .lg .middle } **Homunculus — AI Memory & Verification** <span class="alch-pill">r1.1.2 Beta</span>

    ---

    Portable AI co-engineering framework separating read-only core tooling (`CoreGuard`) from `100%` writable Markdown and Obsidian project memory. Stops cold-start amnesia, generates deterministic `VRF` claim receipts against live files, blocks secret leaks, and sandboxes risky scripts.

    [:octicons-arrow-right-24: Explore Homunculus](ai/homunculus.md) · [Latest Release](https://github.com/Alchemical-3D/Homunculus/releases/latest) · [GitHub](https://github.com/Alchemical-3D/Homunculus)

</div>

---

## 3D Printing Hardware & Maker Ecosystem

Open-source printer subsystems engineered for lighter toolheads, cleaner airflow, and repeatable mechanical precision.

<div class="grid cards" markdown>

-   :material-flask-outline:{ .lg .middle } **Alembic Toolhead** <span class="alch-pill alch-pill--crimson">Alpha</span>

    ---

    Ultra-lightweight CoreXY toolhead replacing bulky fans with twin formed `5mm OD x 3mm ID` aluminum air tubes. Designed to pair with Pneuma for sharp overhang performance and unobstructed nozzle visibility.

    [:octicons-arrow-right-24: Alembic Details](hardware/alembic.md)

-   :material-weather-windy:{ .lg .middle } **Pneuma Remote Air Cooling** <span class="alch-pill alch-pill--crimson">Alpha</span>

    ---

    Stationary dual-pump pneumatic cooling unit with Klipper macro switching between ambient room air (`pump_cool`) and warm chamber air (`pump_warm`), pulling blower mass completely off the moving gantry.

    [:octicons-arrow-right-24: Pneuma Details](hardware/pneuma.md)

-   :material-axis-arrow:{ .lg .middle } **A3DP Gantry Assembly** <span class="alch-pill">Active</span>

    ---

    Rigid CoreXY gantry platform built around milled aluminum constraint plates, `2GT` `A`/`B` routing (`9mm` idlers and pulleys), `MGN12H` linear rails, and front-mounted incremental belt tensioners.

    [:octicons-arrow-right-24: A3DP Gantry Details](hardware/a3dp-gantry.md)

-   :material-rotate-orbit:{ .lg .middle } **Pestle Rotational Bowden** <span class="alch-pill">Beta</span>

    ---

    Swiveling gantry-mounted extruder built on a round `NEMA 14` motor and `BMG` internals. It rotates dynamically with the toolhead to shorten the PTFE path, dropping Pressure Advance without adding direct-drive weight.

    [:octicons-arrow-right-24: Pestle Details](hardware/pestle.md)

</div>

---

## Workshop Resources & Brand

Reference catalogs, calibration prints, and official vector assets built to support every project in the ecosystem.

<div class="grid cards" markdown>

-   :material-toolbox-outline:{ .lg .middle } **Maker-Tools & Calibration Cube** <span class="alch-pill">Active</span>

    ---

    Curated shop tools, polymer reference breakdowns for engineering filaments, and the `20mm` Alchemical calibration cube for dialing in tolerances before structural builds.

    [:octicons-arrow-right-24: Maker-Tools](resources/maker-tools.md) · [Calibration Cube](resources/extras.md)

-   :material-palette-outline:{ .lg .middle } **Brand & Media Kit** <span class="alch-pill">Active</span>

    ---

    Official SVG, PNG, and PDF marks, locked Alchemical-3D dark and light color palettes, and usage guidelines for videos, build logs, and partner showcases.

    [:octicons-arrow-right-24: Brand & Media Kit](resources/brand.md)

</div>

---

## Community, Sponsors & Support

Everything under Alchemical-3D stays open-source because of community builders, testers, and sponsors who back real hardware prototyping. If our tools or printer parts have helped your workflow, you can [support the project on Ko-fi](https://ko-fi.com/alchemical3d) or pick up hardware through our verified sponsor links.

<div class="grid cards" markdown>

-   :material-account-group-outline:{ .lg .middle } **Join the Community**

    ---

    - [Alchemical-3D Discord](https://discord.gg/aE49DW2xXe)
    - [GitHub Organization](https://github.com/Alchemical-3D)
    - [Printables Profile](https://www.printables.com/@Alchemical3D_390617)
    - [X (`@Alchemical3D`)](https://x.com/Alchemical3D)
    - [Reddit (`r/Alchemical3D`)](https://www.reddit.com/r/Alchemical3D/)
    - [Email (`we@alchemical3d.net`)](mailto:we@alchemical3d.net)

-   :material-handshake-outline:{ .lg .middle } **Active Sponsors & Partners**

    ---

    - [KB-3D](https://kb-3d.com/store/affiliatepage/1007-kb3d-x-alchemical3d.html?affp=6182) *(Affiliate Partner)*
    - [West3D](https://west3d.com/?dt_id=Alchemical3D&utm_source=affiliate) *(Affiliate Partner)*
    - [Fabreeko](https://www.fabreeko.com/)
    - [3DO](https://3do.dk/)
    - [LDO Motors](http://ldomotors.com/)

    [:octicons-arrow-right-24: Support & Technical Writing Services](resources/partners.md)

</div>

***
*Documentation prepared with AI editorial assistance • Engineered & maintained by Alchemical-3D.*
