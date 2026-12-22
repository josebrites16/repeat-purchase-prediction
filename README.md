# 90-Day Repeat Purchase Prediction (Group 37)

Predicts, for each purchase, whether the same customer buys again within the next 90 days
(`repeat_purchase_90d`). Machine Learning project 2026/2027, NOVA IMS.
Group 37: José Brites, Rodrigo Gaspar and Vasco Leite.

## How to run

1. **Data:** copy `train.csv`, `test.csv`, `clientes.csv` and `sample_submission.csv` from the
   Kaggle competition into the `data/` folder (they are not in git).
2. **Environment:** `conda env create -f environment.yml`, then `conda activate machine_learning`.
3. **Notebooks:** start Jupyter from the activated environment (`jupyter notebook`) and run
   them in this order:

| Notebook | Sections of the brief | Approx. time |
|---|---|---|
| `notebooks/00_overview.ipynb` | Group member contribution, abstract, I. Business needs (text only) | - |
| `notebooks/01_eda.ipynb` | II. Data exploration | < 1 min |
| `notebooks/02_preprocessing.ipynb` | II. Preprocessing, III. Feature selection | ~8 min |
| `notebooks/03_modelling.ipynb` | III. Models and optimization, V. Deployment | ~15 min |
| `notebooks/04_open_ended.ipynb` | IV. Open-ended: how long does the model last? | ~2 min |

`notebooks/preprocessing.py` holds the final preparation and the evaluation helpers. The
notebooks import it, so it must stay in the same folder as them.

## Submissions

`submissions/ML_Group_37_VersionXX.csv`, written by the deployment section of notebook 03.
The final model is a random forest (500 trees, `min_samples_leaf=26`, `max_features=0.3`,
threshold 0.5) and the final submission is `ML_Group_37_Version09.csv`. `VERSION` is set by
hand, and the cell refuses to overwrite an existing file with different predictions.
