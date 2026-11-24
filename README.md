# DMOS

## A Dual-Modal Visible and Near-Infrared Imaging System for Meibomian Gland Analysis

DMOS brings together a handheld RGB–NIR imaging and analysis system, a paired ocular surface dataset, and the Dual-Modal Asymmetric Ocular Segmentation (DAOS) framework for quantitative eyelid and meibomian gland analysis.

## Overview

- **Dual-modal acquisition:** a handheld system that captures paired visible (RGB) and near-infrared (NIR) images of the everted eyelid.
- **Automated segmentation:** DAOS jointly segments the eyelid and meibomian glands from the paired images.
- **Quantitative analysis:** the MG ratio is the segmented gland area divided by the segmented eyelid area.

> Technical details of the imaging system and the DAOS framework will be released after the manuscript is published.

## DMOS dataset

DMOS contains **510 RGB–NIR image pairs from 110 eyes**, with pixel-level **eyelid and meibomian gland annotations**.

![DMOS dataset of paired RGB and NIR ocular images](docs/assets/DMOS.png)

## Results

DAOS results from the manuscript (mean ± standard deviation over three random seeds: 0, 1, and 2; %):

| Dataset | Eyelid Dice | MG Dice | clDice | detF1 |
| --- | --- | --- | --- | --- |
| DMOS | 94.567 ± 0.050 | 77.650 ± 0.098 | 85.277 ± 0.108 | 56.573 ± 1.133 |
| MGD1K | 97.430 ± 0.053 | 83.150 ± 0.040 | 91.540 ± 0.066 | 41.273 ± 0.070 |

On DMOS, DAOS improves MG Dice and clDice over the strongest multimodal fusion baseline by 2.350 and 2.354 percentage points, respectively. MGD1K is used to evaluate single-modality segmentation.

![Qualitative segmentation comparison on DMOS](docs/assets/dmos-results.png)

## Acknowledgement

<p align="center">We thank our colleagues at the HKU ISL Lab for their generous support and contributions to this project.</p>

## Citation

```bibtex
@unpublished{wang_dmos,
  title = {A Dual-Modal Visible and Near-Infrared Imaging System for Meibomian Gland Analysis},
  author = {Wang, Zhiwei and Zhu, Meilu and Lee, Allie and Tam, Vincent and Li, Yuxing and Lam, Edmund Y.},
  note = {Manuscript}
}
```

