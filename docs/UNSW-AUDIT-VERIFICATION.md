# UNSW-NB15 access and audit verification

[Issue #4](https://github.com/joromanii/HackEM-_-/issues/4) tracks the audit. The [deviation log, D1](DEVIATIONS.md#data-and-features) records the team's original download on 2026-11-15 from the [official UNSW-NB15 page](https://research.unsw.edu.au/projects/unsw-nb15-dataset). Use the training and testing partitions linked there. The [saved file inventory](../results/unsw_audit/2026-11-15_audit/files.csv) records the exact filenames, SHA-256 checksums and dimensions.

| Dataset question | Answer and evidence |
|---|---|
| What does a row represent? | A labeled network traffic record. |
| Where does the data come from? | The UNSW-NB15 research dataset, distributed by UNSW. Use the published training and testing partitions. |
| What is the outcome? | The audit checks the binary normal/attack label and the attack category used in the paper's class inventory. |
| What inputs does the model use? | The named feature set in [the method specification](PAPER_METHOD.md) and [run config](../configs/run.toml). The [feature summary](../results/unsw_audit/2026-11-15_audit/feature_summary.csv) records their coverage. |

Class balance below is measured in [binary_balance.csv](../results/unsw_audit/2026-11-15_audit/binary_balance.csv). The audit also saves [missing values](../results/unsw_audit/2026-11-15_audit/missing_values.csv), [duplicate counts](../results/unsw_audit/2026-11-15_audit/duplicates.csv), and [class counts compared with Table 1](../results/unsw_audit/2026-11-15_audit/class_counts_vs_table1.csv).

| Partition | Normal | Attack | Total |
|---|---:|---:|---:|
| Training | 56,000 | 119,341 | 175,341 |
| Testing | 37,000 | 45,332 | 82,332 |

From a fresh checkout, follow the [runbook](wiki/Runbook.md) through the dataset audit. Use a new output folder if repeating the audit on the same day. Compare each partition's checksum and dimensions against the saved inventory and each class against Table 1. Stop before training if a count or checksum differs. Post your checkout commit, source URL, download date, the two checksums, and the audit result in issue #4. Keep raw files outside the repo.

The saved audit provides the reference counts. A second member's independent confirmation and the exact course wording of the four dataset questions remain pending.

## December 2 clean-checkout audit

A clean checkout of `e96795c` reran `scripts/audit_unsw.py` using files downloaded from the [public mirror](https://github.com/jamshaid120/UNSW_NB15-Complete-dataset). The mirror's filenames are swapped relative to the runbook. The two files were assigned to their official filenames by matching each complete SHA-256 against the saved inventory before running the audit. The new inventory, class counts, class balance, column list, duplicate counts, feature summary, missing-value counts and service values each matched the corresponding reference CSV byte for byte. This was an automated checkout verification. The second-member confirmation is still pending.
