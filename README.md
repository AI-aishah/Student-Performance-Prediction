# Student Academic Performance Prediction Using Machine Learning Techniques

**CPCS433 — Machine Learning, King Abdulaziz University | Group 17**

This project compares multinomial Logistic Regression and Random Forest for predicting three academic performance levels using the UCI Student Performance dataset. It also examines cross-subject transfer from Portuguese to Mathematics.

## Repository structure

| File | Purpose |
| --- | --- |
| `notebooks/CPCS433_Shared_Preprocessing.ipynb` | Shared data validation, preprocessing and fixed split verification |
| `notebooks/Logistic_Regression.ipynb` | Logistic Regression baseline, tuning, feature selection, engineering, interpretation and final evaluation |
| `notebooks/CPCS433_Random_Forest_Final.ipynb` | Random Forest training, tuning, interpretation and final evaluation |
| `notebooks/CPCS433_Cross_Subject_Generalization.ipynb` | Supplementary Portuguese-to-Mathematics transfer experiment |
| `student-por.csv` | Original Portuguese dataset (649 records) |
| `student-mat.csv` | Original Mathematics dataset (395 records) |
| `cpcs433_shared_protocol_artifacts/` | Shared protocol and fixed development/test and CV fold manifests |
| `requirements.txt` | Python dependencies |

## Reproduce the experiments

1. Download or clone this repository. The repository is public; no access request is required.
2. Open the desired notebook in Google Colab or Jupyter.
3. In Colab, upload `student-por.csv` to `/content`. For the shared preprocessing and Random Forest notebooks, also upload the three files in `cpcs433_shared_protocol_artifacts/` (either into `/content` or the corresponding subdirectory). For cross-subject evaluation, also upload `student-mat.csv` to `/content`.
4. Install the dependencies from `requirements.txt` if needed. The model notebooks use scikit-learn; version 1.8.0 was used in the verified Logistic Regression workflow. For local execution, launch Jupyter from the repository root or configure the data paths in the notebook.
5. Run the cells sequentially. Retain the fixed seeds, dataset row order and manifest assignments. The notebooks include saved results for inspection without rerunning experiments. Reproduction must not be used to select new configurations based on the held-out results.

### Environment & Runtime Notes

- **Python / Libraries:** Use a compatible Python version (Python 3.10+ is recommended) and install `requirements.txt`. The verified Logistic Regression workflow used `scikit-learn==1.8.0`; use the pinned version for reproducibility. Other dependencies include pandas, NumPy, Matplotlib and Seaborn.
- **Execution order:** Run `notebooks/CPCS433_Shared_Preprocessing.ipynb` first to verify the dataset SHA-256 checksum and shared split/fold manifests. Then run `notebooks/Logistic_Regression.ipynb` and `notebooks/CPCS433_Random_Forest_Final.ipynb` independently. Keep the original dataset files and shared protocol manifests in their documented locations.
- **Runtime:** The saved Random Forest run recorded 27.2 minutes for nested hyperparameter tuning and 5.7 minutes for final configuration selection (32.9 minutes combined); actual runtime depends on the environment. The full notebook includes additional stages.

## Experimental design

- Target: G3 scores mapped to Low (0–9), Medium (10–13), and High (14–20).
- Scenario A excludes G1/G2; B includes only G1; C includes both.
- The Portuguese experiments share a stratified 519/130 development/test split and fixed five-fold outer and inner validation assignments.
- Preprocessing is fitted inside training pipelines. Logistic Regression uses scaling and selected features; Random Forest retains all scenario-eligible predictors.
- Macro F1 is the primary selection metric. Final held-out scores are separate from development CV scores.

## Portuguese final held-out results (%)

| Scenario | LR Accuracy | LR Macro F1 | RF Accuracy | RF Macro F1 |
| --- | ---: | ---: | ---: | ---: |
| A | 62.3 | 48.7 | 56.9 | 52.4 |
| B | 76.2 | 72.5 | 79.2 | 77.7 |
| C | 80.8 | 78.3 | 83.1 | 80.9 |

## Cross-subject results (%)

The primary transfer experiment excludes Portuguese records whose UCI matching key appears in the Mathematics dataset. It trains on 275 Portuguese records and evaluates on 395 Mathematics records, using fixed configurations from the Portuguese experiments.

| Scenario | LR Accuracy | LR Macro F1 | RF Accuracy | RF Macro F1 |
| --- | ---: | ---: | ---: | ---: |
| A | 48.10 | 44.87 | 47.59 | 44.94 |
| B | 69.37 | 70.02 | 65.82 | 66.60 |
| C | 80.25 | 80.81 | 78.23 | 78.79 |

## Limitations

The Portuguese holdout is not external validation and the public dataset was previously explored. Some Logistic Regression development CV estimates are conditional on the baseline retention decision after inspecting outer-CV comparisons and on earlier feature selection. The held-out metrics are a one-time evaluation of the finalized workflow, not an independent estimate of all historical exploration. Low-class recall and the small holdout warrant caution. Cross-subject matching reduces possible student overlap but does not guarantee student independence. The models are research prototypes, not validated prospective early-warning systems.

## Dataset citation

P. Cortez, *Student Performance*, UCI Machine Learning Repository, 2008. https://doi.org/10.24432/C5TG7T

Dataset documentation and original source: https://archive.ics.uci.edu/dataset/320/student+performance
