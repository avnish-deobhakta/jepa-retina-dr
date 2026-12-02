# IJ 19 amendment 1: framing of the Kaggle test copies (written before any image is scored)

Date: 2026-11-29, about 23:20 New York time. Amends `ijepa-19-confirmation-design.md`. No score of any kind existed when this was written.

## What happened

IJ 19 v0.1 was run. It matched all 53,576 graded images (26,788 patients; referable 19.2%; grades 0: 39,533, 1: 3,762, 2: 7,861, 3: 1,214, 4: 1,206; no names shared with images used earlier). It then stopped at gate 2, before unpacking or scoring anything:

- Stored Kaggle test copies: 512 x 512, dark-border share 0.418, mean brightness 52.5.
- Pool images: dark-border share 0.257, mean brightness 75.7.

So the "v2" copies of the Kaggle test set (made in the September `dr_ensemble_v2` project) keep a wider black border than the pool images (made in the SynthForge project). Scoring them as stored would put the retina at a smaller scale than anything the probes were fitted on, for every encoder.

## Change

IJ 19 v0.2 re-frames the Kaggle test images before use. Four candidate framings are computed on a sample of 96 images: as stored; cropped to the retina and padded to a square; cropped and stretched to a square; cropped and squared on the retina's height. "Retina" is the bounding box of pixels whose brightest channel is at least 12, ignoring rows and columns with under 2% such pixels.

Selection is by geometry only: for each candidate, six numbers (median and quartiles of dark share, median width and height the retina spans, share of images cut off top and bottom) are compared with the same six numbers for 96 pool images; the candidate with the smallest total absolute difference is used. No model output is involved in the choice.

Gate 2 becomes: after the chosen re-framing, the median dark share, width spanned and height spanned must each be within 0.04 of the pool's; otherwise stop.

Everything else in the design is unchanged: encoders, probes, label draws, comparisons, pass rule.

## Consequences to state in the paper

- The stored copies are 512 px including the border, so the retina spans fewer pixels than in a pool image; re-framing upsamples it. The test images therefore carry less detail than pool images (the notebook prints the percentage). All encoders are scored on identical images, so paired comparisons hold; absolute AUROC may be lower than on full-detail copies, and encoders that rely more on fine detail could be affected more. This is a limitation of the confirmation, to be reported with the percentage.
- If the re-framing gate fails, the confirmation needs the original Kaggle test images (not currently on Drive) processed with the pool's recipe.
- Prediction unchanged (primaries confirmed with roughly half the external-set margin), with added uncertainty from the detail loss, most likely on mild vs none.
