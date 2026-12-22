### Tenet Lab — Verifiable LLM Weight Surgery, Sparse MoE Compaction & Agent Verification

Open-source language-model systems, custom GPU/Metal kernels, and execution-verified security benchmarks developed at **[Tenet Lab](https://tenet-lab.org)** ([`huggingface.co/tenet-lab`](https://huggingface.co/tenet-lab)).

> **⭐ Flagship Open-Source Compiler & CLI (`pip install tenet-lab`, `Apache-2.0`):** all core development, declarative recipes, and releases live in **[`mrAndreyIsachenko/tenet-lab`](https://github.com/mrAndreyIsachenko/tenet-lab)** — star and track issues/releases there.

---

#### 1. Core Compiler, Kernels & Open Checkpoints

| Artifact | Location | Paper / DOI | Scope |
| :--- | :--- | :--- | :--- |
| **`tenet-lab` Compiler & CLI** | **[`mrAndreyIsachenko/tenet-lab`](https://github.com/mrAndreyIsachenko/tenet-lab)** · [PyPI `tenet-lab`](https://pypi.org/project/tenet-lab/) | [Zenodo `10.5281/zenodo.24705522`](https://doi.org/10.5281/zenodo.24705522) | Declarative subspace weight surgery (`Lancet`), `~52%` streaming `REAP` MoE compaction, disaggregated `Host-PLE` memory planning, zero-PyTorch `GGUF` X-ray (`tenet inspect`), and `CKA-GGUF` / `MLX` / `FP8` export |
| **`Tenet v4` Open Models & LoRAs** | **[`huggingface.co/tenet-lab`](https://huggingface.co/tenet-lab)** (`16` `Apache-2.0` repos) | [Zenodo `10.5281/zenodo.24845085`](https://doi.org/10.5281/zenodo.24845085) | Compact Sparse MoE (`Qwen4` / `Qwen3.6` `35B→16B-A3B` & `12B-A3B`, `Gemma-4-14B-A4B`, `Inkling-2-14B-A3B`) + `Edge` builds (`Qwen3.5-4B`, `Gemma-4-E4B`) + open Stage-2 `SecGym v4` `.gguf` & PEFT LoRA adapters |
| **CUDA & Metal Kernels** | [`tenet-lab/compact-moe`](https://huggingface.co/kernels/tenet-lab/compact-moe) · [`tenet-lab/quant-snap-lancet`](https://huggingface.co/kernels/tenet-lab/quant-snap-lancet) | [Engram-MoE `v5` PDF](https://tenet-lab.org/papers/engram_moe_v5.pdf) | Pre-built HF Kernel Hub extensions (`CUDA` & Apple `Metal`) for compact MoE expert dispatch and fused block-16 quant-snap subspace projection |

#### 2. Verifiable Code Security Benchmarks & GitHub PR Gate

| Benchmark / Product | Location | Paper / DOI | Scope |
| :--- | :--- | :--- | :--- |
| **`SecGym-Eval`** | **[`tenet-lab/SecGym-Eval`](https://github.com/tenet-lab/SecGym-Eval)** · [HF Dataset](https://huggingface.co/datasets/tenet-lab/SecGym-Eval) | [Zenodo `10.5281/zenodo.24945467`](https://doi.org/10.5281/zenodo.24945467) | Polyglot (`Python` + `TypeScript`) execution-gated vulnerability patching & `Paired-SAFE` (`0`-FP abstention) benchmark (`80` episodes + embargo-safe `GHSA` ledger) |
| **`Stratified-72 v1.1.0`** | [Zenodo Artifact & Paper](https://zenodo.org/records/25492788) · [Scholar Index](https://tenet-lab.org/papers/stratified-72.html) | [Zenodo `10.5281/zenodo.25492788`](https://doi.org/10.5281/zenodo.25492788) | Closed-loop in-repo vulnerability localization & paired-control exploit verification across 6 ecosystems (`38.9%` vs `5.6%` SAST union, `1.0%` ordinary-PR FPR) |
| **`Edere` Silent PR Gate** | **[`tenet-lab.org/edere.html`](https://tenet-lab.org/edere.html)** (`edere-guard`) | — | Zero-nitpick GitHub App catching silent AI agent test tampering, `Fix-Bypass` regressions, and cross-file `Caller / Sibling` invariant breaks before merge (free for public OSS repos) |
