# Which glioma MRI masks should be reviewed first?

If a team can inspect one in five tumor segmentations, should it start with the largest predicted tumor cores or the most uncertain masks?

**Ranking by predicted volume reduced mean absolute error among the remaining scans at every pooled review budget from 10% to 30%.** Entropy was less consistent. At 20% on OpenNeuro, it performed better than volume ranking for SegResNet and worse for U-Net.

[Open the analysis notebook](review.ipynb) · [Download aggregate results](review_curves.csv) · [Portfolio](https://aliebrahiminiya01.github.io/#glioma-volume-qc)

## What happens at 20% review?

Values are mean absolute errors (MAE) in milliliters of tumor core. Lower is better. The last three columns describe only the cases left outside review.

| Cohort | Model | Slots | Before review | Volume, pooled | Volume, site quotas | Entropy, pooled |
|---|---|---:|---:|---:|---:|---:|
| BraTS-Africa | 2D U-Net | 19 of 95 | 18.43 | 15.66 | 15.72 | 19.47 |
| BraTS-Africa | 3D SegResNet | 19 of 95 | 42.15 | 40.76 | 40.50 | 42.72 |
| OpenNeuro | 2D U-Net | 71 of 356 | 7.57 | 5.00 | 5.02 | 8.08 |
| OpenNeuro | 3D SegResNet | 71 of 356 | 13.35 | 9.94 | 10.03 | 9.57 |

For example, on OpenNeuro, U-Net volume ranking set aside 71 scans. The other 285 had a mean absolute error of 5.00 mL, compared with 7.57 mL across all 356. The simulation leaves the selected scans unscored. It does not assume that a reviewer corrected them.

![Reduction in retained MAE across review budgets for two models and two cohorts](review-budget.png)

Positive values mean the remaining scans have lower MAE than the full cohort. Each panel has its own vertical scale. Adjacent percentages can produce the same integer number of slots.

## Run the analysis

Tested with Python 3.11. Start in the repository root.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter lab review.ipynb
```

Choose **Run All Cells**. The notebook tests the ranking and quota logic on a small synthetic example, checks all 168 rows of the study table, prints the 20% comparison and rebuilds the figure. No scans or GPU are required.

### Using your own predictions

Call `evaluate(rows, percent, rule)` in the notebook with one ordered list of dictionaries per model run. Use `site` for the center code, `volume_ml` for the predicted core, `reference_ml` for the annotated core and `entropy` for the uncertainty score in bits. For empty predictions, use zero volume and a missing entropy value. See the worked example in section 2.

- **Volume** ranks predicted core size from largest to smallest. **Entropy** ranks mean binary entropy over the predicted core from highest to lowest, with empty masks first. Neither rule uses reference volumes for selection.
- **Pooled** uses a single queue. **Fixed** allocates slots in proportion to each site's case count using largest remainders. Ties use site code for quotas and original input order for scores. Total slots are rounded half up.
- **Retained MAE** is the sum of absolute volume errors outside review divided by the number of remaining observations. Each of three frozen 2D U-Nets produces its own queue. Their MAEs are averaged. The 3D comparison uses one frozen [MONAI SegResNet checkpoint](https://huggingface.co/MONAI/brats_mri_segmentation/tree/0.5.3).

## Data and limits

- **BraTS-Africa** covers 95 annotations from 94 distinct MRI inputs across four centers. Keeping only one copy of the repeated input reversed the small U-Net quota effect at 20%. The direction of that difference is sensitive to the roster.
- **[OpenNeuro ds007045, v3.0.0](https://openneuro.org/datasets/ds007045/versions/3.0.0)** includes 356 eligible studies across eight sites, including 12 empty core references. Five pilot scans and two technical holds were excluded.
- Core volume uses 1 mm isotropic voxels. The African reference combines label 1 with the enhancing region (3 or 4). Labels 1 and 3 form a proxy in OpenNeuro. Definitions of non-enhancing tissue differ, so cross-cohort differences cannot be attributed to the model alone.
- This exploratory analysis evaluates frozen predictions. It does not establish clinical benefit, reviewer workload in minutes or general superiority of one architecture.

The public release starts at the evaluation stage. The CSV contains cohort-level summaries only. The original MRI files, masks, individual predictions, checkpoints and local inference notebooks are excluded. Rebuilding the study table from scratch requires access to the original inputs.

**Ali EbrahimiNiya** · [GitHub](https://github.com/aliebrahiminiya01)
