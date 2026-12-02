# IJ 21: re-analysis of saved scores in response to internal review round 1 (design, written before the run)

Date: 2026-11-30, about 16:40 New York time. No new training, no new probes, no new images scored. Only scores already saved by IJ 16a (`eval_v7_label_efficiency/scores__*.npz`), IJ 19 (`eval_v10_confirmation/scores/`) and IJ 19b (`ft_v2_confirmation/`) are read. The original analyses (200 resamples, verdicts as printed) stay the primary record; everything here is labelled a re-analysis or a sensitivity check.

Review: `JEPA_DR_Review_1.md` (uploaded 30 Nov). Items addressed by computation here: 2 (label-saving contrast), 5 (interval stability, verdict wording), 6 (where the external effect comes from, Messidor-2 unit of resampling). Item 4 (overlap) needs no computation: see below.

## Fixed before running

Resampling: 5,000 paired resamples; test patients resampled with replacement within each test set (weights on images), label draws resampled jointly as in the original code; ties in scores handled exactly (the fine-tuned probabilities were stored at half precision). Seed 2026. Percentile 95% intervals, reported to four decimals. For each difference both readings are printed: direction (interval excludes 0 or not) and non-inferiority against 0.01 (lower bound above -0.01 or not).

A. Confirmation set, frozen (Kaggle test, 53,576 images):
1. The six primary cells again, plus "all" labels, both tasks, both sizes.
2. Cross-budget contrasts (referable): adapted ViT-S (mean of two runs) at 300, 1,000 and 3,000 labels minus plain ViT-S with all 33,302 labels; the same for ViT-B. The few-label draws are resampled; the all-label fit is the single available reference fit, so results are conditional on these checkpoints and that fit. The 1,000-label point was picked after seeing the curve, so this is descriptive.

B. Confirmation set, fine-tuned (IJ 19b predictions): the six primary cells again, both tasks. Sensitivity: ViT-B at 1,002 labels without draw 2 (the draw whose plain ViT-B repeat missed the reproduction tolerance).

C. External sets, frozen (IJ 16a scores):
1. Cross-budget: adapted ViT-S (mean of two runs) at 100, 300 and 1,000 minus plain ViT-S with all labels, five-set mean.
2. Adapted ViT-S minus plain ViT-S per dataset at 100, 300, 1,000 and all, with intervals; and the five-set mean without Messidor-2.
3. Per-dataset AUROC with all labels under the final probe settings for every encoder with saved scores (replaces Table S3).
4. Messidor-2 resampled by examination instead of by image, if the pairing file on Drive (`Messidor-2/messidor-2.csv`) can be read as pairs of image names; otherwise reported as not done.

## Not done here, and why

- Overlap exclusion analysis: not needed. `dr_ensemble_v2` has a definitive check dated 23 Sept 2026 (`duplicate_check_definitive_v2.json`) that supersedes the 64-bit hash result: SHA-256 over decoded pixels found 0 images shared between the Kaggle training set (35,126) and test set (53,576), and a 256-bit perceptual hash found 0 cross matches; the 2,243 matches of the 64-bit hash were collisions (34,183 unique 64-bit hashes among 35,126 training images). Remaining limit: the same patient photographed on another date cannot be detected; DDR and BRSET were not part of that check.
- Grouped-eye penalty selection, re-adapting ViT-S on the 42,065-image subset, original-frame comparison: would need new probe fits or new training; left as stated limitations.

## Reading rule

No claim is added on the strength of this notebook. If a primary interval at 5,000 resamples no longer excludes zero, the manuscript says so. The label-saving sentence will quote the cross-budget interval and keep the word "descriptive".

Prediction (Claude, recorded): all 12 primary cells keep intervals above zero; the cross-budget contrast on the confirmation set at 1,000 labels is positive with an interval above zero for the two-run mean (+0.010 observed); on the external sets at 300 labels positive but the interval may reach zero, because a few-label draw spread of about 0.01 is of the same size as the difference.
