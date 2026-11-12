# ML_project — 90-Day Repeat Purchase Prediction (Group 37)

Predicts, for each purchase, whether the same customer buys again within the next 90 days
(`repeat_purchase_90d`). Machine Learning homework and project 2026/2027, NOVA IMS.

## How to run

1. **Data:** copy `train.csv`, `test.csv`, `clientes.csv` and `sample_submission.csv` from the
   Kaggle competition into the `data/` folder (they are not in git).
2. **Environment:** `conda env create -f environment.yml`, then `conda activate machine_learning`.
3. **Notebooks:** start Jupyter from the activated environment (`jupyter notebook`) and run
   them in this order:

| Notebook | What it does | Approx. time |
|---|---|---|
| `notebooks/01_eda.ipynb` | Data exploration (task 1) | < 1 min |
| `notebooks/02_preprocessing.ipynb` | Preprocessing and feature selection (tasks 2 and 3) | ~7 min |
| `notebooks/03_modelling.ipynb` | Models, threshold, final model and submission (task 4) | ~10 min |

`notebooks/preprocessing.py` holds the final preparation and the evaluation helpers. Notebooks
02 and 03 import it, so it must stay in the same folder as the notebooks.

## Submissions

`submissions/ML_Group_37_VersionXX.csv`, written by the last cell of notebook 03. The final
submission is `ML_Group_37_Version08.csv` (default logistic regression, threshold 0.5).
`VERSION` is set by hand, and the cell refuses to overwrite an existing file with different
predictions.
