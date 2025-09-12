# Small Models in Agentic Scenarios

This repository contains experiments comparing the performance of small language models (1B–7B) in agentic tasks.

## 🔍 Overview
We evaluate several open-source models:
- Mistral 7B Instruct  
- Phi-3 Mini (successor of Phi-2)  
- SmolLM-1.7B Instruct  
- _(others optional)_

on simple agent-like tasks:
- Calculator calls  
- Table parsing  
- SQL query generation  
- Bash command writing  

## 📊 Metrics
For each task, we measure:
- Accuracy  
- Latency (time-to-first-token + end-to-end)  
- Throughput (tokens/sec)  
- CPU/GPU usage  
- Energy consumption (where measurable)  

## 🎯 Goal
Identify which types of tasks small models can realistically replace large LLMs without significant quality loss.

## ⚙️ Setup

### 1. Create virtual environment
```bash
python3 -m venv ~/venvs/slm-research
source ~/venvs/slm-research/bin/activate
```

## Install Jupyter kernel
```bash
pip install --upgrade pip
pip install ipykernel
```

## Install packages
On **Mac(M1/M2)** with GPU (Metal):
```bash
CMAKE_ARGS="-DGGML_METAL=ON" pip install -r requirements.txt
```

On other platforms (Linux/Colab/CPU only):
```bash
pip install -r requirements.txt
```

## Register Jupyter kernel
 ```bash
python -m ipykernel install --user --name slm-research --display-name "Python (slm-research)"
 ```

## Start Jupyter
 ```bash
jupyter notebook
 ```

Then open any notebook and switch kernel: **Kernel** > **Change kernel** > **Python (slm-research)**