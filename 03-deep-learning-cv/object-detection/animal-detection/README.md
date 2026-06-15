# Animal Detection (African Wildlife)

**Roadmap level:** [Level 3 — Deep Learning for CV](../../README.md) → Object Detection

## Overview
Multi-class object detection on the [African Wildlife dataset](https://www.kaggle.com/datasets/biancaferreira/african-wildlife) (Kaggle), covering 4 classes: **buffalo, elephant, rhino, zebra**. The notebook compares a **one-stage anchor-based detector (YOLOv8)** against an **SSD model**.

## Approach
- **Data prep:** split raw images + annotations into `train`/`val` folders, build dataframes for each split
- **Model 1 — YOLOv8** (via `ultralytics`): trained directly on YOLO-format labels (`x, y, w, h`)
- **Model 2 — SSD:** requires converting YOLO-format labels to `(x_min, y_min, x_max, y_max)` format before training
- **Inference:** run predictions and visualize bounding boxes for both models

## Tech stack
`ultralytics` (YOLOv8), `tensorflow`/`keras` (SSD), `pandas`, `PIL`, `matplotlib`

## How to run
1. Download the [African Wildlife dataset](https://www.kaggle.com/datasets/biancaferreira/african-wildlife) and place it under `data/`
2. Run the data preprocessing cells to create `processed_data/` train/val splits
3. Train YOLOv8: `from ultralytics import YOLO; model = YOLO("yolov8n.pt")` — the base checkpoint downloads automatically and is not committed to this repo
4. Train the SSD model using the converted bounding-box format

## Notes
A good comparison project for [Level 3.4 — Object Detection](../../README.md#34-object-detection): contrasts a modern anchor-free/anchor-based one-stage detector (YOLOv8) with a classic anchor-based detector (SSD), including the label-format conversion work that's often glossed over in tutorials.
