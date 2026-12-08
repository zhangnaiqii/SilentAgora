<div align="center">

# SilentAgora

<p align="center">
  <a href="#release-roadmap"><img src="https://img.shields.io/badge/Status-Under%20Review-orange.svg" alt="Status: Under Review"></a>
  <a href="#planned-repository-structure"><img src="https://img.shields.io/badge/Code-Coming%20Upon%20Acceptance-blue.svg" alt="Code: Coming Upon Acceptance"></a>
  <a href="https://huggingface.co/naiqi/SilentAgora"><img src="https://img.shields.io/static/v1?label=Weights&amp;message=30%20LoRA%20Adapters%20Coming%20Soon&amp;color=yellow&amp;style=flat" alt="Weights: 30 LoRA Adapters Coming Soon"></a>
  <a href="#license"><img src="https://img.shields.io/badge/License-Apache%202.0-green.svg" alt="License: Apache 2.0"></a>
</p>

</div>

---

> [!NOTE]
> **Pre-Release Notice:** This repository hosts the upcoming official release of **SilentAgora**. Our paper is currently under peer review; the full source code, data splits, and model weights (already prepared for release on Hugging Face Hub) will be made publicly available upon acceptance.

---

## Release Roadmap

- [ ] **Source Code:** Complete training, inference, evaluation, and analysis codebase.
- [ ] **Model Weights:** **30 lightweight PEFT LoRA adapters (~1.75 GB total)** prepared on Hugging Face Hub.
- [ ] **Data & Evaluation Suite:** **3 frozen, decontaminated prompt split files (~0.6 MB)** and unified multi-benchmark evaluation scripts.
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
├── third_party/          # Self-contained answer verification utilities
└── requirements.txt      # Minimal Python dependency list
```

### Runtime & Hardware Requirements

- **Software:** Python 3.10+, PyTorch 2.4+ (`bfloat16`), `transformers`, `peft`, `safetensors`, `sympy`, `scipy`, `numpy`, `pyarrow`
- **Hardware:** Designed to run natively on standard 24 GB GPUs (e.g., NVIDIA RTX 3090 / 4090) without heavy distributed serving dependencies.

---

## Planned Model Weights

All prepared checkpoints are lightweight **PEFT LoRA adapters** (`adapter_model.safetensors` + `adapter_config.json`, `bfloat16`, ~39–70 MB each; **30 adapters, ~1.75 GB total** across weights, configs, and **3 frozen prompt split files (~0.6 MB)**) that load directly onto official open-weight Hugging Face base models—no modified base weights are required.

### Hugging Face Hub Layout

```text
<hf-repo-id>/
├── README.md        # Model card and checkpoint index
├── silentagora/     # 8 core LoRA adapters (~425 MB)
├── baselines/       # 15 matched baseline LoRA adapters (~857 MB)
├── ablations/       # 7 controlled ablation LoRA adapters (~466 MB)
└── data/            # 3 frozen, decontaminated prompt split files (~0.6 MB)
```

### Checkpoint Summary by Base Model

| Base Model (Hugging Face ID) | Core (`silentagora/`) | Baselines (`baselines/`) | Ablations (`ablations/`) | Total Adapters | Approx. Size (Each) | Format |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `Qwen/Qwen3-4B-Base` | 1 | 4 | 0 | **5** | ~63 MB | PEFT LoRA (`safetensors`) |
| `Qwen/Qwen3-1.7B-Base` | 2 | 5 | 7 | **14** | ~67 MB | PEFT LoRA (`safetensors`) |
| `Qwen/Qwen2.5-1.5B` | 1 | 1 | 0 | **2** | ~70 MB | PEFT LoRA (`safetensors`) |
| `meta-llama/Llama-3.2-1B-Instruct` | 1 | 2 | 0 | **3** | ~43 MB | PEFT LoRA (`safetensors`) |
| `Qwen/Qwen3-0.6B-Base` | 2 | 2 | 0 | **4** | ~39 MB | PEFT LoRA (`safetensors`) |
| `Qwen/Qwen3-0.6B` | 1 | 1 | 0 | **2** | ~39 MB | PEFT LoRA (`safetensors`) |
| **Total** | **8** | **15** | **7** | **30** | **~1.75 GB total** | PEFT LoRA (`safetensors`) |

### Loading Preview

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer
from peft import PeftModel

base_id = "<base-model-hf-id>"
tokenizer = AutoTokenizer.from_pretrained(base_id)
base_model = AutoModelForCausalLM.from_pretrained(base_id, torch_dtype=torch.bfloat16, device_map="auto")
model = PeftModel.from_pretrained(base_model, "<hf-repo-id>", subfolder="<adapter-subfolder>")
```

---

## Citation

BibTeX citation details will be updated upon paper acceptance.

## License

Code will be released under the **Apache 2.0 License**. Released LoRA weights remain subject to the respective licenses of their underlying base models (`Qwen3`, `Qwen2.5`, and `Llama-3`).
