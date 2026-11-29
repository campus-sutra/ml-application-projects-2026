# Response to feedback

Paper: *Detecting fake news in Indian online media* (P69, 24020570027).
Revision 1. Every number below is produced by `python -m src.run_experiments`
in the project repository.

| # | Feedback point (short) | What I changed | Where |
|---|---|---|---|
| 1 | Model chosen on the test set | Model selection now uses 5-fold stratified CV on the training portion only (grid search over F1); the test set is fitted and evaluated once, after selection | Section 5; `src/experiments.py`; Tables 3-4 |
| 2 | No baseline | Added a majority-class `DummyClassifier` to every table and to every protocol | Tables 3-5; `src/pipeline.py` |
| 3 | No CV, tuning or uncertainty | Added 5-fold CV with mean ± sd, grids for alpha (NB), C (LR, SVM) and k (k-NN), and a 2,000-resample bootstrap interval for the best test F1 | Section 5; Table 3-4; `results/*.json` |
| 4 | Shortcut tokens unexamined | Added per-class top-term analysis and a two-tier ablation (minimal: fact/check/fake/claim/...; broad: adds video/photo/viral/shared/old) | Section 6.3; Table 6; Fig. 7; `src/config.py` |
| 5 | Data checks | Duplicate audit (exact, normalised, label-conflicting), source/label table, date-format audit, statement-length distribution, encoding repair | Section 3; Tables 1-2; Figs. 1-2 |
| 6 | Prediction moment | Stated the user (news-desk fact-checker), the input (statement text only), the workflow point (triage before verification) and a measurable target (fake recall >= 0.85 at precision >= 0.90), then reported whether it is met | Section 7 |
| 7 | Error analysis | Confusion matrices for all four models, error rate and fake recall by category, and examples of fake statements predicted genuine | Section 6.4; Table 7; Figs. 5 and 8; `results/misclassified_fake_examples.csv` |
| 8 | Abstract too long | Abstract rewritten to 211 words with the key numbers | Abstract |
| 9 | Figures unnumbered / screenshots | All figures exported from code at 300 dpi, numbered and captioned, referenced in the text | `src/figures.py`; Figs. 1-8 |
| 10 | Equations as images; undefined symbols | All equations typeset in LaTeX, with N, df, O and E defined | Section 4, Eqs. 1-2 |
| 11 | Too few recent references | Bibliography expanded from 5 to 19 entries, all with DOIs verified against Crossref | References |
| 12 | Cite SDG facts | SDG 16 and SDG 4 are now tied to the UN 2030 Agenda resolution | Sections 1 and 7; ref. 19 |
| 13 | Inconsistent terminology | "fake"/"genuine" used throughout; class order (genuine, fake) fixed in every table and confusion matrix | All sections |
| 14 | Template placeholders | No placeholders remain; author, institute, links and licence are filled in | Whole document |
| 15 | 15-30 verified references | 19 references, each DOI resolved through the Crossref API; dataset cited with licence and access date | References; Section 3.1 |
| 16 | Dataset licence and access | Kaggle research-use terms stated, access date 26 Nov 2026, and a download script added because the data cannot be redistributed | Section 3.1; Declarations; `scripts/download_data.py` |
| 17 | Runs end to end from a fresh clone | Colab upload cell removed; data path resolved from `IFND_PATH` or `data/IFND.csv`; README, requirements and one entry point added | `README.md`; `requirements.txt`; `src/run_experiments.py` |
| 18 | Honest AI-use statement | Names the tools and the tasks, and states that the author verified every number | Declarations |
| 19 | Similarity below 10% | Not yet measured with the institutional Turnitin/DrillBit account; no score is claimed here | -- |
| 20 | Conference template | Article re-typeset in the course's Springer LNCS layout with editable tables and exported figures | `paper/main.tex` |

## Other changes

- The title no longer says "with Naive Bayes". The study compares five
  classifiers and naive Bayes is neither the best model nor the focus; keeping
  the old title would misdescribe the results. Naive Bayes remains in the
  comparison as the probabilistic baseline.
- The original study reports F1 = 0.9481 for the linear SVM; S0, which keeps
  its design (raw rows, random 80:20 split, default hyper-parameters) but
  repairs the text encoding, gives F1 = 0.9165. The gap is itself a leakage
  result: mojibake appears in 8.22% of fake statements against 0.21% of genuine
  ones, so the corrupted bytes were acting as a label cue. This is reported in
  Sections 3.2 and 6.2 rather than hidden.
- A temporal split was attempted and abandoned: 97.8% of fake statements carry
  a date format without a year, against 0.03% of genuine ones, so the date
  column is confounded with the label. This is reported as a negative result
  rather than silently dropped.

## Reproducibility

- Repository commit used for this version: `TBD-after-push`
- Command that regenerates all results: `python -m src.run_experiments`
- Environment: Python 3.12.1, scikit-learn 1.9.0, pandas 2.3.2, NumPy 2.1.2
- Runtime: about 20 minutes on two CPU cores
- Data: `IFND.csv` from Kaggle (not included); `scripts/download_data.py` or
  `IFND_PATH` locates it
