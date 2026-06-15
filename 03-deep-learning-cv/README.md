# Level 3 — Deep Learning for Computer Vision (Intermediate)

[← Back to main roadmap](../README.md)

This level covers CNN-based deep learning for computer vision: architectures, training techniques, and the three core task families — image classification, object detection, and segmentation. Sections 3.3–3.5 are backed by hands-on implemented projects in this repo.

---

## 3.1 CNN Architectures
- [ ] LeNet, AlexNet, VGG
- [ ] ResNet (residual connections), Inception, EfficientNet, MobileNet
- **Key paper:** *Deep Residual Learning for Image Recognition* (He et al., 2015)
- **In this repo:** [dog-breed-identification](image-classification/dog-breed-identification/README.md) uses MobileNetV2 as a feature extractor

## 3.2 Training Techniques
- [ ] Data augmentation (flip, crop, color jitter, Mixup, CutMix)
- [ ] Transfer learning & fine-tuning
- [ ] Learning rate schedules, mixed-precision training
- **In this repo:** [dog-breed-identification](image-classification/dog-breed-identification/README.md) demonstrates transfer learning vs. training from scratch; [car-plate-detection](object-detection/car-plate-detection/README.md) compares a baseline model vs. a transfer-learning model

## 3.3 Image Classification

| Project | Description |
|---------|-------------|
| [digit-recognizer](image-classification/digit-recognizer/README.md) | MNIST-style digit classification — classical ML baseline vs. CNN |
| [dog-breed-identification](image-classification/dog-breed-identification/README.md) | Multi-class breed classification — CNN from scratch vs. MobileNetV2 transfer learning |

## 3.4 Object Detection

See the full [Object Detection track](object-detection/README.md) — 4 projects covering YOLOv8, SSD, and multi-stage detection pipelines.

| Project | Architecture(s) |
|---------|------------------|
| [car-detection](object-detection/car-detection/README.md) | YOLOv8 |
| [animal-detection](object-detection/animal-detection/README.md) | YOLOv8 vs. SSD |
| [face-mask-detection](object-detection/face-mask-detection/README.md) | MTCNN + custom classifier |
| [car-plate-detection](object-detection/car-plate-detection/README.md) | SSD300 (baseline + transfer learning) |

## 3.5 Semantic & Instance Segmentation

| Project | Architecture(s) |
|---------|------------------|
| [self-driving-segmentation](segmentation/self-driving-segmentation/README.md) | U-Net vs. DeepLabV3+ (both from scratch) |

---

## Suggested Learning Order
1. **Classification** → `digit-recognizer` → `dog-breed-identification`
2. **Detection** → `car-detection` → `animal-detection` → `face-mask-detection` → `car-plate-detection`
3. **Segmentation** → `self-driving-segmentation`

Once comfortable with this level, continue to [Level 4 — Advanced Computer Vision](../04-advanced-cv/README.md).
