```markdown
# Automated Vehicle Damage Detection and Segmentation

Comparative analysis of deep-learning architectures for automated **vehicle damage detection and segmentation**.

The project investigates the trade-off between **accuracy, segmentation quality, computational cost, and practical usability**.

> **Status: Active development**

## Dataset

**VehiDE – Automatic Vehicle Damage Detection**

- 13,622 images
- 11,350 training images
- 1,136 validation images
- 1,136 held-out test images
- 7 damage classes
- COCO-format polygon annotations

Classes:

`broken_lamp` · `missing_part` · `dent` · `tear` · `puncture` · `scratch` · `shattered_glass`

The dataset is strongly imbalanced, with `scratch` being the most frequent class.

## Models

### YOLO11n-Seg

Pretrained model with 640x640 input, batch size 16, 50 epochs, and NVIDIA Tesla T4.

**Preliminary results:**

| Metric | Result |
|---|---:|
| Box mAP@50 | 45.7% |
| Box mAP@50:95 | 29.1% |
| Mask mAP@50 | 42.2% |
| Mask mAP@50:95 | 23.2% |
| Training time | ~1.95 h |

These results were obtained **before the final validation/test split** and are therefore treated as a preliminary baseline.

### YOLOv8n-Seg

Evaluated on the final held-out test set.

| Metric | Result |
|---|---:|
| Box mAP@50 | 46.3% |
| Box mAP@50:95 | 29.3% |
| Mask mAP@50 | 42.6% |
| Mask mAP@50:95 | 24.0% |
| Training time | ~1.69 h |

Best mask mAP@50 classes:

- `shattered_glass`: 73.9%
- `missing_part`: 62.3%
- `puncture`: 50.2%

The most difficult classes were `scratch`, `dent`, and `tear`.

### YOLOv8s-Seg

Planned next experiment to investigate whether increased model capacity improves segmentation enough to justify the additional computational cost.

### Mask R-CNN

A pretrained ResNet-50/FPN Mask R-CNN pipeline was implemented and tested for computational cost. Training was stopped early because it was substantially slower than the YOLO pipeline.

No final Mask R-CNN accuracy results are currently reported.

## Workflow

```text
VehiDE Dataset
      ↓
COCO Annotation Inspection
      ↓
Polygon → YOLO Segmentation Conversion
      ↓
Visual Verification
      ↓
Train / Validation / Test Split
      ↓
YOLO Training and Evaluation
      ↓
Accuracy + Segmentation + Efficiency
```

## Technology

Python · PyTorch · Ultralytics YOLO · Torchvision · OpenCV · NumPy · Pandas · Matplotlib · Kaggle

## Current Status

### Completed

- Dataset preparation and annotation conversion
- Train/validation/test split
- YOLO11n-Seg preliminary baseline
- YOLOv8n-Seg held-out evaluation
- Initial Mask R-CNN implementation

### Next

- YOLOv8s-Seg training
- Final architecture comparison
- Accuracy vs. efficiency analysis
- Final demo and report

## Goal

Identify the best **accuracy–efficiency trade-off** for automated vehicle-damage detection and segmentation.
```
