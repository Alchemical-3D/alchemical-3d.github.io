---
description: Pure Python 3.10+ local AI sidecar that filters large files, diffs, logs, and test runs before anything crosses to the cloud — instant on CPU and scalable on local GPUs.
image: assets/images/ai/flowchart_apprentice.png
---

# Apprentice — Local AI Sidecar

<span class="alch-pill">r1.3.0 Public Beta</span> <span class="alch-pill alch-pill--muted">Apache 2.0</span> <span class="alch-pill alch-pill--muted">Pure Python 3.10+</span>

**Stretch your cloud AI quota with local file filtering, verified diff reviews, and bounded starter drafts—instant on CPU, and ready to scale with a local GPU.**

![Apprentice — How It Works](../assets/images/ai/flowchart_apprentice.png){ .alch-showcase-img }

---

## Why Apprentice Exists

Most of the tokens a cloud AI assistant burns are not spent solving hard design problems. They get chewed up reading huge files just to locate 20 relevant lines, scanning noisy crash logs, or checking routine syntax and unit tests.

Apprentice sits beside your cloud assistant over MCP to handle that heavy lifting locally. It shrinks raw file, diff, and PR payloads by **`86.3%`–`99.4%`** before anything crosses to the cloud, cutting billed cloud quota by **up to `43.0%`** (**up to `57.2%`** uncached input, task-dependent) while verifying every quoted span verbatim on disk in under `1 ms`.

---

## Core Capabilities

1. **Instant `0-GPU` Mode on Turn 1 (Any Machine):** Pure Python `3.10+` CPU extractors stay active on Turn 1 across every cloud model—trimming exact symbol lookups, folder/glob outlines, crash logs, noisy command outputs, syntax checks, and unit-test receipts in milliseconds, plus a standalone headless CLI (`apprentice batch` and `apprentice digest`). In paired live cloud testing (`Live Cloud E2E v4`) on fast models, `0-GPU` cut messy-diff prompt volume by **`-31.0%`** (**`-12.6%`** billed `WTok5x`) while finishing **`12.5%` faster** at `0` GPU calls.
2. **Automatic Local GPU Scaling (`Tier S` / `M` / `L` — Wave `4` Live):** When a local OpenAI-compatible runtime (`llama.cpp` `llama-server`, LM Studio, or Ollama) is available on loopback, Apprentice auto-calibrates to your GPU: **`Tier S` (`8 GB`)** unlocks `12`-vector verified 1-file GPU reads and diff reviews; **`Tier M` (`12`–`24 GB`)** unlocks 2-slot parallel reads, `<= 8`-file post-edit diff critiques, and bounded `30`–`80` line drafts; and **Wave `4` `Tier L` (`24–32+ GB`)** adds async-only exclusive `deep=True` reasoning, wide `<= 12`-file PR diff reviews, and `<= 130`-line brand-new drafts.
3. **Disk-Verified Grounding:** Every extracted block and line citation is checked directly against disk before it reaches your main assistant, so local compression doesn't trade away factual accuracy.
4. **Zero-Dependency Portability:** Runs on pure Python `3.10+` stdlib with zero `pip` dependencies and zero outbound telemetry.

---

## Verified Real-World Benchmarks

Paired live cloud sessions (`Live Cloud E2E v4`) recorded **`-31.6%` to `-43.0%`** lower billed weighted token usage (`WTok5x`, **`-47.6%` to `-57.2%`** uncached input) across multi-turn engineering and bounded drafting workflows, while `498` live daily workstation calls kept **`+9,787,197` net tokens (`95.2%`)** out of cloud context at **`0.01 s`** median latency (`98.3%` anchored). In **`r1.3.0`**, every tier is verified across **`488` offline unit tests**, the **SHA-256 sealed `26`-vector `N=3` regression gate** (`434.52 s` Tier L Single-GPU B60 PASS; `375.78 s` Dual-GPU 3-slot PASS; `588.2 s` Tier M `Gemma 4 26B` PASS), **`12`-vector `Tier S` (`8 GB`)**, **`10/10` `tier_l_benchmark.py`**, and **`6/6` live `D1–D6` cold-agent cloud quota benchmarks** (`-14.9%` to `-15.5%` `WTok5x`, `-36.4%` uncached input vs. OFF).

![Apprentice Real-World Proof Dashboard](../assets/images/ai/chart_real_world_proof_dashboard.svg){ .alch-diagram-svg }

---

## Getting Started & Links

- **Latest Official Release:** [Alchemical-3D/Apprentice Releases](https://github.com/Alchemical-3D/Apprentice/releases/latest) *(Recommended — pinned `rX.Y.Z` tag or SHA-256 verified archive)*
- **Quick-Start & Setup Guide:** [Quick_Start_and_Setup_Guide.md](https://github.com/Alchemical-3D/Apprentice/blob/main/docs/Quick_Start_and_Setup_Guide.md)
- **AI-Guided Setup Launchpad:** [APPRENTICE_START_HERE.md](https://github.com/Alchemical-3D/Apprentice/blob/main/APPRENTICE_START_HERE.md) *(Release-first `Phase 0`)*
- **GPU Optimization Guide:** [APPRENTICE_GPU_OPTIMIZATION_GUIDE.md](https://github.com/Alchemical-3D/Apprentice/blob/main/APPRENTICE_GPU_OPTIMIZATION_GUIDE.md)
- **PyPI Package:** [pypi.org/project/apprentice-mcp](https://pypi.org/project/apprentice-mcp/)
- **GitHub Repository:** [github.com/Alchemical-3D/Apprentice](https://github.com/Alchemical-3D/Apprentice)
- **Issues & Feedback:** [GitHub Issue Tracker](https://github.com/Alchemical-3D/Apprentice/issues)

!!! tip "Support Open-Source Tooling"
    Apprentice is free and open-source under **Apache License 2.0**. If it saves you quota every week, consider [supporting Alchemical-3D on Ko-fi](https://ko-fi.com/alchemical3d) or joining the [Discord](https://discord.gg/aE49DW2xXe).

***
*Documentation prepared with AI editorial assistance • Engineered & maintained by Alchemical-3D.*
