# Response to feedback

Paper: *Spatial Clustering of EV Charging Stations to Identify Coverage Gaps in India* (P33, Arathi Sanjeev, 24020570009)
Project repository: https://github.com/Arathi-sanjeev06/EV_Charging_Clustering

For each point in your feedback (required revisions, minor revisions and the checklist), write what you changed and where. If you did not make a change, explain why.

## Required revisions

| # | Feedback point (short) | What I changed | Where (section / table / figure / file) |
|---|---|---|---|
| 1 | Make coverage-gap claims match the outputs | Removed the earlier claims about Chhattisgarh, Odisha and Madhya Pradesh. All state figures now come from the generated state table. The text states that nearest-station distance measures spacing between existing stations, not the distance a driver travels to a charger. Sections 6 and 7 and the Conclusion were rewritten from the actual results. | Table 3, Sections 6–7; `src/state_coverage_summary_final.py`, `outputs/state_coverage_summary_final.csv` |
| 2 | Fix numbers in Table 3; define or delete the Coverage Deficit Index and thresholds | Silhouette values now come from the code output (K-Means and Ward, K = 2–10, plus K-Means inertia). The undefined "Coverage Deficit Index" row and the unsupported thresholds ("< 30 km", "> 0.50") were deleted. The only threshold is 25 km, explained as an exploratory highway-spacing benchmark (Ministry of Power, 2022) and listed as a limitation. | Table 4, Figure 1, Section 6; `src/final_clustering_analysis.py`, `outputs/final_clustering_comparison.csv` |
| 3 | Use a geographically valid distance; say which metric is used where | Latitude and longitude are no longer standardised separately. Coordinates are mapped to a 3D unit sphere before K-Means and Ward clustering, and all distances in km use the Haversine formula (R = 6,371.0088 km). Section 4 states which is used where. With this representation the best silhouette is at K = 5 (K-Means 0.6507, Ward 0.6459), so the earlier K = 4 result does not hold and K = 5 is reported. | Section 4 (equations), Section 5, Table 4; `src/final_clustering_analysis.py` |
| 4 | Add a baseline and a stability check | Added a random-label baseline (30 permutations, mean silhouette −0.0437, sd 0.0191), a spatial null model (random points in the bounding box, 0.3866, sd 0.0074, against the observed 0.6507), K-Means stability over 20 seeds (mean ARI 1.0000) and 100 bootstrap resamples (silhouette 0.6514, sd 0.0071; ARI 0.9982, sd 0.0026). | Section 4.1; `src/final_clustering_analysis.py`, `src/robustness_checks.py`, `outputs/robustness_checks.csv`, `outputs/random_label_reference_k5.csv`, `outputs/final_clustering_stability_k5.csv` |
| 5 | Document cleaning; handle non-State labels (e.g. Chikhali); add cleaning script and an outlier rule | Described the raw file (1,547 rows, 7 columns) and each step: 205 exact duplicates, 6 missing coordinates and 2 coordinates outside 6–38 N / 68–98 E removed, 2 reversed latitude/longitude pairs swapped back, giving 1,334 records. 58 raw state labels were standardised to 30 (Table 2); non-State labels such as Limbdi were resolved and Chikhali is flagged for review. State labels were standardised for spelling only and not checked against coordinates; this is stated as a limitation. | Sections 2–3, Table 2, Section 7.1; `src/data_cleaning_revised.py`, `src/state_standardization_revised.py`, `data/excluded_invalid_coordinates.csv`, `outputs/state_labels_needing_review.csv` |
| 6 | Add the missing paper structure (abstract, Related Work, Methodology, Limitations, Declarations) | Added an abstract (222 words, with key numbers), a Related Work section (1.1), a Methodology section with the k-means, silhouette and Haversine equations and settings (random_state = 42, n_init = 20), a Limitations section (7.1) and Declarations (data availability, AI use). | Abstract, Section 1.1, Section 4, Section 7.1, Declarations |
| 7 | Say who the result is for; add cited facts for the SDG claims | Added an "Intended use" statement naming State nodal agencies and charging operators and the decision the map supports. The SDG 7 and SDG 11 claims are cited (NITI Aayog & GIZ, 2021). | Section 1 (Intended use paragraph) |

