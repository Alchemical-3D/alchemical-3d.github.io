---
description: Clean-sheet pure Python 3.10+ local AI sidecar that cuts cloud quota, shrinks context bloat, and finishes faster with instant 0-GPU sieving and optional local GPU offload.
image: assets/images/ai/flowchart_apprentice.png
---

# Apprentice: Local AI Sidecar

<span class="alch-pill">r2.0.0 Pi-First</span> <span class="alch-pill alch-pill--muted">Apache 2.0</span> <span class="alch-pill alch-pill--muted">Pure Python 3.10+</span>

**Cut cloud AI quota, shrink context bloat, and finish faster with a clean-sheet `0-GPU` core and optional local GPU offload.**

![Apprentice r2.0.0 Overview](../assets/images/ai/apprentice_hero_card.svg){ .alch-diagram-svg }

---

## Why Apprentice Exists

Most context-saving tools fail in one of two ways. They either bloat Turn 1 with huge tool schemas that tax every short prompt, or they slice dense source files until the primary model wastes extra turns re-reading omitted lines. Because output and reasoning tokens cost roughly `5x` more than cached input reads, triggering even one extra verification turn erases input savings fast.

Apprentice `r2.0.0` was rebuilt from the ground up (`2,198` production LOC, `0` pip dependencies, `1` custom Pi tool) to stay invisible on clean reads and step in only when payload signals earn real quota and wall-clock wins. Across independent whole-suite runs in **[Alchemical-Benchmarks](https://github.com/Alchemical-3D/Alchemical-Benchmarks)** (`100.0%` pass, `0` grounding drops), `0-GPU` alone cuts real billed cloud spend by **`-41.5%`** on `GPT-6 Astra` while speeding up median wall-clock time by **`-7.9%`**, and cuts `$0` local multi-task quota by **`-51.6%`** with **`-28.7%`** faster total completion time.

---

## Core Capabilities

1. **Instant `0-GPU` Fast-Path on Any Rig:** Deterministic `<10 ms` CPU sieving folds repetitive CI logs, verbose passing test runs, and dependency-tree floods while keeping `100%` of errors and tracebacks intact. Clean native `read` calls stay untouched for exact edits, and exhaustive doc audits up to `52,000` bytes pass through verbatim with line anchors.
2. **Lean `"Lens + Scalpel"` Architecture:** Every Pi, MCP `stdio`, and headless CLI call passes through one authoritative router (`decide_and_execute`), locked under automated CI ratchets (`<= 2,200` LOC, `<= 900` AST branches, `1` Pi tool, `<= 120` Turn-1 tokens).
3. **Fail-Closed Grounding & Containment:** Blocks path traversal escapes, null bytes, `.env*` files, SSH keys, `*.pem`, `*.key`, and OAuth credentials before disk reads, redacts inline tokens across reads/diffs/logs, and verifies every cited `path#L` span against disk over `127.0.0.1` loopback only.
4. **Optional Local GPU & Staged Roadmap:** Early single-flight OpenAI-compatible local GPU support (`llama.cpp`, LM Studio, Ollama) ships behind conservative Do-No-Harm floors today (`0` latency penalty when offline), with full **`GPU-S / M / L`** heavy-lift tier expansion next up in **`r2.1.0`**.

![How Apprentice r2.0.0 Works](../assets/images/ai/diagram_how_apprentice_works.svg){ .alch-diagram-svg }

---

## Whole-Suite Quota & Wall-Clock Proof

All metrics track whole-suite cumulative totals in **[Alchemical-Benchmarks](https://github.com/Alchemical-3D/Alchemical-Benchmarks)** with Paid Cloud and `$0` Local strictly separated (`0` micro-slices, `100.0%` pass, `0` grounding drops):

![Whole-Suite Quota and Wall-Clock Time Savings](../assets/images/ai/chart_quota_and_time_proof.svg){ .alch-diagram-svg }

- **Paid Cloud · `GPT-6 Astra` (Real USD):** **`-41.5%`** USD (`0-GPU`) · **`-39.6%`** (`GPU`) · **`-7.9%` to `-11.9%`** faster `p50` wall time
- **Paid Cloud · `GPT-5.6 Luna` (`N=3` Real USD):** **`-26.4%`** (`0-GPU`) · **`-36.1%`** (`GPU`) · **`-11.2%`** faster `p50` wall time
- **Paid Cloud · `Gemini 4 Neon` (Quota):** **`-15.6%`** (`0-GPU`) · **`-14.8%`** (`GPU`) · **`-12.5%` to `-32.6%`** faster `p50` wall time
- **`$0` Local · Multi-Task E2E (`pi_e2e`, `60/60` PASS):** **`-51.6%`** quota (`0-GPU`) · **`-52.6%`** (`GPU`) · **`-46.5%`** (`Full Stack` with Homunculus) · **`-28.7%` to `-31.7%`** faster total time · **`-71.3%` to `-74.1%`** lower peak context

---

## Staged Development Roadmap (`r2.1.0` Next Up)

![Apprentice v2 Development Roadmap](../assets/images/ai/diagram_roadmap_v2.svg){ .alch-diagram-svg }

- **`r2.0.0` (Shipped):** Clean-sheet deterministic `0-GPU` core (`2,198` LOC), Pi-first extension, fail-closed safety, and early single-flight local GPU hook.
- **`r2.1.0` (Next Up):** Expand **`GPU-S / M / L`** capabilities for `50 KB+` multi-file codebases, wide multi-file diffs, and unstructured build outputs with portable VRAM/slot scaling.
- **`r2.2.0` (Planned):** Cross-harness installer parity (`pi`, `antigravity`, `cursor`, `generic`), zero-Turn-1 hints for lighter primary models, Cross-OS CI, and PyPI / MCP Registry alignment.
- **`r2.3.0+` (Exploration):** Payback-gated extensions including GPU-assisted diff critique, turn-boundary async fan-out (`GPU-M / L`), and deeper Homunculus co-residency.

---

## Getting Started & Links

- **Latest Official Release:** [Alchemical-3D/Apprentice Releases](https://github.com/Alchemical-3D/Apprentice/releases/latest) *(Recommended pinned `r2.0.0` tag)*
- **Development Roadmap:** [ROADMAP.md](https://github.com/Alchemical-3D/Apprentice/blob/main/ROADMAP.md)
- **Quick-Start & Setup Guide:** [Quick_Start_and_Setup_Guide.md](https://github.com/Alchemical-3D/Apprentice/blob/main/docs/Quick_Start_and_Setup_Guide.md)
- **Benchmarks & Savings Explained:** [Benchmarks_and_Savings_Explained.md](https://github.com/Alchemical-3D/Apprentice/blob/main/docs/Benchmarks_and_Savings_Explained.md)
- **Commands & Reference Guide:** [Commands_and_Reference_Guide.md](https://github.com/Alchemical-3D/Apprentice/blob/main/docs/Commands_and_Reference_Guide.md)
- **Architecture & Module Map:** [ARCHITECTURE.md](https://github.com/Alchemical-3D/Apprentice/blob/main/ARCHITECTURE.md)
- **Upgrade & Rollback Guide:** [APPRENTICE_UPDATE.md](https://github.com/Alchemical-3D/Apprentice/blob/main/APPRENTICE_UPDATE.md)
- **GitHub Repository:** [github.com/Alchemical-3D/Apprentice](https://github.com/Alchemical-3D/Apprentice)
- **Issues & Feedback:** [GitHub Issue Tracker](https://github.com/Alchemical-3D/Apprentice/issues)

!!! tip "Support Open-Source Tooling"
    Apprentice is free and open-source under **Apache License 2.0**. If it saves you quota and time every week, consider [supporting Alchemical-3D on Ko-fi](https://ko-fi.com/alchemical3d) or joining the [Discord](https://discord.gg/aE49DW2xXe).

***
*Documentation prepared with AI editorial assistance • Engineered & maintained by Alchemical-3D.*
