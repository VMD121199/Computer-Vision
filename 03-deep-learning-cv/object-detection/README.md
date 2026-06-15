# Object Detection Projects

Part of [Level 3 — Deep Learning for Computer Vision](../README.md#34-object-detection).

Four projects covering a range of object detection approaches, from single-class one-stage detectors to multi-stage cascaded pipelines:

| Project | Classes | Architecture(s) | Highlights |
|---------|---------|------------------|------------|
| [animal-detection](animal-detection/README.md) | 4 (buffalo, elephant, rhino, zebra) | YOLOv8 vs. SSD | Side-by-side comparison, label format conversion |
| [car-detection](car-detection/README.md) | 1 (car) | YOLOv8 | Minimal fine-tuning template, custom data split pipeline |
| [car-plate-detection](car-plate-detection/README.md) | 1 (license plate) | SSD300 (baseline + transfer learning) | Custom precision/recall/F1/IoU metrics |
| [face-mask-detection](face-mask-detection/README.md) | 2 (mask / no mask) | MTCNN + custom classifier | Two-stage detector → classifier pipeline |

**Suggested order:** start with `car-detection` (simplest YOLOv8 setup) → `animal-detection` (multi-class + model comparison) → `face-mask-detection` (cascaded pipeline) → `car-plate-detection` (from-scratch SSD + custom metrics, most advanced).
