# Training-data fitting review

[Issue #5](https://github.com/joromanii/HackEM-_-/issues/5) tracks approval of preprocessing and stacking choices. Use the [method specification](PAPER_METHOD.md), [deviation log](DEVIATIONS.md) and [run configuration](../configs/run.toml) together to review each choice. The log labels the choices Proposed. An approval record should name the approved decision IDs, link the team's agreement, and give its date.

| Code path | Fitting boundary |
|---|---|
| Baseline | [run_models.py](../scripts/run_models.py) fits each pipeline with the training features and labels. It then calls prediction and scoring on the test features. |
| Stacking | [models.py](../scripts/models.py) places the preprocessor before the stacking classifier. It fits on the full training partition before the internal folds run. As recorded in deviation D12, that shares the preprocessing fit across the stacking folds. |
| Training CV | [cv_train.py](../scripts/cv_train.py) reads the training partition. The saved leakage check used source inspection for this path. |

The [saved leakage check](../results/checks/2026-11-19_no_leakage/checks.csv) found no test-only rows in the top-level fits it observed, measured on a sample. The check uses feature hashes, so a test record with the same features as a training record is indistinguishable. Its deliberate test-fit control flagged test-only rows, and it does not trace individual rows through inner NumPy fits. The scope of the check is the held-out test partition. Approval of the shared preprocessing fit across internal folds still belongs in issue #5.

To repeat the check after preparing the dataset and environment in the [runbook](wiki/Runbook.md), run `.venv/bin/python scripts/check_no_leakage.py` and review the new `checks.csv` and `run_meta.json` under `results/checks/`.

The December 2 clean checkout of `e96795c` reran `check_no_leakage.py` on the checksum-matched dataset. All recorded checks passed. The new `checks.csv` was byte-for-byte identical to the saved check above. This rerun verifies the same sampled scope and does not establish team agreement on D12.
