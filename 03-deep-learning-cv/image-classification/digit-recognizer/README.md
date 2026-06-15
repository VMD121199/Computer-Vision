# Digit Recognizer (MNIST-style)

**Roadmap level:** [Level 3 — Deep Learning for CV](../../README.md) → Image Classification

## Overview
Handwritten digit classification on pixel-value CSV data (Kaggle "Digit Recognizer" / MNIST format). The notebook walks through the full pipeline: loading and reshaping CSV pixel data into images, one-hot encoding labels, and comparing a classical ML baseline against a CNN.

## Approach
- **Data prep:** reshape flattened pixel rows (28×28) into image arrays, one-hot encode digit labels
- **Baseline:** classical machine learning model
- **Deep learning model:** CNN with `Conv2D` + `MaxPooling2D` layers (3×3 kernels), built with TensorFlow/Keras

## Tech stack
`tensorflow`, `keras`, `numpy`, `pandas`, `matplotlib`

## How to run
1. Download the MNIST/Digit Recognizer CSV dataset (e.g., from Kaggle) and place it in a `data/` folder
2. Open `digit_recognizer.ipynb` and run cells top to bottom
3. The trained model can be saved locally with `model.save("model/digit_recognizer.keras")` (not committed to this repo — see root [.gitignore](../../../.gitignore))

## Notes
This is a good entry point for the **Image Classification** track in Level 3 — it covers the ML → CNN progression before moving on to transfer learning (see [dog-breed-identification](../dog-breed-identification/README.md)).
