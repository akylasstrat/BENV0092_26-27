# BENV0092 — Data Analytics in the Built Environment

MSc Energy Systems and Data Analytics, UCL, 2026/27, Term 2.

We analyse smart meter data, forecast electricity demand and estimate a thermal model from building measurements. We then use the model to schedule heating and battery operation under flat and time-of-use tariffs.

## Set-up

From the repository root, create a Python environment and launch JupyterLab.

```bash
conda create -n BENV0092_26-27 python=3.10.15
conda activate BENV0092_26-27
python -m pip install -r requirements.txt
python -m jupyter lab
```

## Repository structure

Tutorial notebooks will be added to the repository root using the naming convention `tutorial_<week>_<topic>.ipynb`. Worked versions use the suffix `_solution.ipynb`.

| Folder | Contents |
| --- | --- |
| `data/` | Tutorial datasets and source notes |
| `images/` | Illustrations used in notebooks |
| `course_utils/` | Python functions shared across tutorials |
| `scripts/` | Data preparation and validation scripts |
| `teaching/` | Supporting teaching materials |

Run the notebooks from the repository root to resolve relative paths. Generated figures and temporary outputs remain local.
