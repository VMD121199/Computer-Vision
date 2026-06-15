# Car Detection

**Roadmap level:** [Level 3 — Deep Learning for CV](../../README.md) → Object Detection

## Overview
Single-class object detection for cars using **YOLOv8** (via `ultralytics`), including a custom data preparation pipeline for splitting raw images/labels into training and validation sets.

## Approach
- **Data prep:** shuffle and split image/label pairs into train/val sets with a custom `split()`/`copy_files()` pipeline
- **Model:** YOLOv8 (`ultralytics`) fine-tuned on the car detection dataset
- **Evaluation:** training run metrics tracked via `results.csv` and TensorBoard event logs

## Tech stack
`ultralytics` (YOLOv8), `tensorflow`, `opencv-python`, `pandas`, `matplotlib`

## How to run
1. Place raw images under `data/training_images/` and corresponding labels in YOLO format
2. Run the data-splitting cells to create train/val folders
3. Train: `from ultralytics import YOLO; model = YOLO("yolov8n.pt"); model.train(...)`
4. Training run artifacts (`runs/`, checkpoints) are not committed — see root [.gitignore](../../../.gitignore)

## Notes
A focused, minimal YOLOv8 fine-tuning example for [Level 3.4 — Object Detection](../../README.md#34-object-detection) — useful as a quick-start template before tackling multi-class problems like [animal-detection](../animal-detection/README.md).
