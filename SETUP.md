# Setup Guide

## 1. Create a virtual environment

```bash
python -m venv .venv
```

Windows:
```bash
.venv\Scripts\activate
```

Linux/macOS:
```bash
source .venv/bin/activate
```

## 2. Install dependencies

```bash
pip install -r requirements.txt
```

## 3. Run an experiment

Example:

```bash
python Experiment-01/program.py
```

Experiments involving Stable Diffusion require a CUDA-capable GPU and the appropriate PyTorch/CUDA setup.

Experiment 12 starts a Gradio interface and may create a public sharing URL when `share=True`.
