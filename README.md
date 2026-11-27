<div align="center">

# SilentAgora

<p align="center">
  <a href="#release-roadmap"><img src="https://img.shields.io/badge/Status-Under%20Review-orange.svg" alt="Status: Under Review"></a>
  <a href="#planned-repository-structure"><img src="https://img.shields.io/badge/Code-Coming%20Upon%20Acceptance-blue.svg" alt="Code: Coming Upon Acceptance"></a>
  <a href="https://huggingface.co/naiqi/SilentAgora"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20Weights-LoRA%20Adapters%20Coming%20Soon-yellow.svg" alt="Model Weights"></a>
  <a href="#license"><img src="https://img.shields.io/badge/License-Apache%202.0-green.svg" alt="License: Apache 2.0"></a>
</p>

</div>

---

> [!NOTE]
> **Pre-Release Notice:** This repository hosts the upcoming official release of **SilentAgora**. Our paper is currently under peer review; the full source code, data splits, and model weights will be made publicly available here and on Hugging Face Hub **upon acceptance**.

---

## Release Roadmap

- [ ] **Source Code:** Complete training, inference, evaluation, and analysis codebase.
- [ ] **Model Weights:** Lightweight PEFT LoRA checkpoints hosted on Hugging Face Hub.
- [ ] **Data & Evaluation Suite:** Decontaminated prompt splits and unified multi-benchmark evaluation scripts.
- [ ] **Reproducibility Scripts:** End-to-end scripts for reproducing all reported tables and figures.

---

## Planned Repository Structure

```text
SilentAgora/
├── src/                  # Core library: inference engine, training pipeline, data & benchmark loaders, graders
│   └── curation/         # Data preprocessing, decontamination, and split construction utilities
├── scripts/              # CLI entrypoints for data preparation, training, multi-benchmark evaluation, and analysis
├── data/                 # Frozen, decontaminated prompt splits (JSONL)
├── tests/                # Unit tests for data processing and core training/evaluation components
├── third_party/          # Self-contained symbolic math verification utilities
└── requirements.txt      # Minimal Python dependency list
```

### Runtime & Hardware Requirements

- **Software:** Python 3.10+, PyTorch 2.4+ (`bfloat16`), `transformers`, `peft`, `safetensors`, `sympy`, `scipy`, `numpy`, `pyarrow`
- **Hardware:** Designed to run natively on standard 24 GB GPUs (e.g., NVIDIA RTX 3090 / 4090) without heavy distributed serving dependencies.

---

## Planned Model Weights

All released checkpoints are lightweight **PEFT LoRA adapters** (`adapter_model.safetensors` + `adapter_config.json`, `bfloat16`, ~39–71 MB each) that load directly onto official open-weight Hugging Face base models—no modified base weights are required.

### 1. Core Checkpoints (8 LoRA Adapters, ~425 MB Total)

| Base Model (Hugging Face ID) | Adapters to Release | Approx. Size (Each) | Format | Status |
| :--- | :---: | :---: | :---: | :---: |
| `Qwen/Qwen3-4B-Base` | 1 | ~63 MB | PEFT LoRA (`safetensors`) | Coming Soon |
| `Qwen/Qwen3-1.7B-Base` | 2 | ~67 MB | PEFT LoRA (`safetensors`) | Coming Soon |
| `Qwen/Qwen2.5-1.5B` | 1 | ~71 MB | PEFT LoRA (`safetensors`) | Coming Soon |
| `meta-llama/Llama-3.2-1B-Instruct` | 1 | ~43 MB | PEFT LoRA (`safetensors`) | Coming Soon |
| `Qwen/Qwen3-0.6B-Base` | 2 | ~39 MB | PEFT LoRA (`safetensors`) | Coming Soon |
| `Qwen/Qwen3-0.6B` | 1 | ~39 MB | PEFT LoRA (`safetensors`) | Coming Soon |

### 2. Matched Baseline Checkpoints (Optional Reproduction Bundle, 8–10 LoRA Adapters, ~520–630 MB Total)

To facilitate exact reproduction of all main comparison tables, we also plan to release the matched baseline LoRA checkpoints trained under identical setups:
- **`Qwen/Qwen3-4B-Base`:** 4 matched baseline adapters (~63 MB each)
- **`Qwen/Qwen3-1.7B-Base`:** 4 matched baseline adapters (~67 MB each)
- **Cross-family baselines (`Qwen2.5-1.5B`, `Llama-3.2-1B-Instruct`):** 2 additional reference adapters (~71 MB / ~43 MB)

---

## Citation

BibTeX citation details will be updated upon paper acceptance.

## License

Code will be released under the **Apache 2.0 License**. Released LoRA weights remain subject to the respective licenses of their underlying base models (`Qwen3`, `Qwen2.5`, and `Llama-3`).
