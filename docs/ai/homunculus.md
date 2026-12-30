---
description: Portable AI co-engineering framework with writable Markdown/Obsidian memory, deterministic disk claim verification, secret firewalls, and Copy-on-Write sandboxing.
image: assets/images/ai/flowchart_homunculus.png
---

# Homunculus — AI Memory, Verification & Data Safety

<span class="alch-pill">r2.1.2 Pi-First</span> <span class="alch-pill alch-pill--muted">Apache 2.0</span> <span class="alch-pill alch-pill--muted">Pure Python 3.10+</span>

**Stop AI hallucinations, fresh-chat amnesia, and secret leaks with writable Markdown/Obsidian memory, deterministic claim verification, and Copy-on-Write sandboxing.**

![Homunculus — How It Works](../assets/images/ai/flowchart_homunculus.png){ .alch-showcase-img }

---

## Why Homunculus Exists

Long-running engineering projects break down fast when every new AI session starts cold. You end up re-explaining locked hardware constraints, watching an assistant re-introduce a bug you solved two weeks ago, or catching fabricated fastener counts and spec numbers buried inside clean-looking prose.

Homunculus fixes that by pairing an interactive prompt-authoring launchpad (**Prompt-Forge**, `/prompt-forge`) with read-only core runtime tooling (`CoreGuard`) and **`100%` writable Markdown and Obsidian project memory** that you own in Git. Prompt-Forge turns rough ideas, failure reports, or existing drafts into copy-paste-ready **Monolithic Prompts** or modular **four-part Prompt-Kits** with truth audits, model-adaptive structure, regression loops, and clean-milestone context protection. Under the hood, Homunculus backs that workflow with **primary `0 VRAM` CPU Nomic embeddings** (with automatic `< 10 ms` SQLite FTS5 fallback), surprisal-gated reconsolidation, deterministic claim verification against live workspace files, secret/entity firewalls, and Copy-on-Write sandboxing.

---

## Core Engineering Workflows & Modular Packs

Homunculus `r2.1.2` (Pi-first `v2`, with live-verified Antigravity support on Linux and contract + 7-cell Cross-OS CI verified Cursor and Generic layouts) ships with **6 always-ready Core workflows** (`--packs core`) plus **3 optional packs**, so you only install the domain tools your projects actually use.

![Homunculus Workflows and Modular Packs](../assets/images/ai/diagram_workflows_and_packs.svg){ .alch-diagram-svg }

| Pack | Included Skills | What It Adds |
| :--- | :--- | :--- |
| **`core`** *(always on)* | `claim-verification`, `engineering-sandbox`, `pre-commit-gate`, `problem-solve`, `prompt-forge`, `skill-architect` | `VRF-<12hex>` claim proofs, `bwrap+cow` dry-run sandbox, secret/PII boundary gate, 6-phase empirical `/problem-solve`, interactive `/prompt-forge` (Monolithic + 4-file Prompt-Kit), and delta-only skill hygiene. |
| **`memory`** | `memory` | `homunculus_memory` (`kickstart`, `recall`, `remember`, `update`, `handoff`), Obsidian-native v2 vault (`projects/`, `global/`, `Tasks/`, `Templates/`), primary `0 VRAM` CPU Nomic + FTS5 RRF, and surprisal reconsolidation. |
| **`studio`** | `visual-studio` | Publication-grade SVG engineering diagrams (`render_diagram.py`), `#FFFFFF` showcase cards (`format_image.py`), and automated README/BOM/link auditing (`audit_repo_docs.py`). |
| **`hardware`** | `hardware-cad-inspector` | Pure-stdlib STEP/STL outer envelopes, closed-mesh volumes (`cm³`), STEP-to-STL parity checks, and Klipper `.cfg` pinout telemetry. |

---

## Key Guarantees

- **Zero Lock-In Memory:** Everything lives in plain Markdown files backed by Git and browsable in Obsidian, with a disposable `.cache/index.db` Nomic vector + SQLite FTS5 index.
- **Deterministic Claim Receipts (`VRF-<12hex>`):** Every quantitative figure, part identifier, pin/port, or calculation in specs, BOMs, and reports can be verified against authoritative source files before shipping.
- **Multi-Compartment Data Firewall:** Blocks accidental secret exposure (OAuth JSONs, SSH keys, `.env*`, tokens) and enforces strict isolation across distinct client or entity scopes.
- **Pure Python `3.10+` Stdlib:** Zero `pip` dependencies, zero telemetry, and **Apache License 2.0** for personal and commercial use.
- **Lean, Verified Runtime:** `4`-tool stdio MCP server (`homunculus_memory`, `homunculus_verify`, `homunculus_audit`, `homunculus_sandbox`) + native Pi extension (`clients/pi/`) with a compact `AGENTS.md` rule budget (`<= 3,500 B`), verified across **`129` offline unit tests** plus Cross-OS CI, portability, and boundary gates.

---

## Getting Started & Links

- **Latest Official Release:** [Alchemical-3D/Homunculus Releases](https://github.com/Alchemical-3D/Homunculus/releases/latest) *(Recommended — pinned `r2.1.2` tag or SHA-256 verified archive)*
- **Quick-Start & Setup Guide:** [Quick_Start_and_Setup_Guide.md](https://github.com/Alchemical-3D/Homunculus/blob/main/docs/Quick_Start_and_Setup_Guide.md)
- **Commands & Reference Guide:** [Commands_and_Reference_Guide.md](https://github.com/Alchemical-3D/Homunculus/blob/main/docs/Commands_and_Reference_Guide.md)
- **Memory & Obsidian Guide:** [Memory_and_Obsidian_Guide.md](https://github.com/Alchemical-3D/Homunculus/blob/main/docs/Memory_and_Obsidian_Guide.md)
- **Workflows & Skill Packs Guide:** [Workflows_and_Skill_Packs_Guide.md](https://github.com/Alchemical-3D/Homunculus/blob/main/docs/Workflows_and_Skill_Packs_Guide.md)
- **Upgrade & Rollback Guide:** [HOMUNCULUS_UPDATE.md](https://github.com/Alchemical-3D/Homunculus/blob/main/HOMUNCULUS_UPDATE.md)
- **PyPI Package:** [pypi.org/project/homunculus-mcp](https://pypi.org/project/homunculus-mcp/)
- **GitHub Repository:** [github.com/Alchemical-3D/Homunculus](https://github.com/Alchemical-3D/Homunculus)
- **Issues & Feedback:** [GitHub Issue Tracker](https://github.com/Alchemical-3D/Homunculus/issues)

!!! tip "Pair Homunculus with Apprentice"
    Homunculus and [Apprentice](apprentice.md) are engineered to run completely standalone or side-by-side without cross-plugin coupling—combining persistent verified memory with local token compression.

***
*Documentation prepared with AI editorial assistance • Engineered & maintained by Alchemical-3D.*
