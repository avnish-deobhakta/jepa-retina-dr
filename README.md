# Five hours of self-supervised adaptation let a small DINOv2 do with 1,000 graded fundus photos what it used to need 33,302 for

**Can a clinical group with one graphics card and a folder of unlabelled retinal photos build a diabetic retinopathy detector that needs far fewer graded images?**

<img src="assets/badges/confirmation_images.svg" alt="53,576 confirmation images"> <img src="assets/badges/primary.svg" alt="12 of 12 primary comparisons won"> <img src="assets/badges/unlabelled.svg" alt="53,463 unlabelled images"> <img src="assets/badges/adaptation.svg" alt="About 5 hours on one L4"> <img src="assets/badges/predeclared.svg" alt="Confirmation rule written before scoring">

<img src="assets/badges/images.svg" alt="No images redistributed"> <img src="assets/badges/brset.svg" alt="BRSET rows blanked"> <img src="assets/badges/notebooks.svg" alt="47 Colab notebooks"> <img src="assets/badges/license.svg" alt="Apache 2.0">

Avnish Deobhakta · Richard Rosen · Jonathan Chang · Sujai Jaipalli · Nicholas Riina · David Drucker · Gareth Lema · Tak Yee Tania Tai · Alon Harris · James C. Tsai

*New York Eye and Ear Infirmary of Mount Sinai · Icahn School of Medicine at Mount Sinai · University of Wisconsin School of Medicine and Public Health*

---

## In one paragraph

Retinal foundation models are pre-trained on hundreds of thousands to millions of images for weeks on large clusters. We asked whether something far cheaper captures their main advantage, which is needing fewer graded images. We took **DINOv2**, a general vision model trained on natural photos, and continued training it for **about 5 hours on one NVIDIA L4** with the **I-JEPA** objective on **53,463 unlabelled fundus photographs**. No grades were used for the adaptation itself. We then wrote down, before scoring, which models would be compared, which comparisons counted and what result would count as success, and tested once on the **EyePACS Kaggle test set (53,576 images)**. **The adapted models beat their own unadapted backbones in all 12 primary comparisons**, at two model sizes, with frozen and fully fine-tuned encoders, and every 95% interval was above zero. The adapted ViT-S with 1,000 graded images reached what its backbone reached with all 33,302. **The benefit narrows when labels are plentiful**: with all labels and full fine-tuning, adapted and unadapted models are on par.

## Headline results

Confirmation cohort, referable diabetic retinopathy (grade 2 or worse), difference in AUROC between each adapted model and its own unadapted backbone given the same graded images (95% interval).

| Encoder | Model | 100 labels | 300 labels | 1,000 labels |
|---|---|:---:|:---:|:---:|
| Frozen (linear probe) | ViT-S/14 | **+0.068** (0.049 to 0.084) | **+0.077** (0.063 to 0.090) | **+0.063** (0.058 to 0.070) |
| Frozen (linear probe) | ViT-B/14 | **+0.079** (0.054 to 0.099) | **+0.072** (0.062 to 0.083) | **+0.071** (0.064 to 0.079) |
| Fully fine-tuned | ViT-S/14 | **+0.058** (0.043 to 0.076) | **+0.054** (0.041 to 0.065) | **+0.039** (0.035 to 0.042) |
| Fully fine-tuned | ViT-B/14 | **+0.066** (0.055 to 0.078) | **+0.058** (0.052 to 0.066) | **+0.039** (0.033 to 0.044) |

Fine-tuned budgets were 100, 313 and 1,002 labels for weight updates, plus a shared set of 2,000 graded validation images used only to choose the learning rate.

**12 of 12 primary comparisons won.** The pass rule needed all of them.

## The cheap model next to the expensive ones

| | This work | RETFound-DINOv2 |
|---|---|---|
| Starting model | DINOv2 ViT-S/14 (22M parameters) | ViT-L/14 (304M parameters, **14 times larger**) |
| Retinal images for pre-training | 53,463 | 904,170 |
| Compute | **about 5 hours on one L4** | 4 A100s for about 16 days |
| Frozen, all labels, confirmation AUROC | 0.920 (ViT-S), 0.936 (ViT-B) | 0.918 (at 224 px) |

With 1,000 graded images the frozen adapted ViT-S reached **0.889**, against **0.879** for the unadapted ViT-S with all 33,302 (paired difference +0.010, 0.005 to 0.015). That 1,000-label point was picked after seeing the curve, so we report it as descriptive, not confirmatory.

![Frozen label-efficiency curves on the confirmation set](assets/figures/figure2_frozen_confirmation.png)

## Where the benefit stops

- **Frozen encoders:** the adapted models stay ahead with all 33,302 labels (+0.041 for ViT-S, +0.046 for ViT-B on the confirmation set).
- **Full fine-tuning with all labels:** on par. Every difference on referable disease was within 0.004 AUROC.
- **Plain reading:** the adaptation pays most where graded images are scarce, which is the situation of a screening programme starting with a new camera or a new population.

![Fine-tuned few-label results on the confirmation set](assets/figures/figure3_finetuned_confirmation.png)

## What the model sees

![Where the best single internal feature responds for each lesion type, before and after adaptation](assets/figures/figure4_lesion_units.png)

One IDRiD photograph per lesion type, with the graders' lesion masks outlined in white. Each colour map shows where the single internal feature that best marks that lesion responds, in plain DINOv2, after I-JEPA adaptation, and in the pixel-target control. AP is that feature's average precision in that image. After adaptation the feature lands on hard exudates, soft exudates and haemorrhages much more cleanly; microaneurysms barely change, which matches the weaker results for mild disease. Features were chosen on DDR images, and each photograph was picked by a fixed rule (the median image) before any was viewed.

