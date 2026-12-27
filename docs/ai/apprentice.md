---
description: Pure Python 3.10+ local AI sidecar that filters large files, diffs, logs, and test runs before anything crosses to the cloud, instant on CPU and scalable on local GPUs.
image: assets/images/ai/flowchart_apprentice.png
---

# Apprentice — Local AI Sidecar

<span class="alch-pill">r1.4.2 Pi-First</span> <span class="alch-pill alch-pill--muted">Apache 2.0</span> <span class="alch-pill alch-pill--muted">Pure Python 3.10+</span>

**Stretch your cloud AI quota with local file filtering, verified diff reviews, and bounded starter drafts, instant on CPU and ready to scale with a local GPU.**

![Apprentice r1.4.2 Overview](../assets/images/ai/apprentice_hero_card.svg){ .alch-diagram-svg }

---

## Why Apprentice Exists

Most of the tokens a cloud AI assistant burns are not spent solving hard design problems. They get chewed up reading huge files just to locate 20 relevant lines, scanning noisy crash logs, or checking routine syntax and unit tests.

Apprentice sits beside your cloud assistant via the native Pi ExtensionAPI (`clients/pi/`) or standard `stdio` MCP to handle that heavy lifting locally. Across matched whole-suite `pi_e2e` benchmarks (`170/170` valid trials PASS, `0` drift), it cuts cumulative paid cloud spend by **`-36.0%`** (`0-GPU`) to **`-38.3%`** (`GPU`) in real USD on GPT-6 Astra and cuts cloud quota by **`-32.2%`** (`0-GPU`) to **`-27.8%`** (`GPU`) on Gemini Neon, while keeping every quoted span verbatim-verified on disk.

---

## Core Capabilities

1. **Instant `0-GPU` Mode on Turn 1 (Any Machine):** Pure Python `3.10+` CPU tools stay active from Turn 1 across every model, handling deterministic AST outlines, targeted symbol extraction, noisy `bash_sieve` log compaction, syntax/secret checks (`< 250 ms`), and compact unit-test receipts (`<= 250 B`), plus a standalone headless CLI (`apprentice batch` and `apprentice digest`).
2. **Automatic Local GPU Scaling (`Tier S` / `M` / `L`) & Cancellation:** When a local OpenAI-compatible runtime (`llama.cpp` `llama-server`, LM Studio, or Ollama) runs on `127.0.0.1`, Apprentice auto-calibrates VRAM, context, and slots across `Tier S` (`8 GiB`), `Tier M` (`12–24 GiB`), and `Tier L` (`24–32+ GiB`), unlocking grounded multi-file Q&A, compound `gpu+tests+validators` diff reviews, bounded file drafting, async `deep=True`, and socket-abortable request cancellation.
3. **Native Pi Extension (`clients/pi/`) & Turn-Boundary Coalescing:** Isolated `~/.cache/apprentice-pi` runtime with zero-token status telemetry, non-blocking turn-boundary delivery for background jobs and split-compute review alerts, shared burst gating for single-slot GPUs, and automatic wider fast paths for high-context (`>= 128K`) local primary models while leaving cloud `4 KB` floors intact.
4. **Disk-Verified Grounding & Zero Dependencies:** Runs strictly on Python `3.10+` stdlib with zero `pip` installs, zero outbound telemetry, loopback-only networking, and verbatim line verification backed by the `SHA-256` sealed `BASE-V1` floor (`100.0%` VRF, `0` leaks).

![How Apprentice Works](../assets/images/ai/diagram_how_apprentice_works.svg){ .alch-diagram-svg }

---

## Verified Whole-Suite Benchmarks

In **`r1.4.2`**, Apprentice passes **`496/496` offline unit tests** (`python3 -B -m unittest discover -s tests`) and tracks strictly matched whole-suite cumulative totals in **[Alchemical-Benchmarks](https://github.com/Alchemical-3D/Alchemical-Benchmarks)** (paid cloud billing and `$0` local split-compute strictly separated, zero micro-slices):

- **Paid Cloud · GPT-6 Astra (Real USD):** **`-36.0%`** (`0-GPU`) · **`-38.3%`** (`GPU`) · **`-33.0%`** (`Full Stack`) · Peak Context **`-41.8%`**
- **Paid Cloud · Gemini Neon (Total Quota):** **`-32.2%`** (`0-GPU`) · **`-27.8%`** (`GPU`) · **`-27.6%`** (`Full Stack`) · Peak Context **`-64.1%`**
- **Local Model · Split-Compute (`$0` Local):** **`-43.8%`** (`0-GPU`) · **`-37.8%`** (`GPU`) · **`-37.2%`** (`Full Stack`) · Peak Context **`-61.5%`**
- **Sealed Local Floor (`packs/apprentice_local`, `N=3`):** **`15/15` `BASE-V1` PASS** (`100.0%` VRF, `100.0%` Recall, `0` secret leaks/symlink escapes/overwrites), **`84.3 / 100`** `STRESS-V1` headroom, and **`42.4%`** smaller `BASE-V1` wire payload (`12.3 KB -> 7.1 KB`).

---

## Getting Started & Links

- **Latest Official Release:** [Alchemical-3D/Apprentice Releases](https://github.com/Alchemical-3D/Apprentice/releases/latest) *(Recommended — pinned `r1.4.2` tag or SHA-256 verified archive)*
- **Quick-Start & Setup Guide:** [Quick_Start_and_Setup_Guide.md](https://github.com/Alchemical-3D/Apprentice/blob/main/docs/Quick_Start_and_Setup_Guide.md)
- **Local GPU Tuning Guide:** [Local_GPU_Tuning_Guide.md](https://github.com/Alchemical-3D/Apprentice/blob/main/docs/Local_GPU_Tuning_Guide.md)
- **Benchmarks & Savings Explained:** [Benchmarks_and_Savings_Explained.md](https://github.com/Alchemical-3D/Apprentice/blob/main/docs/Benchmarks_and_Savings_Explained.md)
- **Upgrade & Rollback Guide:** [APPRENTICE_UPDATE.md](https://github.com/Alchemical-3D/Apprentice/blob/main/APPRENTICE_UPDATE.md)
- **PyPI Package:** [pypi.org/project/apprentice-mcp](https://pypi.org/project/apprentice-mcp/)
- **GitHub Repository:** [github.com/Alchemical-3D/Apprentice](https://github.com/Alchemical-3D/Apprentice)
- **Issues & Feedback:** [GitHub Issue Tracker](https://github.com/Alchemical-3D/Apprentice/issues)

!!! tip "Support Open-Source Tooling"
    Apprentice is free and open-source under **Apache License 2.0**. If it saves you quota every week, consider [supporting Alchemical-3D on Ko-fi](https://ko-fi.com/alchemical3d) or joining the [Discord](https://discord.gg/aE49DW2xXe).

***
*Documentation prepared with AI editorial assistance • Engineered & maintained by Alchemical-3D.*
