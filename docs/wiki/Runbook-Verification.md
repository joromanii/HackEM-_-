# Verify the UNSW-NB15 runbook

Use this companion to the [runbook](Runbook.md) from a fresh checkout. A teammate who did not write the runbook should follow its setup, download, audit, baseline and stacking steps without coaching. Record any step that needed clarification, even if you found the answer yourself.

## Before training

- Record the checkout with `git rev-parse HEAD`. Record your OS, CPU architecture, the Python version from `.venv/bin/python --version`, and the result of `.venv/bin/python -m pip check` after installing the pinned packages.
- Use the official UNSW download and compare the SHA-256 for each partition with the [saved audit inventory](../../results/unsw_audit/2026-11-15_audit/files.csv). Check `class_counts_vs_table1.csv` for matching class counts. Stop and record the discrepancy if a checksum or count differs.
- If the files are missing, verify their exact names and the `data_dir` setting in `configs/run.toml`. Keep the CSVs outside the repository. Record any local path override without sharing your home directory or credentials.

## Read the reproduction output

Run `.venv/bin/python scripts/reproduce.py` from the repository root. Record the terminal's final status and exit code. Open `summary.md` in the timestamped folder under `results/reproduce/`.

| What to verify | Where to look in your run folder |
|---|---|
| Audit, baseline, stacking and comparison each finished | Step exit codes in `summary.md` |
| Both models' outputs match the saved reference runs | Headline and baseline match lines in `summary.md` |
| The stacking model's scores on the full test set | The `test_all` row in `stacking/metrics.csv` |
| How the new scores compare with the paper | `comparison/comparison.md` |
| What ran, and with which inputs and versions | `run_meta.json` and `log.txt` |

Check both match lines explicitly. The script's final status and exit code use the headline match, while the baseline match is reported separately. See [the reproduction script](../../scripts/reproduce.py).

The [saved November 30 run](../../results/reproduce/2026-11-30_184941/summary.md) shows how to report a mismatch. All pipeline steps completed, and both reference checks reported `NO`. Preserve a new run's summary and metadata if it differs. Avoid changing the seed or model settings to make the results match.

## Report the independent walkthrough

Post this record in [issue #20](https://github.com/joromanii/HackEM-_-/issues/20) after following the runbook. Use “not run” for any skipped step.

- Reviewer, date and checkout commit:
- OS, CPU architecture, Python version and `pip check` result:
- Dataset checksums and class counts matched:
- Reproduction exit code and final status:
- Headline matched:
- Baseline matched:
- Run summary and metadata paths:
- Steps that needed clarification, what got you unstuck, and any questions you had to ask:
