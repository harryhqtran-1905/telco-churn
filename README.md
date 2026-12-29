# Telco Churn

This project explores customer churn and trains classification models on the Telco churn dataset. The goal is to decide which customers should get a retention offer to make the most profit.

On the locked test set of 1,409 customers, the chosen `rf` model makes about **$3,611** at the 0.370 threshold. Contacting everyone loses about **$5,977**.

## Data

[Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
(Kaggle, user `blastchar`), originally from IBM Sample Data Sets.
7,043 customers, 21 columns. The company is fictional, so the profit figures
show the method and are not real business results.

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

The current recommendation is in `reports/evaluation_writeup.md`: use `rf` at the 0.370 threshold. `logreg` is the runner-up used for the test comparison.

Both notebooks locate the project root automatically, so they can run from `telco-churn`, `telco-churn/notebooks`, or the folder above `telco-churn`.