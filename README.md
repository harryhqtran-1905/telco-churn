# Telco Churn

This project explores customer churn and trains classification models on the Telco churn dataset. The goal is to decide which customers should get a retention offer to make the most profit.

## Project layout

```text
telco-churn/
├── data/
│   ├── raw/telco_churn.csv
│   └── processed/
│       ├── train.csv
│       └── test.csv
├── notebooks/
│   ├── 01_eda.ipynb
│   └── 02_modeling.ipynb
├── reports/
│   ├── evaluation_writeup.md
│   └── figures/reliability_oof.png
├── requirements.txt
├── .gitignore
└── README.md
```

| File | Purpose |
|---|---|
| `notebooks/01_eda.ipynb` | Load the raw data, explore churn patterns, and write the locked train/test split |
| `notebooks/02_modeling.ipynb` | Set business assumptions, compare models, and evaluate on the test set |
| `reports/evaluation_writeup.md` | Short summary of assumptions, test results, and the recommendation |
| `reports/figures/reliability_oof.png` | Out-of-fold reliability diagram from model selection |

## Setup

Open the `telco-churn` folder as the project root.

Install the Python packages listed in `requirements.txt`:

```bash
pip install -r requirements.txt
```

That file currently pins:

```text
pandas==3.0.1
numpy==2.4.3
matplotlib==3.10.8
scikit-learn==1.8.0
jupyter
```

`sklearn` is installed as the package `scikit-learn`.

### Check versions

Use the same environment as the notebook kernel.

```bash
python --version
pip show pandas numpy matplotlib scikit-learn jupyter
```

Inside a notebook:

```python
import sys
import pandas as pd
import numpy as np
import matplotlib
import sklearn

print(sys.version)
print(pd.__version__)
print(np.__version__)
print(matplotlib.__version__)
print(sklearn.__version__)
```

## Reproduce the analysis

Run the notebooks in this order:

1. `notebooks/01_eda.ipynb`
2. `notebooks/02_modeling.ipynb`

Both notebooks use `SEED = 42`. The EDA notebook writes:

- `data/processed/train.csv`
- `data/processed/test.csv`

The modeling notebook uses that locked split. Keep the test set unused until the final evaluation.

The current recommendation is in `reports/evaluation_writeup.md`: use `rf` at the 0.370 threshold, or `logreg` if the model must be easy to explain.

## File paths on macOS and Windows

Notebooks load files with **relative paths**. Python resolves those paths from the kernel’s current working directory:

```python
import os
print(os.getcwd())
```

That starting folder can differ by editor and by how the project is opened. A path that works in one setup can fail in another.

### Working directory

| Kernel start folder | Path to `train.csv` |
|---|---|
| parent of `telco-churn` | `telco-churn/data/processed/train.csv` |
| `telco-churn` | `data/processed/train.csv` |
| `telco-churn/notebooks` | `../data/processed/train.csv` |

The notebooks currently use paths such as:

```python
df = pd.read_csv("telco-churn/data/raw/telco_churn.csv")
train_df = pd.read_csv("telco-churn/data/processed/train.csv")
test_df = pd.read_csv("telco-churn/data/processed/test.csv")
```

Those paths work when the kernel starts in the **parent folder** of `telco-churn`. If you open `telco-churn` itself, drop the `telco-churn/` prefix:

```python
df = pd.read_csv("data/raw/telco_churn.csv")
train_df = pd.read_csv("data/processed/train.csv")
test_df = pd.read_csv("data/processed/test.csv")
```

If `FileNotFoundError` appears, print `os.getcwd()` and match the path to that folder.

### macOS vs Windows path style

Full paths are machine-specific:

- macOS: `/Users/<name>/.../telco-churn/data/processed/train.csv`
- Windows: `C:\Users\<name>\...\telco-churn\data\processed\train.csv`

Use relative paths, and write folder separators with `/` on both systems:

```python
train_df = pd.read_csv("data/processed/train.csv")
```

Avoid copying Windows paths that use `\`. In a Python string, `\` is an escape character.

### Portable loading

This helper finds `data/processed` from the current folder or any parent folder, on macOS and Windows:

```python
from pathlib import Path
import pandas as pd

def find_data_dir(start: Path = Path.cwd()) -> Path:
    for folder in [start, *start.parents]:
        candidate = folder / "data" / "processed"
        if candidate.exists():
            return candidate
        candidate = folder / "telco-churn" / "data" / "processed"
        if candidate.exists():
            return candidate
    raise FileNotFoundError("Could not find data/processed")

data_dir = find_data_dir()
train_df = pd.read_csv(data_dir / "train.csv")
test_df = pd.read_csv(data_dir / "test.csv")
```
