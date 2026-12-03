# Presentation outline (Issue #21)

**Thursday 3 December 2026 · about 15 minutes.** Moved from Tuesday 1 December and lengthened from 10 minutes (both changes reported by joromanii on 2026-12-01). The assigned split is **Aponce0003: slides 1–5; elijahmart42: slides 6–10; joromanii: slides 11–15**. Each presenter states the **one number** they explain (readiness checklist item 15). This replaces the earlier proposed split.

## 15-minute version (2026-12-01; extends the 10-minute plan approved by Aponce0003 in PR #28; the team can still adjust)

**Slide deck:** https://claude.ai/artifact/7dUdrhCngi3MPRgj9UqVaK: 15 slides, no backups needed. It's private until the repo owner shares it from the deck's Share menu, and it exports to PowerPoint (.pptx) or PDF from Share › Export. **Speaker notes:** [`docs/SPEAKER_NOTES.md`](SPEAKER_NOTES.md).

**13:05 of talking** plus about 2:00 of buffer for the demo switch and hand-offs. Every number is from `docs/REPORT.md` or `docs/PAPER_METHOD.md` and its results files.

| # | Slide | Key number | Source | Time | Part |
|---|---|---|---|---:|---|
| 1 | Hook: the claim | 0.94 (`paper-reported`, Table 4) | `docs/PAPER_METHOD.md` | 0:40 | A |
| 2 | The test data | 175,341 / 82,332 rows; 10/10 classes match | `class_counts_vs_table1.csv` | 0:40 | A |
| 3 | Three detectives and a judge | 3 base models + 1 SVM | `scripts/models.py` | 0:40 | A |
| 4 | The paper's blueprint | 11 features; RF 100 trees, KNN k = 5, LR L2; SVM C = 1, RBF (`paper-reported`, §3.1, Table 3, Algorithm 1) | `docs/PAPER_METHOD.md` | 1:15 | A |
| 5 | Our build | seed 42; D1–D19 logged | `configs/run.toml`, `docs/DEVIATIONS.md` | 1:00 | A |
| 6 | Data checks | 67,601 duplicate copies; 0 test-only rows used for fitting (5,000-row sample check) | `duplicates.csv`, `results/checks/2026-11-19_no_leakage/` | 0:40 | B |
| 7 | Warm-up: simple models | 0.5506; RF alone 0.8675 | `results/runs/2026-11-15_baseline_binary_seed42/` | 0:40 | B |
| 8 | The plot twist | **0.8648** vs 0.94; recall 98.2% vs 93%; FAR 27.9% vs 5.2% | `results/comparison/2026-11-15_table4/` | 1:00 | B |
| 9 | Where the points go | FP 10,322 vs 1,635; FN 810 vs 2,797 | `counts.csv` | 0:45 | B |
| 10 | Suspects cleared | seeds 0.8647–0.8662; variants 0.864–0.865; 0.8603 without copies; CV 0.9619 vs 0.9285 | `seed_spread.csv`, `variants.csv`, `summary_vs_table5.csv` | 1:00 | B |
| 11 | Attack types | 0.7533 (10-class) | `results/runs/2026-11-15_stacking_multiclass_seed42/` | 0:40 | C |
| 12 | The clue: sttl = 254 | 87.4% of false alarms; 90% attacks in training (`derived`); 20% → 41% | `fp_by_sttl.csv`, `sttl_by_split_label.csv` | 1:00 | C |
| 13 | LIVE demo | same model, 0.8648; about 60% of normal sttl-254 records flagged | `results/runs/2026-12-01_live_model_seed42/`, `fp_by_sttl.csv` | 1:45 | C |
| 14 | Run it yourself | 147.6 s, one command | `results/reproduce/2026-11-19_160941/` | 0:35 | C |
| 15 | The verdict | 0.8648 vs 0.94 | `docs/REPORT.md` §7 | 0:45 | C |
| | | | | **13:05** | |

### Assigned presenters and key numbers (updated 2026-12-03)

| Part | Proposed presenter | Numbers to say out loud | Why this person |
|---|---|---|---|
| **A** (slides 1–5) | Aponce0003 | **0.94** (the claim) · **82,332** test rows · **11** features · **100** trees, **k = 5**, **C = 1** (Table 3) · **19** logged choices | assigned presenter for slides 1–5 |
| **B** (slides 6–10) | elijahmart42 | **0** test-only rows used for fitting (5,000-row check) · **0.8675** (RF alone) · **0.8648** vs 0.94 · **27.9%** vs 5.2% false alarms · **10,322** vs 1,635 · seeds **0.8647–0.8662** | assigned presenter for slides 6–10 |
| **C** (slides 11–15) | joromanii | **0.7533** (10-class) · **87.4%** · **20% → 41%** · live demo **0.8648** · **147.6 s** | assigned presenter for slides 11–15 |

