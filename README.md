# Boston House Price Prediction

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python) ![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange) ![ML](https://img.shields.io/badge/Model-Linear%20Regression-success)

An educational machine-learning notebook exploring the Boston Housing dataset and using **Linear Regression** to estimate house values from tabular features.

> **Important:** This historical dataset has known ethical and methodological limitations. This notebook is for learning and must not be used for real property valuations or lending decisions.

## Objectives
- Inspect the dataset, feature types and missing values.
- Perform exploratory data analysis.
- Prepare model features and target.
- Train a Linear Regression baseline and evaluate predictions.

## Repository contents
- `Boston house price prediction.ipynb` — analysis and modelling notebook.
- `BostonHousing.csv` — source dataset.

## Workflow

```mermaid
flowchart TD
 A[CSV dataset] --> B[Load and inspect]
 B --> C[Clean and prepare]
 C --> D[Exploratory analysis]
 D --> E[Select features and target]
 E --> F[Train/test split]
 F --> G[Linear Regression]
 G --> H[Evaluate predictions]
```

## Stack
Python, Jupyter, Pandas, NumPy, Matplotlib/Seaborn and scikit-learn (as used by the notebook).

## Installation and run
**Prerequisites:** Python 3 and Jupyter Notebook/JupyterLab.

```bash
git clone https://github.com/M-Abdullah-Shahzad/house-price-prediction.git
cd house-price-prediction
python -m venv .venv
```

Activate the environment:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS/Linux
source .venv/bin/activate
```

Install notebook dependencies and launch:

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn
jupyter notebook
```

Open **Boston house price prediction.ipynb** and run cells in order. Keep the CSV in the repository root unless the notebook path is changed.

## Validation / test cases
No standalone automated test suite is documented. Use these notebook checks:

| Test | Expected result |
|---|---|
| Load dataset | CSV loads successfully |
| Inspect schema | Rows, columns and null counts display |
| Split data | Train/test partitions are non-empty |
| Fit model | Linear Regression fits without an exception |
| Predict | One prediction is returned per test row |
| Evaluate | Notebook produces numeric evaluation metrics |

These are suggested manual checks, not claimed executed test results.

## Limitations and next steps
- The data is historical and has ethical limitations.
- Linear Regression may underfit nonlinear patterns.
- Add residual analysis, cross-validation and a modern, ethically reviewed dataset before drawing broader conclusions.
- Do not claim a score unless reproduced from the notebook.

## License
No license is declared. Contact the repository owner before reuse.