Across all images the best single feature reached a mean average precision of 0.41 and 0.40 after adaptation against 0.30 before (IDRiD), and 0.32 against 0.23 on held-out DDR images. This analysis was added after the main experiments and is reported as such (manuscript Supplement S21; notebooks in `notebooks/sparse_features/`).

*IDRiD images: Porwal et al., Data 2018, reproduced under CC BY 4.0.*

## What the models learn from

![What each model predicts during self-supervised training](assets/figures/figure1_model_schematic.png)

I-JEPA hides blocks of an image and asks the model to predict a compact description of the hidden parts, not their pixels. RETFound, by contrast, redraws the missing pixels. Predicting descriptions is meant to steer learning toward structure (vessels, lesions, the optic disc) and away from texture and noise.

## How the study was run

1. **Adapt.** Continue training DINOv2 ViT-S/14 and ViT-B/14 with I-JEPA at 448 pixels on 53,463 unlabelled images (EyePACS Kaggle 2015 training set, BRSET 1.0.2, DDR). Recipe and stopping epoch fixed before the run.
2. **Develop.** Compare each adapted model with its backbone and with published retinal models on five external datasets (APTOS 2019, DeepDRiD, IDRiD, SUSTech-SYSU, Messidor-2). Each experiment had a design document written before it ran.
3. **Confirm.** Write down the models, the 12 primary comparisons and the pass rule. Then score the EyePACS Kaggle test set once.

Labels came only from the 33,302 EyePACS training images. No external dataset contributed a training label.

## What is here

| Folder | Contents |
|---|---|
| `notebooks/` | The 42 Colab notebooks of the main study as run (adaptation, evaluation, confirmation, re-analysis and checks), and in `notebooks/sparse_features/` the 5 notebooks of the lesion-level analysis. Text output is kept; pictures are removed. Each states its runtime and hardware in its first cell |
| `results/` | Per-image model scores and predictions, summary tables, and the index files that fix the order of images; `results/sparse_features/` holds the lesion-level results and figures, including every eligible IDRiD image in the layout of the figure above |
| `protocol/` | The confirmation design and its two amendments as written before scoring, the re-analysis specification, the run-level reproduction table, the ordered image lists, and the map from every table and figure to its notebook |
| `assets/` | Figures and badges for this page |

## Find any number in the paper

Open `protocol/06_results_to_notebooks.md`. It maps every table and figure to the notebook that produced it and the folder in `results/` that holds its scores.

| Item in the paper | Notebook | Results folder |
|---|---|---|
| Table 1 (frozen, external datasets) | `IJ_16a_label_efficiency_frozen` | `eval_v7_label_efficiency` |
| Table 2 (fine-tuned few labels, external) | `IJ_16m`, `IJ_16c`, `IJ_16d` | `ft_v1` |
| Tables 3 and 4, Figure 2 (frozen confirmation) | `IJ_19_confirmation_kaggle_test_frozen` | `eval_v10_confirmation` |
| Table 5, Figure 3 (fine-tuned confirmation) | `IJ_19b_confirmation_kaggle_test_finetuned` | `ft_v2_confirmation` |
| All-label ViT-B fine-tuning | `IJ_20_vitb_all_labels` | `ft_v3_vitb_all_labels` |
| 5,000-resample intervals, reviewer re-analyses | `IJ_21_reanalysis_review_round1` | `eval_v11_reanalysis` |
| Score-order check | `IJ_22_score_order_check` | `eval_v11_reanalysis` |
| Figure 4, Supplement S21 (lesion-level analysis) | `SA_01`, `SA_01b`, `SA_02` | `sparse_features/` |

The confirmation image list is `protocol/08_manifest_confirmation_set.csv`: each image's position, file stem, patient group and grade.

## What is not here, and why

- **Images.** Every dataset is available from its provider under its own terms. We do not redistribute images.
- **BRSET rows.** BRSET is credentialed data on PhysioNet. Scores, grades and names at BRSET positions are blanked (NaN, -1 or empty), and lines naming BRSET images are removed. No BRSET row enters any external result in the paper.
- **Prepared lesion images, sparse-autoencoder weights and cached patch features** from the lesion-level analysis (size; images are available from IDRiD and DDR).
- **Feature files** (too large) and **comparator weights** (RETFound, RETFound-DINOv2, RETFound-Green and RFM are available from their authors under their own licences).
- **Adapted encoder weights.** Not released yet.

## Running the notebooks

The notebooks expect the datasets in a Google Drive layout described at the top of each one, and read access tokens from Colab secrets. No token is stored in this repository. Adaptation needs a GPU (about 5 hours on an L4 for ViT-S, 11.4 hours for ViT-B); the re-analysis notebooks work from saved scores.

## Use of AI

An AI system (Claude, Anthropic) wrote and tested these notebooks, drafted the design documents and results summaries, and prepared the first draft of the manuscript, all under the authors' direction. The authors decided what to run, ran the notebooks, reviewed the code, outputs and text, and take full responsibility for the content. The full statement is in the paper.

## Licence and citation

Code and documentation are under the Apache License 2.0 (`LICENSE`). The saved scores are derived from the datasets above and are provided to verify the reported results. Please cite the paper:

> Deobhakta A, et al. Five hours of self-supervised adaptation make a small DINOv2 a label-efficient detector of referable diabetic retinopathy: a pre-declared confirmation on 53,576 images. 2026.

Contact: Avnish Deobhakta, MD, Icahn School of Medicine at Mount Sinai.