Each presenter's **one key number** (readiness item 15): A **0.94**, B **0.8648**, C **87.4%**.

**Live demo:** start it before the talk (`.venv/bin/python scripts/live_demo.py`, then open http://127.0.0.1:8000). It runs offline on the presenting laptop, which needs the repo, `.venv`, the UNSW-NB15 files and the saved model from `scripts/train_and_save.py`. If it fails, play the offline recording: Aponce0003's video of the saved results (#22), plus a live-demo clip once recorded.

**Rules of thumb for the dry run:** read the key number aloud; if a part runs long, cut words, not slides 8–12 (the results section, readiness item 13); rehearse the demo switch at least once.

## Full outline (backup and Q&A)

The original 16-slide plan, kept so any slide can be pulled back in.

| # | Slide | Content | Key number | Source | Presenter |
|---|---|---|---|---|---|
| 1 | Title | Team, course (CIS 3370), paper title | — | — | |
| 2 | The claim | One sentence: stacking (RF, KNN, LR → SVM), 11 features, UNSW-NB15 test set, accuracy 0.94 | 0.94 (`paper-reported`, Table 4) | `docs/PAPER_METHOD.md` | |
| 3 | Why this paper | Public data, standard models, exact counts we could check; switched from the CIC-IDS2017 paper on 2026-11-13 | — | `docs/USER_STORIES.md` M1-7 | |
| 4 | The data | Official training/testing files; counts match Table 1 exactly; 68% attacks in training, 55% in testing | 175,341 / 82,332 rows | `results/unsw_audit/2026-11-15_audit/` | |
| 5 | Data quality | No missing values; many duplicates (67,601 in training); `service` "-" in about half the rows | 67,601 | `duplicates.csv`, `values_service.csv` | |
| 6 | Method | Pipeline diagram: 11 features → transform/scale/one-hot → RF, KNN, LR → 10-fold stacking → SVM | 10 folds | `scripts/models.py` | |
| 7 | Choices the paper left out | Proposed D-items, highlight D4 (transform), D14 (positive class), D15 (FAR) | 19 proposed choices | `docs/DEVIATIONS.md` | |
| 8 | Baseline | Majority class 0.5506; RF alone 0.8675 | 0.8675 | `results/runs/2026-11-15_baseline_binary_seed42/` | |
| 9 | Headline result | Paper / ours / difference table | 0.8648 vs 0.94 | `results/comparison/2026-11-15_table4/comparison.md` | |
| 10 | Confusion counts | We catch more attacks (FN 810 vs 2,797) but flag far more normal traffic (FP 10,322 vs 1,635) | FAR 27.9% vs 5.2% | `counts.csv` | |
| 11 | Is it random? Is it our preprocessing? | Seeds 0.8647–0.8662; three preprocessing variants 0.864–0.865 | SD 0.0006 | `seed_spread.csv`, `variants.csv` | |
| 12 | Is our model weaker? | 10-fold CV on training: ours 0.9619 vs paper 0.9285 (ours optimistic: duplicate rows) | 0.9619 | `results/runs/2026-11-15_cv_train_stacking_seed42/` | |
| 13 | Where the false alarms are: `sttl` shift | `sttl` = 254 is about 90% attacks in training (`derived`); its share of normal traffic doubles in testing (20% → 41%); 87% of false alarms are there. A concentration, not a tested cause | 87.4% | `fp_by_sttl.csv`, `sttl_by_split_label.csv` | |
| 14 | Multiclass | Same easy/hard classes as the paper's Table 6; 0.7533 accuracy | 0.7533 | `results/runs/2026-11-15_stacking_multiclass_seed42/` | |
| 15 | Limitations | UNSW-NB15 only; unstated settings are ours; paper's 0.94 (0.946 `derived` from its counts) not explained | — | `docs/REPORT.md` §7 | |
| 16 | Takeaways | What we learned about reproducing IDS papers | — | — | |

**Figures for the full outline:** [`results/figures/2026-11-19_figures/`](../results/figures/2026-11-19_figures/figures.md): slide 9 → fig1, slide 10 → fig2, slide 11 → fig5, slide 13 → fig3 and fig4, slide 14 → fig6.


## Dry run log (Issue #21)

Record every run-through. Readiness item 13 needs at least one inside the time limit (about 15:00) with the results section (slides 8–12) intact. Include the live demo in at least one timed run.

| Date | Duration | Within limit? | Results section intact? | Notes |
|---|---|---|---|---|
| | | | | |
