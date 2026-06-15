# Dog Breed Identification

**Roadmap level:** [Level 3 — Deep Learning for CV](../../README.md) → Image Classification / Transfer Learning

## Overview
Multi-class dog breed classification from images. The notebook compares a CNN trained from scratch against a **transfer learning** approach using **MobileNetV2** as a frozen feature extractor, followed by a dense classification head.

## Approach
- **Data prep:** load images into a single array `[n, height, width, channels]`
- **Model 1:** CNN trained from scratch
- **Model 2 (transfer learning):** MobileNetV2 (pretrained on ImageNet) for feature extraction → dense neural network classifier

## Tech stack
`tensorflow`, `keras` (MobileNetV2), `numpy`, `pandas`, `tqdm`, `matplotlib`

## How to run
1. Download the Dog Breed Identification dataset (Kaggle) and place it under `data/`
2. Open `dog_breed_classification.ipynb` and run cells top to bottom
3. Trained weights are not committed (35MB+) — re-run the notebook to reproduce, or save your own model under `model/`

## Notes
This project demonstrates the **transfer learning** technique referenced in [Level 3.2 — Training Techniques](../../README.md#32-training-techniques), and pairs well with [digit-recognizer](../digit-recognizer/README.md) as a from-scratch comparison.
