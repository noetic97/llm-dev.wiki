# Environment Setup

## Development Environment

### System Configuration
- WSL2 Ubuntu on Windows 11
- NVIDIA RTX 4090
- CUDA 12.7
- Python 3.10.15
- PyTorch 2.5.1

### Core Components
1. **WSL2 Configuration**
   ```ini
   [wsl2]
   memory=48GB
   processors=16
   gpu=true
   nestedVirtualization=true
   swap=8GB
   localhostForwarding=true
   ```

2. **Conda Environments**
   - `llm-dev`: Development environment

   ```bash
   conda activate llm-dev

    # Core packages:
        - pytorch with cuda
        - transformers
        - tensorboard
        - jupyter
        - development tools (black, isort, flake8)
   ```  

   - `model-playground`: Experimentation environment

   ```bash
   conda activate model-playground
   
   # Core packages:
        - pytorch with cuda
        - jupyter
        - basic data science stack
   ```

3. **VS Code Setup**
    - WSL integration
    - Python extension
    - Jupyter support
    - Git integration
    - Remote Development pack

### Project Structure
```
llm-dev/
├── src/               # Source code
│   ├── models/       # Model implementations
│   ├── data/         # Data handling
│   ├── utils/        # Helper functions
│   └── training/     # Training logic
├── notebooks/        # Learning & experiments
├── scripts/      # Utility scripts
├── data/         # Dataset storage
├── models/       # Saved models
└── docs/         # Documentation
```

### Verification Steps

```python
# Test environment setup
import torch
import sys

print(f"Python version: {sys.version}")
print(f"PyTorch version: {torch.__version__}")
print(f"CUDA available: {torch.cuda.is_available()}")
if torch.cuda.is_available():
    print(f"CUDA device: {torch.cuda.get_device_name(0)}")
```
