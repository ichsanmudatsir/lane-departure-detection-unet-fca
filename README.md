# Lane Departure Anomaly Detection Using U-Net with Feature Cross Attention

## Overview

This repository presents an implementation of a lane departure anomaly detection system based on a modified U-Net architecture enhanced with Feature Cross Attention (FCA). The model is designed to improve lane segmentation accuracy and anomaly sensitivity under challenging driving conditions such as occlusions, illumination changes, and lane distortions.

The implementation focuses on the core experimental pipeline and visual analysis, as described in the associated research work.

---

## Methodology

The proposed approach extends the standard U-Net architecture by integrating Feature Cross Attention modules at the bottleneck and decoder stages. The attention mechanism enhances both spatial and channel-wise feature interactions, enabling more precise lane boundary representation and improved anomaly awareness.

Key characteristics:
- Backbone: U-Net (encoder–decoder with skip connections)
- Attention mechanism: Feature Cross Attention (spatial + channel attention)
- Input resolution: 128 × 128
- Output: Three-class mask (background, normal lane, anomalous lane)
- Framework: PyTorch

Lane departure anomalies are identified based on spatial deviation between predicted lane boundaries and ground truth masks.

---

## Dataset

This project uses the **Comma2k19-LD** dataset, a publicly available lane detection dataset containing annotated highway driving scenes.

The notebook reads it from the Kaggle input folder `comma2k19-ld`.

Due to size considerations, the dataset is **not included** in this repository.

Expected directory structure:

```
data/
└── comma2k19-ld/
```

---

## Results

Recorded in the notebook after 10 epochs, on 210 validation samples (840 for training):

| Metric | Value |
|---|---|
| IoU, lane pixels pooled over the validation set | 98.47% |
| F1-score (macro) | 99.58% |
| Precision (macro) | 99.31% |
| Recall (macro) | 99.85% |

The last evaluation cell computes the scores differently, averaging IoU per image and per channel. It gives 85.79% IoU and 99.19% pixel accuracy.

![Training and validation curves](results/output.png)

---

## How to Run

1. Install the dependencies: `pip install -r requirements.txt`
2. Download Comma2k19-LD and set `DATA_DIR` in the notebook to its location.
3. Run [`notebooks/lane_unet_fca.ipynb`](notebooks/lane_unet_fca.ipynb). A GPU is recommended.

---

## Associated Paper

Zahir Zainuddin, Muhammad Abdillah Rahmat, Elly Warni, and A. Ais Prayogi Alimuddin, "Enhancing anomaly lane detection accuracy using feature cross attention in U-Net architecture," *International Journal of Advances in Intelligent Informatics (IJAIN)*, vol. 12, no. 2, 2026. https://doi.org/10.26555/ijain.v12i2.2327

My role in this project was research assistant (code). I am not an author of the paper.

---

## Contact

**A. Ichsan Mudatsir Lukman**: [LinkedIn](https://www.linkedin.com/in/ichsan-mudatsir-0a2302284) · [ORCID](https://orcid.org/0009-0002-9658-6634) · [GitHub](https://github.com/ichsanmudatsir)
