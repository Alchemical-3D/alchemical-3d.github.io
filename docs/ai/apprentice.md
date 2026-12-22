---
description: Pure Python 3.10+ local AI sidecar that filters large files, diffs, logs, and test runs before anything crosses to the cloud — instant on CPU and scalable on local GPUs.
image: assets/images/ai/flowchart_apprentice.png
---

# Apprentice — Local AI Sidecar

<span class="alch-pill">r1.4.0 Public Beta</span> <span class="alch-pill alch-pill--muted">Apache 2.0</span> <span class="alch-pill alch-pill--muted">Pure Python 3.10+</span>

**Stretch your cloud AI quota with local file filtering, verified diff reviews, and bounded starter drafts—instant on CPU, and ready to scale with a local GPU.**

![Apprentice — How It Works](../assets/images/ai/flowchart_apprentice.png){ .alch-showcase-img }

---

## Why Apprentice Exists

Most of the tokens a cloud AI assistant burns are not spent solving hard design problems. They get chewed up reading huge files just to locate 20 relevant lines, scanning noisy crash logs, or checking routine syntax and unit tests.

Apprentice sits beside your cloud assistant over MCP or the native Pi ExtensionAPI to handle that heavy lifting locally. It shrinks verbose logs, doc extracts, and code outlines by **`87.0%`–`99.6%`** before anything crosses to the cloud, cutting billed cloud quota by **up to `43.0%`** (**up to `57.2%`** uncached input in paired live cloud E2E) while verifying every quoted span verbatim on disk in under `1 ms`.

---

## Core Capabilities

1. **Instant `0-GPU` Mode on Turn 1 (Any Machine):** Pure Python `3.10+` CPU extractors stay active on Turn 1 across every cloud model—trimming exact symbol lookups, folder/glob outlines, `250 KB` crash logs (`-99.6%`), noisy command outputs, syntax checks, and unit-test receipts in sub-millisecond time (`0.50 ms` `BASE-V1` geomean; `0.074–0.080 ms` Pi fast paths), plus a standalone headless CLI (`apprentice batch` and `apprentice digest`).
2. **Automatic Local GPU Scaling (`Tier S` / `M` / `L`) & Opt-In Async Push:** When a local OpenAI-compatible runtime (`llama.cpp` `llama-server`, LM Studio, or Ollama) is available on loopback, Apprentice auto-calibrates to your GPU—from `Tier S` (`8 GB`) single-file reads/reviews through `Tier M` (`12–24 GB`) and `Tier L` (`24–32+ GB`) multi-slot semantic reads, PR reviews, bounded drafts, async `deep=True`, opt-in zero-poll async push (`5.72 ms` RTT), and silent split-compute speculative reviews (`99.8%` live dual-GPU overlap).
3. **Disk-Verified Grounding:** Every extracted block and line citation is checked directly against disk before it reaches your main assistant, so local compression doesn't trade away factual accuracy.
4. **Zero-Dependency Portability:** Runs on pure Python `3.10+` stdlib with zero `pip` dependencies and zero outbound telemetry.

---

## Verified Real-World Benchmarks

In **`r1.4.0`**, every tier is verified across **`476` offline unit tests** and the standalone **`Alchemical-Benchmarks`** `SHA-256` sealed Dual-Scorecard (`BASE-V1` + `STRESS-V1` + `12`-step `D2D`): **`0-GPU` `8/8` `BASE-V1` PASS** (`0.50 ms` geomean, `0.0` sigma), **`Tier M` `14/14` `BASE-V1` PASS** (`82.92` `STRESS-V1`), **`Tier L` 1×GPU `15/15` `BASE-V1` PASS** (`84.30` `STRESS-V1`, `+2.93%` efficiency, `3.57×` Warm-KV), and **`Tier L` 2×GPU 3-slot `15/15` `BASE-V1` PASS** (`88.81` `STRESS-V1`, `100%` `ST-DRAFT`). Native Pi async E2E achieves **`99.8%` live dual-GPU overlap** (`5.72 ms` push RTT, `6/6` silent Track 2 reviews, `0` orphans), **`486` live daily workstation calls** saved **`+10,034,729` net tokens (`93.7%` net, `99.2%` VRF, `0` errors)**, and paired live cloud E2E v4 recorded **`-31.6%` to `-43.0%` billed `WTok5x`** (**`-47.6%` to `-57.2%`** uncached input).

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
