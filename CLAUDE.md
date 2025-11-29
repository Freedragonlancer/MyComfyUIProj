# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a ComfyUI Desktop installation - a visual AI engine for designing and executing stable diffusion pipelines using a node-based interface. The main codebase is located in `resources/ComfyUI/`.

## Directory Structure

- `resources/ComfyUI/` - Main ComfyUI backend source code
- `custom_nodes/` - User-installed custom nodes
- `models/` - AI model files (checkpoints, loras, VAE, etc.)
- `input/` - Input files for workflows
- `output/` - Generated outputs
- `.venv/` - Python virtual environment

## Running ComfyUI

```bash
# Run the application (from resources/ComfyUI directory)
python main.py

# With custom options
python main.py --listen 0.0.0.0 --port 8188
python main.py --preview-method taesd  # Enable high-quality previews
python main.py --lowvram  # For GPUs with limited VRAM
python main.py --cpu  # CPU-only mode (slow)
```

## Testing

```bash
# Install test dependencies
pip install -r tests-unit/requirements.txt
pip install pytest websocket-client opencv-python scikit-image

# Run unit tests
pytest tests-unit/

# Run inference tests
pytest tests/inference

# Run all tests
pytest
```

## Code Architecture

### Entry Points
- `main.py` - Application entry point, initializes server and loads nodes
- `server.py` - aiohttp-based web server (PromptServer class)
- `execution.py` - Workflow execution engine (PromptExecutor class)

### Core Modules
- `nodes.py` - Built-in node definitions (sampling, conditioning, etc.)
- `folder_paths.py` - Model path resolution and directory management
- `comfy/` - Core diffusion model handling:
  - `model_management.py` - GPU memory management, model loading/unloading
  - `samplers.py` - Diffusion sampling algorithms
  - `sd.py` - Stable Diffusion model wrapper
  - `controlnet.py` - ControlNet implementation
  - `cli_args.py` - Command-line argument definitions
- `comfy_extras/` - Additional node implementations (nodes_*.py files)
- `comfy_execution/` - Workflow graph execution and caching

### Custom Node Development
Nodes follow a class-based pattern with these key elements:
```python
from comfy.comfy_types import IO, ComfyNodeABC, InputTypeDict

class MyNode(ComfyNodeABC):
    @classmethod
    def INPUT_TYPES(s) -> InputTypeDict:
        return {"required": {"input_name": (IO.IMAGE,)}}

    RETURN_TYPES = (IO.IMAGE,)
    FUNCTION = "process"
    CATEGORY = "custom"

    def process(self, input_name):
        # Implementation
        return (result,)
```

### Model Paths Configuration
Model search paths are defined in `folder_paths.py`. To share models with other UIs, create `extra_model_paths.yaml` based on `extra_model_paths.yaml.example`.

## Linting

Uses ruff for linting with rules configured in `pyproject.toml`:
- Pyflakes (F) - syntax errors and undefined names
- Warnings (W)
- Security checks (S102, S307)
- Print usage (T)

## Key CLI Arguments

| Argument | Description |
|----------|-------------|
| `--listen IP` | IP to listen on (default: 127.0.0.1) |
| `--port PORT` | Port number (default: 8188) |
| `--lowvram` / `--novram` | Reduce VRAM usage |
| `--gpu-only` / `--highvram` | Keep models in VRAM |
| `--use-pytorch-cross-attention` | Use PyTorch 2.0 attention |
| `--use-sage-attention` | Use SageAttention |
| `--cache-lru N` | LRU caching with N results |
| `--preview-method taesd` | High-quality latent previews |
| `--extra-model-paths-config PATH` | Load additional model paths |