## Minor revisions

| # | Feedback point (short) | What I changed | Where |
|---|---|---|---|
| 8 | Remove the infographic summary table and the Domain/SDGs/Algorithm block | Both removed from the body. | Front matter / Section 1 |
| 9 | Fix leaked LaTeX in captions; number figures and tables consistently; refer to them by number | Captions are plain text. Figures 1–4 and Tables 1–6 are numbered in order and referred to by number in the text. | All captions |
| 10 | List cluster members or give a table of size and centroid | Added a table of cluster sizes and centroids. Per-station membership is saved in a file. | Table 5; `outputs/final_cluster_assignments_k5.csv` |
| 11 | Replace "visually proves" and "severely hinders" with measured statements | Replaced with measured, hedged statements (for example, the 25 km value is described as "an exploratory indicator"). | Sections 5–7 |
| 12 | Use consistent terms | Used "charging station", "coverage gap" and "nearest-station distance" throughout. | Whole paper |
| 13 | Add keywords | Keywords: EV charging infrastructure; spatial clustering; K-Means; Ward hierarchical clustering; Haversine distance; coverage gap|

## Integrity and reproducibility checklist

| # | Feedback point (short) | What I changed | Where |
|---|---|---|---|
| 14 | Remove every template placeholder | Removed the abstract placeholder and all bracketed placeholders|Generative AI (Claude, Anthropic) was used to review the draft against supervisor feedback, check numerical consistency between the report, code outputs and README, and revise the layout and wording of the text. All data analysis, code, results and conclusions were produced and verified by the author, who takes full responsibility for the content. | Removed the abstract placeholder and all bracketed placeholders, including the guideline year and the AI-use statement, which now names the tool used and what it was used for.|
| 15 | References: 15–30 with DOIs, at least 8 recent papers, cite the Kaggle dataset | Added 19 references, each with a DOI or official link: 10 recent papers (2022–2026) on EV charging siting, coverage and equity, 6 method references, and the NITI Aayog, Ministry of Power and Kaggle sources. All are cited in the text. The Kaggle dataset is cited with link, licence (CC0 1.0) and access date (28 November 2026). | Section 1.1, Section 4, References |
| 16 | Data: state licence and access date; keep raw data in the repository | Licence and access date are stated in Declarations. The raw file is `data/ev.csv`, and the cleaned file is `data/cleaned_ev_stations_revised.csv`. | Declarations; `data/` |
| 17 | Code: README with run steps, requirements.txt, one run from a fresh clone, every number produced by the code | The README lists the run steps and `requirements.txt` is included. `python src/run_all.py` regenerates all tables and figures. I re-ran the pipeline and checked every table and figure in the paper against the outputs. This found and fixed errors in Table 3 and in the Figure 4 colour scale. | `README.md`, `requirements.txt`, `src/run_all.py`, `outputs/` |
| 18 | AI-use statement | Added an AI-use statement in Declarations saying which tool was used and for what. | Declarations |
| 19 | Originality: similarity below 10% |The official college similarity check (Turnitin/DrillBit) is not yet done. I will run it and add the result in the next revision, and rewrite any passages above 10% | 

## Other changes

- Table 3 values for six states were corrected to match the code output, and the missing large states (Andhra Pradesh, Haryana, Punjab) were added; the caption and text now say 18 of 30 labels.
- The colour scale of Figure 4 was corrected: it previously showed 0–1 km instead of 0–708 km.
- Table 2's first category was renamed "Spelling matched (not checked against location)". A new limitation says about 10% of records carry a state label inconsistent with their coordinates, so state-wise results are indicative.
- Figures 2 and 3 now have clearer legends. The dendrogram now shows its cut height (1.13).
- Not done: I did not rewrite the paper in the LNCS LaTeX layout; it remains a Word document. 

## Reproducibility

Repository commit used for this version: Repository commit used for this version: 
0100b75|
Command that regenerates all results: `python src/run_all.py`
