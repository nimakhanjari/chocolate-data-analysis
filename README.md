# Chocolate Data Analysis

A three-stage Python/Pandas learning project: clean chocolate ratings, derive a rule-based price, and compare companies to select products. This is exploratory analysis and rule-based pricing, not a trained price-prediction model.

| Stage | Notebook | Purpose |
|---|---|---|
| 1 | `step1/analysis.ipynb` | Clean the source table and produce `chocolate_preprocessed.csv` |
| 2 | `step2/analysis.ipynb` | Rescale ratings and compute prices and dark-chocolate subsets |
| 3 | `step3/analysis.ipynb` | Group companies, compare ratings, and select products |

## Run

Install `requirements.txt` and run the notebooks in stage order in Jupyter. Each kernel should start in its notebook's directory. The cross-stage paths are relative, so this copy no longer requires the original Windows Desktop path. CSV snapshots are included from the coursework archive. Notebook submission-packaging cells are retained but their generated ZIP/NPZ files are ignored.

## Attribution and limitations

The Persian exercise instructions and starter structure come from the original learning materials (Quera-style notebook templates); this is a coursework solution, not an independently designed dataset or assignment. The original dataset provider and collection date are not recorded in the available files. Outputs were cleared for a fresh execution; no new benchmark is claimed.

## Validation

All code cells in all three stages executed successfully in isolated copies on 2026-11-26 (Python 3.12, Pandas 3.1.1, NumPy 2.5.5, Seaborn 0.13.2). Stage 1 and 2 each processed 1,795 rows; stage 3 retained 1,000 rows after the cocoa-percent filter. This checks execution, not the economic validity of the pricing assumptions. Submission filenames were updated to match the renamed notebooks.
