# Which notebook produced which result

All notebooks are in `MyDrive/jepa_retina/notebooks/`; result folders are under `MyDrive/jepa_retina/ijepa_fundus/`. Version numbers are those of the file that was run to completion.

| Manuscript item | Notebook (version run) | Result folder |
|---|---|---|
| Adaptation, ViT-S run 0 | IJ_05_ijepa_adapt_dinov2_448 (v0.2) | run_adapt_dinov2s14_448_v1 |
| Adaptation, ViT-S run 1; pixel-target control | IJ_08 training notebooks | run_adapt_dinov2s14_448_seed1; run_adapt_dinov2s14_448_pixelctl_v1 |
| Adaptation, ViT-B | IJ_13_jepa_adapt_vitb14 | run_adapt_dinov2b14_448_v1 |
| Table 1, Table S1, Table S4 (frozen, external) | IJ_16a_label_efficiency_frozen (v0.1) | eval_v7_label_efficiency |
| RETFound-Green and RFM frozen rows, Table S8 | IJ_17m_green_rfm_frozen_modal (v0.2) | eval_v8_green_rfm |
| RETFound-Green objective on our images, Table S7 | IJ_18_green_objective_on_our_images (v0.1) | run_green_objective_nobrset_v1; eval_v9_green_objective |
| Table 2, Tables S9 to S11 (fine-tuned few labels, external) | IJ_16m, IJ_16c, IJ_16d (Modal) | ft_v1 |
| Table S15 (ViT-S all labels) | IJ_14 learning-rate and seed grid | ft_v1 |
| Table S18 (early label fractions) | IJ_11, IJ_12 (v0.2) | ft_v1 |
| Tables 3, 4, S2, S5; Figure 2; Figure 4; Table S0 | IJ_19_confirmation_kaggle_test_frozen (v0.4; v0.1 to v0.3 stopped at a gate before scoring) | eval_v10_confirmation |
| Table 5, Tables S12 to S14; Figure 3 | IJ_19b_confirmation_kaggle_test_finetuned (v0.1) | ft_v2_confirmation |
| Tables S16, S17, S6 | IJ_20_vitb_all_labels (v0.1) | ft_v3_vitb_all_labels |
| Tables S3, S19 to S24; 5,000-resample intervals in the main text | IJ_21_reanalysis_review_round1 (v0.1) | eval_v11_reanalysis |
| Supplement S17, Table S25 (score-order check) | IJ_22_score_order_check (v0.1) | eval_v11_reanalysis |
| Kaggle test acquisition; exact-match duplicate audit; earlier inference (other project) | 15c_acquire_kaggle_test_set; 16_definitive_duplicate_check; 17_kaggletest_split_and_inference (project dr_ensemble_v2, 23 Sept 2026) | dr_ensemble_v2 |

Rows marked "training notebooks" give the series name where the exact file name was not re-checked for this table.
