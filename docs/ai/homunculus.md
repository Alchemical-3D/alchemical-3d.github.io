---
description: Portable AI co-engineering framework with writable Markdown/Obsidian memory, deterministic disk claim verification, secret firewalls, and Copy-on-Write sandboxing.
image: assets/images/ai/flowchart_homunculus.png
---

# Homunculus — AI Memory, Verification & Data Safety

<span class="alch-pill">r1.1.2 Public Beta</span> <span class="alch-pill alch-pill--muted">Apache 2.0</span> <span class="alch-pill alch-pill--muted">Pure Python 3.10+</span>

**Stop AI hallucinations, fresh-chat amnesia, and secret leaks with writable Markdown/Obsidian memory, deterministic claim verification, and Copy-on-Write sandboxing.**

![Homunculus — How It Works](../assets/images/ai/flowchart_homunculus.png){ .alch-showcase-img }

---

## Why Homunculus Exists

Long-running engineering projects break down fast when every new AI session starts cold. You end up re-explaining locked hardware constraints, watching an assistant re-introduce a bug you solved two weeks ago, or catching fabricated fastener counts and spec numbers buried inside clean-looking prose.

Homunculus fixes that by separating read-only core runtime tooling (`CoreGuard`) from **`100%` writable Markdown and Obsidian project memory** that you own in Git. It indexes your lessons, invariants, and handoffs in under `10 ms` via SQLite FTS5 (with optional `0 VRAM` CPU Nomic embeddings), verifies quantitative claims directly against live workspace files, blocks credential or cross-client leaks, and tests risky scripts inside Copy-on-Write sandboxes.

---

## Core Engineering Workflows & Modular Packs

Homunculus ships with **8 always-ready Core workflows** (`--packs core`) plus **4 optional drop-in packs**, so you only install the domain tools your projects actually use.

![Homunculus Workflows and Modular Packs](../assets/images/ai/diagram_workflows_and_packs.svg){ .alch-diagram-svg }

| Pack | Included Skills | What It Adds |
| :--- | :--- | :--- |
| **`core`** *(always on)* | `project-memory`, `session-handoff`, `claim-verification`, `pre-commit-gate`, `engineering-sandbox`, `subagent-orchestrator`, `skill-architect`, `problem-solve` | Dynamic FTS5 memory, dated `kickstart`/`handoff`, `VRF-<12hex>` claim proofs, secret/PII boundary gate, CoW sandbox, parallel research, skill hygiene, and empirical `/problem-solve`. |
| **`studio`** | `doc-and-card-studio`, `visual-studio` | Engineering README/BOM standards, automated link and alert audits, `#FFFFFF` showcase card formatting, and clean SVG engineering diagrams. |
| **`hardware`** | `hardware-cad-inspector` | Pure-stdlib STEP/STL outer envelopes, closed-mesh volumes (`cm³`), STEP-to-STL parity checks, and Klipper `.cfg` pinout tables. |
| **`learning`** | `teach-me` | Isolated `/teach-me` throw-away subagent study briefs saved cleanly outside active project memory (`study_briefs/`). |
| **`voice`** | `author-voice-cadence` | Calibrates technical documentation to match your natural writing cadence, paired with a continuous `/voice-learn` edit-diff loop. |

---

## Key Guarantees

- **Zero Lock-In Memory:** Everything lives in plain Markdown files backed by Git and browsable in Obsidian, with a disposable `.cache/memory_fts.db` index.
- **Deterministic Claim Receipts (`VRF-<12hex>`):** Every quantitative figure, part identifier, pin/port, or calculation in specs, BOMs, and reports can be verified against authoritative source files before shipping.
- **Multi-Compartment Data Firewall:** Blocks accidental secret exposure (OAuth JSONs, SSH keys, `.env*`, tokens) and enforces strict isolation across distinct client or entity scopes.
- **Pure Python `3.10+` Stdlib:** Zero `pip` dependencies, zero telemetry, and **Apache License 2.0** for personal and commercial use.
- **Lean, Verified Runtime:** `4`-tool stdio MCP server (`homunculus_memory`, `homunculus_verify`, `homunculus_audit`, `homunculus_sandbox`) with a compact `3,364 B` `AGENTS.md` rule footprint, verified across **`67` offline unit tests** plus portability and boundary gates.

---

## Getting Started & Links

- **Latest Official Release:** [Alchemical-3D/Homunculus Releases](https://github.com/Alchemical-3D/Homunculus/releases/latest) *(Recommended — pinned `rX.Y.Z` tag or SHA-256 verified archive)*
- **Quick-Start & Setup Guide:** [Quick_Start_and_Setup_Guide.md](https://github.com/Alchemical-3D/Homunculus/blob/main/docs/Quick_Start_and_Setup_Guide.md)
- **AI-Guided Setup Launchpad:** [HOMUNCULUS_START_HERE.md](https://github.com/Alchemical-3D/Homunculus/blob/main/HOMUNCULUS_START_HERE.md) *(Release-first `Phase 0`)*
- **Memory & Obsidian Guide:** [Memory_and_Obsidian_Guide.md](https://github.com/Alchemical-3D/Homunculus/blob/main/docs/Memory_and_Obsidian_Guide.md)
- **Workflows & Skill Packs Guide:** [Workflows_and_Skill_Packs_Guide.md](https://github.com/Alchemical-3D/Homunculus/blob/main/docs/Workflows_and_Skill_Packs_Guide.md)
- **PyPI Package:** [pypi.org/project/homunculus-mcp](https://pypi.org/project/homunculus-mcp/)
- **GitHub Repository:** [github.com/Alchemical-3D/Homunculus](https://github.com/Alchemical-3D/Homunculus)
- **Issues & Feedback:** [GitHub Issue Tracker](https://github.com/Alchemical-3D/Homunculus/issues)

!!! tip "Pair Homunculus with Apprentice"
    Homunculus and [Apprentice](apprentice.md) are engineered to run completely standalone or side-by-side without cross-plugin coupling—combining persistent verified memory with local token compression.

***
*Documentation prepared with AI editorial assistance • Engineered & maintained by Alchemical-3D.*
