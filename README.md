# YOLO SpongeBob & Patrick Object Detection

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nadesananu/YOLO-SpongeBob-Patrick-Detection/blob/main/notebooks/spongebob_patrick_yolo.ipynb)

Custom YOLOv11 object detection project trained on a Roboflow dataset (`spongebob` v5, 146 images) to detect **SpongeBob** and **Patrick** in images and video, with OpenVINO INT8 export for fast CPU inference.

## Repository Structure
```text
YOLO-SpongeBob-Patrick-Detection/
├── README.md
├── .gitignore
├── requirements.txt
├── notebooks/
│   └── spongebob_patrick_yolo.ipynb           # GitHub & Colab-ready notebook (no Google Drive required)
├── data/
│   ├── data.yaml                              # Dataset config (relative paths)
│   ├── README.dataset.txt
│   ├── README.roboflow.txt
│   ├── train/
│   ├── valid/
│   └── test/
├── weights/
│   ├── weights.pt                             # Trained PyTorch weights (19.4 MB)
│   └── weights_int8_openvino_model/           # Exported INT8 OpenVINO model (9.97 MB)
└── outputs/
    ├── spongebob_training_history.csv         # Epoch 1–100 training & validation metrics
    └── PatrickSpongeBob_Detected_1min.mp4     # 1-min sample detection output (13.76 MB)
```

## Dataset
- **Classes (`nc: 2`):** `patrick`, `spongebob`
- **Source:** [Roboflow Universe — spongebob-zbjay v5](https://universe.roboflow.com/anus-workspace-jdwaq/spongebob-zbjay/dataset/5) (`CC BY 4.0`, 146 annotated images in YOLOv8 format)

## Training Results (100 Epochs)
Recorded at epoch 100 in [`outputs/spongebob_training_history.csv`](outputs/spongebob_training_history.csv) (`9,949,412` parameters, `22.74` GFLOPs):

| Metric | Value |
| :--- | :---: |
| **Precision (B)** | `0.926` |
| **Recall (B)** | `0.864` |
| **mAP@50 (B)** | `0.928` |
| **mAP@50-95 (B)** | `0.750` |

## Quick Start

### 1. Clone & Install
```bash
git clone https://github.com/nadesananu/YOLO-SpongeBob-Patrick-Detection.git
cd YOLO-SpongeBob-Patrick-Detection
pip install -r requirements.txt
```

### 2. Run Inference (PyTorch or OpenVINO INT8)
```bash
# PyTorch weights
yolo detect predict model=weights/weights.pt source=data/test/images/aug_3_spongepatrick-12-_jpg.rf.8eeda4a477b10ea4a741b5f32eaf7e60.jpg

# OpenVINO INT8 (CPU-optimized)
yolo detect predict model=weights/weights_int8_openvino_model source=data/test/images/aug_3_spongepatrick-12-_jpg.rf.8eeda4a477b10ea4a741b5f32eaf7e60.jpg
```

### 3. Open in Google Colab
Click the **Open in Colab** badge at the top of this README. The notebook automatically clones this GitHub repository and runs using relative paths (`data/`, `weights/`, `outputs/`), with no Google Drive mount required.
