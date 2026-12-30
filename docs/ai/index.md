---
description: Local-first, zero-telemetry Python 3.10+ AI engineering tools — Apprentice and Homunculus, standalone or paired under Apache 2.0.
image: assets/images/ai/flowchart_ai_ecosystem.png
---

# AI Engineering & Local Tooling

Cloud AI coding assistants are great at hard architectural thinking, yet they burn through context limits fast when they have to swallow entire repositories, re-read the same architecture notes every morning, or guess at numbers they never checked.

We built our AI tooling pillar to solve those exact day-to-day bottlenecks right on your own workstation. Both tools run on pure Python `3.10+` stdlib with zero `pip` dependencies, zero cloud telemetry, and permissive **Apache License 2.0** licensing—so you can run either one standalone or pair them together without locking your workflow into a subscription.

![AI Tooling — How Apprentice and Homunculus Work Together](../assets/images/ai/flowchart_ai_ecosystem.png){ .alch-showcase-img }

---

## Active Projects

<div class="grid cards" markdown>

-   :material-cog-outline:{ .lg .middle } **Apprentice** <span class="alch-pill">r2.0.0 Pi-First</span>

    ---

    **Clean-Sheet `0-GPU` Sidecar for Lower Quota & Faster Runs**

    Cuts cloud AI cost, context bloat, and wall-clock wait time locally with `<10 ms` deterministic log/test/path sieving, edit-safe native reads, and fail-closed secret containment (`2,198` LOC pure Python `3.10+` stdlib, `1` Pi tool). Includes early single-flight local GPU support (`llama.cpp`, LM Studio, Ollama) with full `GPU-S / M / L` tier expansion next up in `r2.1.0`.

    - **License:** Apache 2.0
    - **Release:** [Latest Official Release (`r2.0.0`)](https://github.com/Alchemical-3D/Apprentice/releases/latest)
    - **Roadmap:** [`r2.1.0` `GPU-S / M / L` -> `r2.2.0` Multi-Harness](https://github.com/Alchemical-3D/Apprentice/blob/main/ROADMAP.md)
    - **Surfaces:** Pi-First (`clients/pi/`), MCP `stdio`, Headless CLI

    [:octicons-arrow-right-24: Read Apprentice Overview](apprentice.md)

-   :material-dna:{ .lg .middle } **Homunculus** <span class="alch-pill">r2.1.2 Pi-First</span>

    ---

    **Writable Obsidian Memory, Verification, Prompt-Forge & Data Firewall**

    Stops fresh-chat amnesia and engineering hallucinations with primary `0 VRAM` CPU Nomic + SQLite FTS5 Markdown memory, deterministic `VRF` claim verification against live files, interactive `/prompt-forge`, secret/PII boundary audits, and Copy-on-Write sandboxing.

    - **License:** Apache 2.0
    - **Release:** [Latest Official Release (`r2.1.2`)](https://github.com/Alchemical-3D/Homunculus/releases/latest)
    - **Package:** [`homunculus-mcp` on PyPI](https://pypi.org/project/homunculus-mcp/)
    - **Packs:** `core` (`6` skills incl. `prompt-forge`) + `memory`, `studio`, `hardware`

    [:octicons-arrow-right-24: Read Homunculus Overview](homunculus.md)

</div>

---

## Shared Design Principles

- **Pure Python `3.10+` Stdlib:** Zero third-party dependency chains to maintain or break across Linux, macOS, and Windows workstations.
- **Strict Local Privacy:** Zero outbound telemetry, loopback-only local model calls, and explicit secret/compartment boundary gates.
- **Disk-Verified Grounding:** Every quote, line range, or quantitative claim gets checked directly against live files on disk instead of trusting memory alone.
- **Standalone or Paired:** Use Apprentice by itself to stretch cloud quotas, use Homunculus by itself for persistent project memory and verification, or run both side-by-side.

***
*Documentation prepared with AI editorial assistance • Engineered & maintained by Alchemical-3D.*
