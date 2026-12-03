# Final reproducibility and report review

[Issue #12](https://github.com/joromanii/HackEM-_-/issues/12) tracks the final review. This review compares the saved repository evidence with a fresh local run.

| Check | Status | Evidence |
|---|---|---|
| Audit, baseline, stacking and comparison execute end to end | Passed in the saved November 30 run | All steps exited successfully in its [summary](../results/reproduce/2026-11-30_184941/summary.md). |
| Saved reference metrics reproduce across environments | Mismatch observed | Both match checks passed in the [November 19 run](../results/reproduce/2026-11-19_160941/summary.md). Both reported `NO` in the November 30 run. |
| Published Table 4 accuracy reproduced | Unreproduced | The paper reports 0.94. The headline run records 0.864791 in the `test_all` row of [metrics.csv](../results/runs/2026-11-15_stacking_binary_seed42/metrics.csv). See the [comparison](../results/comparison/2026-11-15_table4/comparison.md). |
| Paper reference and claim | Checked in repository | The [method specification](PAPER_METHOD.md) and [report](REPORT.md) identify the same paper and Table 4 as the target. |
| Deviations approved | Unverified | The [decision log](DEVIATIONS.md) still calls for team approval of proposed choices in issue #5. |
| Evidence and limitations | Partially verified | The [report evidence index](REPORT.md#9-evidence-index) lists the matching November 19 run. The November 30 mismatch is additional evidence to discuss alongside it. |
| Contribution and rubric evidence | Pending | Cross-check each contributor's issue and PR evidence against the [README table](../README.md#individual-contribution-summary-table) and confirm the rubric against the course checklist. |

For the final sign-off, record a fresh checkout commit, environment, dataset checksums, all stage exit codes, both reference-match flags, and a link to the new run's summary. Preserve the measured results and record any unresolved mismatch in issue #12.

## Contribution evidence and readiness checklist

The README links to two merged PRs. [PR #35](https://github.com/joromanii/HackEM-_-/pull/35) is by `joromanii` and updates presentation materials. [PR #36](https://github.com/joromanii/HackEM-_-/pull/36) is by `Aponce0003` and updates report sections. The README also links to Aaron's [saved reproduction evidence commit](https://github.com/joromanii/HackEM-_-/commit/a1cb157). GitHub lists `elijahmart42` as assigned to issues [#4](https://github.com/joromanii/HackEM-_-/issues/4), [#5](https://github.com/joromanii/HackEM-_-/issues/5), [#12](https://github.com/joromanii/HackEM-_-/issues/12), and [#20](https://github.com/joromanii/HackEM-_-/issues/20). The README row still needs that confirmed username and links to any subsequently published work. Assignment establishes ownership of the issue, while commits and PRs establish what was delivered.

[User stories](USER_STORIES.md) map the final review to these readiness items.

| Readiness item | Evidence | Remaining check |
|---|---|---|
| 3: Same counts on a clean machine | This clean checkout matched all eight saved audit CSVs byte for byte. | A second team member should post their own matching counts in issue #4. |
| 6: Method runs end to end, one command | The saved reproduction summaries record the four pipeline stages and reference comparisons. | Report both match flags separately for each new run. |
| 9: Wiki runbook | The repository contains the [runbook](wiki/Runbook.md). | A teammate who did not author it should document their walkthrough in issue #20. |

## December 2 clean-checkout run

Ran `scripts/reproduce.py` from a clean checkout of `e96795c` on Linux x86-64 with Python 3.11.18 and the pinned requirements. Both dataset SHA-256 values matched the saved inventory. The audit, baseline, stacking and comparison stages each exited successfully. Both reference-match flags were `NO`, so the reproduction command reported `DID NOT MATCH`.

The full-test stacking accuracy was **0.865144**, measured in the new `test_all` row of `results/reproduce/2026-12-02_182604/stacking/metrics.csv`. The saved reference is **0.864791**, measured in the reference CSV linked above. The paper's **0.94** is reported in Table 4. The fresh run completed in **418.8 seconds**, measured in its `run_meta.json`. The cause of the differences remains unverified.

The baseline table, headline metrics, and headline confusion counts in report §6 matched their cited repository values at the report's displayed precision. The new run's `summary.md`, `run_meta.json`, and metrics files are saved in the local verification checkout under the timestamped directory above.
