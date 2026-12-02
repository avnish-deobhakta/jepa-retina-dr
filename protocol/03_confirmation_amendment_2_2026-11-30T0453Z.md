# IJ 19 amendment 2: the Kaggle test copies are squeezed, not just bordered (written before any image is scored)

Date: 2026-11-29, about 23:55 New York time. Amends `ijepa-19-confirmation-design.md` and amendment 1. No score of any kind existed when this was written.

## What happened

IJ 19 v0.2 was run and stopped again at the framing gate, before unpacking or scoring. Its table (96 Kaggle test copies against 96 pool images):

| | dark share (median) | width spanned | height spanned | share cut off top and bottom |
|---|---|---|---|---|
| pool images | 0.235 | 1.000 | 0.930 | 0.469 |
| Kaggle test, as stored | 0.387 | 0.786 | 0.979 | 0.042 |
| crop to the retina, pad to a square | 0.369 | 0.786 | 1.000 | 0.000 |
| crop to the retina, stretch to a square | 0.193 | 1.000 | 1.000 | 0.000 |

None of the four framings in amendment 1 matches the pool (closest missed on dark share by 0.042 and on height by 0.07).

## Cause, from the source

The test copies were made by the notebook `15c_acquire_kaggle_test_set.ipynb` (project `dr_ensemble_v2`, 23 Sept 2026). Its preprocessing is `Image.open(fp).convert('RGB').resize((512, 512), Image.LANCZOS)`: the whole camera frame, which is wider than tall, is squeezed into a square. The retina, a circle in the frame, becomes a narrow ellipse (it spans 79% of the width and 98% of the height). The pool images (SynthForge shards `real_eyepacs_NNN.zip`) are cropped to the retina without squeezing: the retina spans the full width, and 47% of images are cut off top and bottom, as in the original frames.

Other facts from that notebook worth recording:
- Images came from the Kaggle API (`test.zip.001` to `.007`, 53.3 GB); grades from Kaggle discussion 16149. Usage split: 42,670 private, 10,906 public.
- It ran no model and evaluated nothing ("Preparation only").
- Its perceptual-hash check found 2,243 test images whose 64-bit hash equals that of some training image. The printed examples show one test image matching four unrelated training images, so these are hash collisions between similar-looking fundus photographs, not shown duplicates. Kaggle documents train and test as different patients. Our own name check found no shared names. To be stated as a limitation: reuse of an image across train and test cannot be excluded by hashing alone.

## Change

IJ 19 v0.3 undoes the squeeze before framing.

1. For each stored copy, the height-to-width ratio of the original camera frame is read from the outline of the retina: in each row the half-width of the retina is measured; for a circle squeezed horizontally, half-width squared is a quadratic in the row position whose curvature gives the ratio. The estimate is snapped to 2/3, 3/4 or 1 when within 0.07 of one of them. If the outline cannot be read (too little curvature visible, or an implausible value), the median ratio of the sample is used.
2. The copy is resized to that ratio (width kept), then cropped to the retina and padded to a square, then resized to 512. This is what the pool images look like.
3. This framing is added to the candidates of amendment 1 (six in all). Selection remains by geometry only, against 96 pool images.
4. Gate: dark share, width and height spanned each within 0.04 of the pool's, and the share cut off top and bottom within 0.15.

Checked on synthetic frames (3:2, 4:3 and square, centred and off-centre, complete and cut-off retinas): the ratio was recovered to within 0.02 in every case and the re-framed image matched a direct crop of the original to a mean pixel difference under 2 grey levels.

Unchanged: encoders, probes, label draws, comparisons, pass rule.

## Limits to state in the paper

- The original aspect ratio is estimated per image, not known.
- The retina spans about 402 of 512 stored pixels across, so re-framed test images hold about 79% of a pool image's detail across (about 90% of what a 448-pixel model reads). Paired comparisons are unaffected in fairness; absolute scores may be slightly lower, mild vs none most likely.
- The pool's own recipe is inferred from its geometry, not read from its code.

## If the gate fails again

Stop adjusting the stored copies. Re-acquire the original Kaggle test images (the 15c notebook shows how, with the existing `KAGGLE_API_TOKEN` Colab secret) and frame them directly, which removes both the squeeze and the detail loss.
