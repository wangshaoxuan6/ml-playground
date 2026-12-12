# ML Playground

This repository uses Jupyter notebooks to reproduce experimental results from [understanding_dl](https://github.com/xuzhiqin1990/understanding_dl) and explore related ideas in deep learning.

## Project setup

The project uses Python 3.11. If you want to follow along, install uv, then run this command from the repository root to create `.venv` and install the dependencies pinned in `uv.lock`.

```bash
uv sync --locked
```

Open the repository folder in VS Code with the Python and Jupyter extensions installed. In the notebook's kernel picker, choose the environment at `.venv/bin/python`. Use the repository root as the notebook's working directory so relative paths resolve correctly.

## Repository structure

Notebooks and results are grouped by topic, with separate directories for work in progress and work retained after review.

```text
.
├── notebooks/          # Experiment notebooks
│   └── <topic>/
│       ├── ongoing/
│       └── finished/
├── results/            # Experiment outputs
│   └── <topic>/
│       ├── ongoing/
│       └── finished/
├── pyproject.toml      # Project configuration and dependencies
├── uv.lock             # Locked dependency versions
└── AGENTS.md           # AI-assisted learning and review guidelines
```

Within each topic, `ongoing/` holds work in progress and `finished/` holds work selected for retention after review. Keep each retained run's configuration and outputs together.

Notebooks are currently tracked in Git only after they’ve been reviewed and moved to `notebooks/<topic>/finished/`. Git ignores the`ongoing/` directories and the entire `results/` directory.

## Experiment workflow

1. Edit and run notebooks **only in `notebooks/<topic>/ongoing/`**. Save new generated outputs **only in the corresponding `results/<topic>/ongoing/` directory**. Reserve the corresponding `finished/` directories for notebooks and results you have reviewed and chosen to retain.
2. When you are satisfied with an experiment, move its notebook and associated results directly to the corresponding `finished/` directories. **Leave file paths inside the notebook unchanged**, since it will be copied back to `ongoing/` before being edited or run again. Keep earlier finished records intact when archiving a revision.
3. To resume a finished experiment, copy its notebook and any required results back to the corresponding `ongoing/` directories, then work on those copies.

For AI-assisted work, see [AGENTS.md](AGENTS.md) for the project's learning and review workflow.

More experiments will be conducted and added over time.
