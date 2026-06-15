# 🎯 Computer Vision Roadmap: From Foundations to Research

> An open-source roadmap **and working codebase** for mastering Computer Vision — from classical image processing to research-level topics. Each level below links to a dedicated folder with detailed notes, checklists, and (where available) hands-on project implementations.

---

## 🗺️ Learning Path Overview

| Level | Focus | Status |
|-------|-------|--------|
| [1. Foundations](01-foundations/README.md) | Math, Python, classical image processing | ✅ Implemented |
| [2. ML/DL Fundamentals](02-ml-dl-fundamentals/README.md) | Classical ML, neural networks, frameworks | 📝 Roadmap only |
| [3. Deep Learning for CV](03-deep-learning-cv/README.md) | CNNs, detection, segmentation | ✅ 7 projects implemented |
| [4. Advanced CV](04-advanced-cv/README.md) | Transformers, generative models, 3D, multimodal | 📝 Roadmap only |
| [5. Senior / Research](05-senior-research/README.md) | Optimization, deployment, MLOps, research skills | 📝 Roadmap only |

---

## ✅ Foundations Implemented (Level 1)

| Track | Notebook |
|-------|---------|
| Mathematic Foundations | [math-numpy](01-foundations/01_math_numpy_fundamentals.ipynb) |
| OpenCV | [opencv-python](01-foundations/02_opencv_image_processing.ipynb) |
| Feature Extraction | [feature-extraction-segmentation](01-foundations/03_feature_extraction_segmentation.ipynb) |
---

## ✅ Implemented Projects (Level 3)

| Track | Project | Architecture(s) |
|-------|---------|------------------|
| Image Classification | [digit-recognizer](03-deep-learning-cv/image-classification/digit-recognizer/README.md) | Classical ML + CNN |
| Image Classification | [dog-breed-identification](03-deep-learning-cv/image-classification/dog-breed-identification/README.md) | CNN + MobileNetV2 transfer learning |
| Object Detection | [car-detection](03-deep-learning-cv/object-detection/car-detection/README.md) | YOLOv8 |
| Object Detection | [animal-detection](03-deep-learning-cv/object-detection/animal-detection/README.md) | YOLOv8 vs. SSD |
| Object Detection | [face-mask-detection](03-deep-learning-cv/object-detection/face-mask-detection/README.md) | MTCNN + custom classifier |
| Object Detection | [car-plate-detection](03-deep-learning-cv/object-detection/car-plate-detection/README.md) | SSD300 (baseline + transfer learning) |
| Segmentation | [self-driving-segmentation](03-deep-learning-cv/segmentation/self-driving-segmentation/README.md) | U-Net vs. DeepLabV3+ |

---

## 📁 Repository Structure

```
.
├── 01-foundations/             # Math, Python, classical CV (roadmap)
├── 02-ml-dl-fundamentals/       # Classical ML, NN basics, frameworks (roadmap)
├── 03-deep-learning-cv/         # CNNs, detection, segmentation (7 projects)
│   ├── image-classification/
│   ├── object-detection/
│   └── segmentation/
├── 04-advanced-cv/               # Transformers, generative, 3D, multimodal (roadmap)
├── 05-senior-research/           # Optimization, deployment, MLOps (roadmap)
├── resources/                    # Curated papers, courses, datasets, tools
├── requirements.txt
└── README.md
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/VMD121199/Computer-Vision.git
cd Computer-Vision
pip install -r requirements.txt
```

Each project folder contains its own `README.md` with dataset links, approach details, and how to run the notebook. Trained model weights and training-run logs are **not** committed (see [.gitignore](.gitignore)) — run the notebooks to reproduce results.

---

## 🤝 Contributing

Contributions are welcome! This repo is structured as an open learning roadmap, so there's plenty of room to grow — especially Levels 1, 2, 4, and 5, which are currently roadmap-only.

- Add resources, papers, or projects to any level's `README.md`
- Add a new project implementation under the relevant level folder (include its own `README.md` following the existing project format)
- Suggest restructuring or new topics via an issue or PR

---

## 📜 License

This project is licensed under the [MIT License](LICENSE).
