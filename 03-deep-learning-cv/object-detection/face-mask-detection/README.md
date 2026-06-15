# Face Mask Detection

**Roadmap level:** [Level 3 — Deep Learning for CV](../../README.md) → Object Detection

## Overview
Two-stage pipeline for detecting whether a person is wearing a face mask: **face detection** followed by **mask/no-mask classification**.

## Approach
- **Stage 1 — Face detection:** [MTCNN](https://github.com/ipazc/mtcnn) (`mtcnn.mtcnn.MTCNN`) locates faces in the input image
- **Stage 2 — Mask classification:** a custom SSD-style network (built with `Conv2D`, `Flatten`, `Dropout`, `Dense` layers) classifies each detected face crop as masked / unmasked
- **Data prep:** parse XML (Pascal VOC-style) annotations for bounding boxes

## Tech stack
`mtcnn`, `tensorflow`, `keras`, `opencv-python`, `pandas`, `xml.etree.ElementTree`

## How to run
1. Download a face mask detection dataset with XML annotations and place it under `data/`
2. Run the preprocessing cells to parse annotations
3. Use MTCNN to detect faces, then train/run the mask classifier on the cropped face regions

## Notes
A nice example of a **multi-stage / cascaded pipeline** (detector → classifier) for [Level 3.4 — Object Detection](../../README.md#34-object-detection), as opposed to the end-to-end single-shot detectors used in [animal-detection](../animal-detection/README.md) and [car-detection](../car-detection/README.md).
