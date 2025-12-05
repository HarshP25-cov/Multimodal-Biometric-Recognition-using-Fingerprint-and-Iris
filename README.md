# Multimodal-Biometric-Recognition-using-Fingerprint-and-Iris
Deep learning–based multimodal biometric system using YOLOv8 for iris and fingerprint recognition. Detects, classifies, and matches biometric traits with confidence scores. Features a Gradio interface for easy testing. Dataset from Roboflow Universe.



# Multimodal Biometric Recognition using Iris and Fingerprint Images  
### YOLOv8-Based Detection and Identity Verification System

This repository contains a multimodal biometric recognition system that uses **iris** and **fingerprint** images to verify an individual's identity. The system is built using **YOLOv8** for object detection and classification, and supports a user-friendly interface through **Gradio**.

The project demonstrates how deep learning can be applied to biometric security systems by detecting and matching multiple biometric traits.

---

## 🚀 Features

- **YOLOv8-based detection** for Iris and Fingerprint classification  
- **Multimodal biometric matching**  
- **Confidence-based similarity scoring**  
- **Automated pairing of iris–fingerprint images**  
- **Gradio UI** for easy testing and visualization  
- **Dataset sourced from Roboflow Universe**  
- Supports Google Colab for GPU-accelerated training

---

## 📂 Dataset

The dataset was obtained from **Roboflow Universe** and contains:

- `train/`
- `valid/`
- `test/`
- `data.yaml`

Each folder includes both **iris** and **fingerprint** images with bounding box annotations in YOLO format.  
You may download the dataset directly from Roboflow or use the API:

```python
from roboflow import Roboflow
rf = Roboflow(api_key="YOUR_API_KEY")
project = rf.workspace("lorenzo-biasiolo").project("iris-and-finger-print-gkwvi")
version = project.version(2)
dataset = version.download("yolov8")
