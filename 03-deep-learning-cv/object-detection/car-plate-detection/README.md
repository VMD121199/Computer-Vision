# Car License Plate Detection

**Roadmap level:** [Level 3 — Deep Learning for CV](../../README.md) → Object Detection

## Overview
License plate detection using **SSD300**, implemented from scratch in TensorFlow/Keras. Includes both a **baseline model** and a **transfer learning** variant, evaluated with custom-implemented metrics.

## Approach
- **Data prep:** parse XML annotations (`xml.etree.ElementTree`), build a dataframe of image paths + bounding boxes
- **Model — SSD300:**
  - Baseline model trained from scratch
  - Transfer learning model built on a pretrained backbone
- **Custom metrics:** precision, recall, F1-score, and IoU implemented manually with Keras backend ops and registered via `get_custom_objects()`

## Tech stack
`tensorflow`, `keras`, `opencv-python`, `pandas`, `xml.etree.ElementTree`

## How to run
1. Download a license plate detection dataset with XML (Pascal VOC-style) annotations and place it under `data/`
2. Run the preprocessing cells to parse annotations into a dataframe
3. Train the baseline SSD300, then the transfer-learning variant, and compare using the custom precision/recall/F1/IoU metrics
4. Training run artifacts (`runs/`, multiple `train*` directories) are not committed — see root [.gitignore](../../../.gitignore)

## Notes
This is the most metric-heavy project in the [Object Detection track](../README.md) — a good reference for implementing **custom evaluation metrics** (precision, recall, F1, IoU) from scratch, which is a common gap in tutorial-level detection code.
