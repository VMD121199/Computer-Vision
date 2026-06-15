# Self-Driving Scene Segmentation

**Roadmap level:** [Level 3 — Deep Learning for CV](../../README.md) → Semantic Segmentation

## Overview
Semantic segmentation of driving scenes — implementing two segmentation architectures **from scratch** in TensorFlow and comparing them: **U-Net** and **DeepLabV3+**.

## Approach
- **U-Net:** classic encoder–decoder with skip connections that concatenate feature maps from the contracting path to the expanding path, preserving spatial detail for accurate pixel-level localization
- **DeepLabV3+:** convolution blocks with dilation rates + Dilated Spatial Pyramid Pooling (DSPP) to capture multi-scale context
- **Evaluation:** `test_model.ipynb` loads a saved model and runs inference/visual evaluation on sample images

## Tech stack
`tensorflow`, `numpy`, `matplotlib`, `tqdm`

## Files
- `driving_car_segmentation.ipynb` — model definitions (U-Net, DeepLabV3+), training pipeline
- `test_model.ipynb` — loads a trained model and visualizes predictions

## How to run
1. Download a driving-scene segmentation dataset (e.g., CamVid, Cityscapes, or KITTI segmentation subset) and place it under `data/`
2. Run `driving_car_segmentation.ipynb` to build and train both architectures
3. Use `test_model.ipynb` to load a saved `.keras`/`.h5` model and visualize predictions on sample frames

## Notes
This is the core project for [Level 3.5 — Semantic & Instance Segmentation](../../README.md#35-semantic--instance-segmentation). Comparing U-Net vs. DeepLabV3+ side-by-side is a great exercise for understanding the trade-offs between skip-connection-based and dilated-convolution-based segmentation architectures.
