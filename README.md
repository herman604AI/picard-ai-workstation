# Picard AI Workstation

Documentation, configuration templates, and monitoring tooling for **`picard`** — a local multi-GPU Ubuntu Linux workstation built for open-source LLM inference, image generation, and real-time voice/assistant workloads.

---

## Hardware Specifications

| Component | Specification |
| :--- | :--- |
| **GPUs** | Dual NVIDIA RTX PRO 4000 Blackwell |
| **Cooling** | ARCTIC Liquid Freezer III 360 |
| **Case** | Lian Li Lancool 207 (M-ATX) |
| **Operating System** | Ubuntu Linux |
| **Runtime** | CUDA, cuBLAS, cuDNN (see `docs/nvidia-smi.txt`) |

---

## Software Stack

| Layer | Tooling & Models |
| :--- | :--- |
| **LLM Inference** | [Ollama](https://ollama.com/) — `deepseek-r1:70b`, `llama3.3:70b`, `gemma4:31b`, `gemma4-31b-64k:latest`, `gpt-oss:20b` |
| **Chat Frontend** | [Open WebUI](https://github.com/open-webui/open-webui) |
| **Image Generation** | [ComfyUI](https://github.com/comfyanonymous/ComfyUI) (`z_image_turbo_bf16`) |
| **Telemetry & Monitoring** | Conky + `picard-console` (Python / FastAPI) |

---

## Repository Structure

```text
picard-ai-workstation/
├── docs/              # Sanitized hardware & software snapshots (nvidia-smi, system-specs, ollama-models)
├── configs/
│   └── conky/         # Conky desktop monitoring configurations
├── scripts/
│   ├── ollama/        # Helper scripts and model management utilities
│   └── comfyui/       # Workflow JSONs (no model weights included)
└── console/           # picard-console FastAPI backend
