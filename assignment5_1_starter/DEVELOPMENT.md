# Running the project

## Setup

Requires Python 3.11+ and [uv](https://docs.astral.sh/uv/getting-started/installation/). On macOS, install uv with `brew install uv`.

From `assignment5_1_starter`, install the locked dependencies:

```bash
uv sync --locked
```

This creates `.venv` with the analysis libraries and Jupyter tools.

## VS Code

1. Open the project folder and install the **Python** and **Jupyter** extensions.
2. Open [`prompt.ipynb`](prompt.ipynb).
3. Click **Select Kernel → Python Environments** and choose the project's `.venv`.
4. Use **Run All**, then save the notebook to retain outputs.

If the kernel is missing, run **Python: Select Interpreter** from the Command Palette and select `.venv/bin/python` (Windows: `.venv\Scripts\python.exe`). Then select it as the notebook kernel.

## JupyterLab alternative

From the project folder:

```bash
uv run jupyter lab
```

Open `prompt.ipynb` in the browser and run the cells in order. Press **Ctrl+C** in the terminal to stop the server.

## Notes

- Run from the project folder so `data/coupons.csv` resolves correctly.
- After changing earlier cells, restart the kernel and use **Run All**.
- For missing imports, check the selected kernel and rerun `uv sync --locked`.
- Add dependencies with `uv add package-name`; commit `pyproject.toml` and `uv.lock` together. Do not commit `.venv`.
- See [`README.md`](README.md) for the statistical summary and findings.
