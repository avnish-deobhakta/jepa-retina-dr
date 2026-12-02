# IJ 19: confirmation on the EyePACS Kaggle test set (design and claims, written before any image is scored)

Date: 2026-11-29, 23:00 New York time. Status: claims fixed here first; notebook built after this doc.

## Purpose

Every headline number so far is on five external sets (DeepDRiD, IDRiD, SUSTech, Messidor-2, APTOS) that were never trained on but have been looked at many times during this project. This run scores the existing models once on data no model and no decision in this project has seen, with the comparisons fixed in advance. Agreed stopping rule: after this, write up; no further experiments unless a clause of the claim is contradicted.

## Data

EyePACS Kaggle 2015 test set: 53,576 images, grades from `retinopathy_solution.csv` (public and private leaderboard rows pooled).
- Images: `MyDrive/stochastic_orthogonality/data/dr_ensemble_v2/07_kaggle_test_images/eyepacs_kaggletest_batch*_v2.zip`
- Grades: `MyDrive/stochastic_orthogonality/data/eyepacs/raw/retinopathy_solution.csv`

Status of this set, stated plainly:
- Never used in the JEPA project: not for adaptation, probes, fine-tuning, model or learning-rate selection, or any look at results.
- It sits in the folder of an earlier project of Avnish's (`dr_ensemble_v2`, September 2026), so it is not untouched by him in general. None of the models compared here came from that project.
- Same screening programme as the label source (EyePACS). It confirms the comparisons on unseen patients; it does not test generalisation to new populations. That evidence remains the five external sets.
- The copies on Drive are a processed "v2" version whose preprocessing has not been inspected. The notebook compares their geometry with the pool images before scoring and stops if they differ (see Gate).

Patient unit: the number before `_left` / `_right` in the image name. All intervals resample patients.

## Part A: frozen probes (IJ 19, built now)

Protocol identical to IJ 16a / 17m / 18: frozen encoder, logistic probe on graded EyePACS pool images, the same label draws (50 to 33,302; 10 draws up to 3,000, 5 at 10,000, 1 at all), features standardised with pool statistics, penalty chosen inside the labelled draw. Probes are refitted (their weights were not saved); the fitting code and seeds are unchanged. Score: AUROC on the Kaggle test set. Tasks: referable (grade 2 or more) and mild vs none. Joint bootstrap over label draws and test patients, 200 resamples. Verdicts as before: BEATS (interval above 0), MATCHES (lower bound above -0.01), WORSE (interval below 0), otherwise INCONCLUSIVE.

Encoders: ours ViT-S run 0 and run 1, ours ViT-B, plain DINOv2 ViT-S / ViT-B / ViT-L (448), RETFound-DINOv2 (448 and 224), RETFound-Green published (392, authors' features), RETFound-Green objective on our images (392, authors' features). Not included: pixel control, RETFound-MAE, RFM (supplement material).

Comparisons fixed in advance, each at 100, 300, 1,000 and all labels, both tasks:

| # | Comparison | Role |
|---|---|---|
| 1 | ours ViT-S (mean of two runs) minus plain ViT-S | PRIMARY |
| 2 | ours ViT-B minus plain ViT-B | PRIMARY |
| 3 | ours ViT-S minus RETFound-Green (published) | secondary |
| 4 | ours ViT-S minus RETFound-Green objective on our images | secondary |
| 5 | ours ViT-S minus RETFound-DINOv2 at 448 | secondary |
| 6 | ours ViT-S minus RETFound-DINOv2 at 224 | secondary |
| 7 | ours ViT-S minus plain ViT-L | secondary |
| 8 | ours ViT-B minus plain ViT-L | secondary |
| 9 | ours ViT-B minus RETFound-DINOv2 at 448 | secondary |

What counts as confirmed (frozen clause "beats its own backbone at few labels"): comparisons 1 and 2 on referable are BEATS at 100, 300 and 1,000 labels (6 cells), with at most one of the six MATCHES and none WORSE or INCONCLUSIVE.

What counts as contradicted: any primary referable cell WORSE, or two or more of the six primary referable cells not BEATS.

Mild vs none is reported with the same table but is not part of the pass/fail rule: it was the noisier task throughout (inconclusive at 100 labels on the external sets).

Secondary comparisons are reported as they fall. The paper's wording for each comparator follows this run where it disagrees with the external-set result.

Prediction (Claude, recorded before the run): primaries confirmed on referable, with smaller margins than on the external sets (roughly half), because the test images come from the label source and plain DINOv2 has less distribution shift to overcome. Against RETFound-DINOv2 at 224 at 50 to 100 labels I expect no separation, as on the external sets. I was wrong about IJ 18 (predicted the gap would shrink; it did not).

## Gates before any score is computed

1. Grades file found and at least 90% of its rows matched to an image; otherwise stop.
2. Geometry: a sample of Kaggle test images and of pool images are both decoded to 512 px; if the dark-border fraction differs by more than 0.06, stop and show a montage. A mismatch in cropping would change every encoder's features and make the comparison uninterpretable.
3. Parity: each encoder is run on Modal over 256 pool images whose features are already on Drive; if the new features do not match the stored ones (median cosine below 0.995), that encoder is dropped and reported, and nothing is scored with it.

## Part B: fine-tuned, few labels (IJ 19b, to be built after Part A is read)

The fine-tuned models' weights were not saved (only their predictions), so this part retrains them with the identical recipe, seeds and label draws, and predicts on the Kaggle test set. Fixed now:
- Models and learning rates as selected earlier on EyePACS validation: ours ViT-S and ours ViT-B at 2e-5; plain ViT-S, plain ViT-B, plain ViT-L and RETFound-DINOv2 (448) each at the rate validation chose for that label count in IJ 16m / 16c / 16d.
- 100, 313 and 1,002 labels, 5 draws each: 90 runs.
- PRIMARY: ours ViT-S minus plain ViT-S, and ours ViT-B minus plain ViT-B, referable. Confirmed if at least 5 of the 6 cells are BEATS and none is WORSE.
- Secondary: each of ours minus plain ViT-L and minus RETFound-DINOv2 (448).
- A check that retraining reproduces the earlier runs: each retrained model's external-set score must be within 0.01 of the stored run's.

## Not done, by the stopping rule

No new external dataset, no new models, no hyperparameter changes. If Part A or Part B contradicts a clause, the claim is narrowed to what was confirmed and the paper says so.
