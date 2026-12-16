### Tenet Lab — Subspace Weight Surgery, Low-Bit Quantization & Verifiable AppSec Benchmarks

Open research benchmarks, datasets, and preprints backing **[`tenet-lab`](https://github.com/mrAndreyIsachenko/tenet-lab)** (`pip install tenet-lab`, `Apache-2.0`), the **[Tenet v4](https://huggingface.co/tenet-lab)** Compact MoE & CKA-GGUF model family (`35k+` downloads), and the **Sator Square** agent infrastructure suite ([tenet-lab.org](https://tenet-lab.org) · [hf.co/tenet-lab](https://huggingface.co/tenet-lab)).

> **Core Engine & CLI (`tenet fit`, `tenet compact`, `tenet inspect`, `tenet audit`):** developed and maintained in **[`mrAndreyIsachenko/tenet-lab`](https://github.com/mrAndreyIsachenko/tenet-lab)** — star and track releases there. This organization hosts standalone evaluation benchmarks and reproducible paper artifacts.

#### Open Benchmarks & Datasets (`github.com/tenet-lab` · `hf.co/tenet-lab`)

| Benchmark / Artifact | Repository & Dataset | Paper / DOI | Scope |
| :--- | :--- | :--- | :--- |
| **`SecGym-Eval`** | **[`tenet-lab/SecGym-Eval`](https://github.com/tenet-lab/SecGym-Eval)** · [HF Dataset](https://huggingface.co/datasets/tenet-lab/SecGym-Eval) | [Zenodo `10.5281/zenodo.24945467`](https://doi.org/10.5281/zenodo.24945467) | Deterministic `pytest`-oracle white-box vulnerability patching & `Paired-SAFE` (`0`-FP abstention) benchmark (`80` episodes across `5` CWE families + embargo-safe `GHSA` disclosure ledger) |
| **`Tenet v4 GGUF & LoRA`** | [HF Model Collection (`8` models)](https://huggingface.co/tenet-lab) | [Zenodo `10.5281/zenodo.24845085`](https://doi.org/10.5281/zenodo.24845085) | `~52%` REAP-compacted Sparse MoE (`Qwen4`/`Qwen3.6` `35B→16B-A3B`, `Gemma-4`, `Inkling-2`) & air-gapped `AppSec Pro` adapters |

#### Core Engine & Sator Square Developer Suite (`github.com/mrAndreyIsachenko/*`)

| Layer | Package | CLI | Scope |
| :--- | :--- | :--- | :--- |
| `RETEM` | **[`retem-wire`](https://github.com/mrAndreyIsachenko/retem-wire)** | `retem` | Zero-dependency L7 guard proxy & FinOps harness for coding agents |
| `EDERE` | **[`edere-eval`](https://github.com/mrAndreyIsachenko/edere-eval)** | `edere` | AST patch verifier & DPO/SFT outcome grader |
| **`TENET`** | **[`mrAndreyIsachenko/tenet-lab`](https://github.com/mrAndreyIsachenko/tenet-lab)** | `tenet` | Flagship CLI: anchor-orthogonal subspace surgery, streaming MoE compaction, CKA-guided quantization & `tenet audit` |
| `EREME` | **[`ereme-box`](https://github.com/mrAndreyIsachenko/ereme-box)** | `ereme` | Ephemeral detached `git worktree` & macOS Seatbelt sandbox |
| `METER` | **[`meter-scan`](https://github.com/mrAndreyIsachenko/meter-scan)** | `meter` | Agent web readiness & DOM protocol scanner |
