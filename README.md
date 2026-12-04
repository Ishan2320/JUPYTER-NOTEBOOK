# Day 1: Conda & Jupyter Notebook Setup

## Steps Completed
1. Installed **Miniconda3** (64-bit) on Windows.
2. Created a fresh isolated virtual environment named `pipeline_env` with Python 3.11, JupyterLab, and `ipykernel`:
   ```bash
   conda create -n pipeline_env --override-channels -c conda-forge python=3.11 jupyterlab ipykernel -y
