# JEPA adaptation of DINOv2 for label-efficient detection of diabetic retinopathy

Code, saved model scores and protocol files for the manuscript "Five hours of self-supervised adaptation make a small DINOv2 a label-efficient detector of referable diabetic retinopathy: a pre-declared confirmation on 53,576 images" (Deobhakta et al., 2026).

## What is here

| Folder | Contents |
|---|---|
| `notebooks/` | The Colab notebooks as run (adaptation, evaluation, confirmation, re-analysis, checks). Text output is kept; pictures are removed. |
| `results/` | Per-image model scores and predictions, summary tables, and the index files that fix the order of images. |
| `protocol/` | The confirmation design and its two amendments as written before scoring, the re-analysis specification, the run-level reproduction table, the ordered image lists, and the map from each table and figure to its notebook (`06_results_to_notebooks.md`). |

## What is not here, and why

- **Images.** Every dataset is available from its provider under its own terms (EyePACS Kaggle 2015, DDR, APTOS 2019, DeepDRiD, IDRiD, SUSTech-SYSU, Messidor-2, and BRSET on PhysioNet with credentialed access). We do not redistribute images.
- **BRSET rows.** BRSET is credentialed data. Scores, grades and names at BRSET positions are blanked in the score files (NaN, -1 or empty), and lines naming BRSET images are removed from text files. No BRSET row enters any external result reported in the manuscript.
- **Feature files** (too large) and **comparator weights** (RETFound, RETFound-DINOv2, RETFound-Green and RFM are available from their authors under their own licences).
- **Adapted encoder weights.** Not in this repository yet.

## Running the notebooks

The notebooks expect the datasets in a Google Drive layout described at the top of each notebook, and read access tokens from Colab secrets; no token is stored in this repository. Each notebook states its expected runtime and hardware in its first cell.

## Licence

Code and documentation: Apache License 2.0 (see `LICENSE`). The saved scores are derived from the datasets above and are provided for verification of the reported results.

## Use of AI tools

An AI system (Claude, Anthropic) wrote and tested these notebooks under the direction of the authors, who ran them and reviewed the outputs.
