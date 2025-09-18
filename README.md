# Workshop for AI Summer of Code Sep 2025

## Getting Started

- You can run the code in the **cloud**. The Colab notebook is located [here](https://colab.research.google.com/drive/1z9G1O5HMh4LUvrzS3sUYgzWLlT1rDnY-?usp=sharing). It will come with instructions on how to install the additional libraries in Colab. Please install these at the beginning of the session.

- You can run the [Jupyter notebook](https://github.com/smasis001/aisoc-workshop/blob/main/aisoc_interpretability.ipynb). **locally**. You will need `Python >= 3.11` (supported range: `>=3.10,<3.12`) and either use `uv` (recommended), `poetry`, or `conda` / `mamba` to create an environment and install the required libraries including Jupyter. You can also install using `requirements.txt` (`pip install -r requirements.txt`) into an existing environment (with Jupyter already independently installed).

### Quickstart (uv)

[uv](https://github.com/astral-sh/uv) is a fast, drop-in replacement for pip + venv + pip-tools.

```bash
# 0) (Optional) ensure uv is installed
# curl -LsSf https://astral.sh/uv/install.sh | sh

# 1) Create & use a project-local venv (./.venv)
uv venv --python 3.11
source .venv/bin/activate   # (Windows: .venv\Scripts\activate)

# 2) Install from pyproject with pins
uv pip install -e .

# or, to sync exactly from pyproject (and lock):
uv lock
uv sync

# 3) Start the notebook 
jupyter notebook aisoc_interpretability.ipynb
```

### Quickstart (poetry)

```bash
# 0) Install Poetry (if needed)
# curl -sSL https://install.python-poetry.org | python3 -

# 1) Use a compatible Python; Poetry will honor the constraint
poetry env use 3.11

# 2) Install deps and create venv
poetry install

# 3) Run commands inside the venv
poetry run python -c "import shap, sklearn; print('ok')"
poetry shell  # (optional) spawn a shell inside the env

# 4) Start the notebook 
jupyter notebook aisoc_interpretability.ipynb
```

### Quickstart (conda)

Use Conda for robust Python/runtime pinning, then install the pinned PyPI packages via pip inside the environment.

```bash
# 1) Create a base Conda env with Python 3.11 and all the required packages
conda env create -f environment.yml

# 2) Activate the environment
conda activate aisoc-workshop

# 3) Start the notebook 
jupyter notebook aisoc_interpretability.ipynb
```

### Quickstart (mamba)

```bash
# 1) Create a base Conda env with Python 3.11 and all the required packages
mamba env create -f environment.yml

# 2) Activate the environment
mamba activate aisoc-workshop

# 3) Start the notebook 
jupyter notebook aisoc_interpretability.ipynb
```