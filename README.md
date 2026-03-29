# 🚀 Custom Object Detection using YOLOv8, Faster R-CNN & RetinaNet

## 📌 Overview

This project implements an **end-to-end object detection pipeline** using three state-of-the-art deep learning models:

* YOLOv8 (Ultralytics)
* Faster R-CNN (Detectron2)
* RetinaNet (Detectron2)

The goal is to compare performance across different architectures on a **custom dataset** and evaluate their effectiveness using standard metrics.

---

## 🧠 Features

* 🔍 Multi-model object detection system
* 📊 Performance comparison across architectures
* 📈 Evaluation using:

  * Confusion Matrix
  * Precision-Recall Curve
  * F1 Score Curve
* ⚡ GPU-based training on Google Colab

---

## 🗂️ Dataset

* Custom dataset from Roboflow
* Available in:

  * YOLO format
  * COCO format
* Used for training and evaluation across all models

---

## ⚙️ Tech Stack

* PyTorch
* Ultralytics (YOLOv8)
* Detectron2 (Faster R-CNN, RetinaNet)
* OpenCV
* Roboflow
* NumPy, Pandas
* Matplotlib, Plotly

---

## 📊 Results

* YOLOv8:

  * mAP50: 0.426
  * mAP50-95: 0.299
* Faster R-CNN & RetinaNet:

  * Successfully trained with decreasing loss
* Evaluation includes:

  * Precision-Recall curves
  * Confusion matrices

---

## 📁 Project Structure

```
├── Yolov8.ipynb
├── RetinaNet_and_Faster_R_CNN.ipynb
├── requirements.txt
├── README.md
```

---

## 🎯 Key Learnings

* Implemented multiple object detection architectures
* Understood trade-offs between speed and accuracy
* Worked with real-world dataset formats (YOLO & COCO)
* Evaluated models using industry-standard metrics

---

## 🔥 Future Improvements

* Real-time detection using webcam
* Deployment using Flask/FastAPI
* Hyperparameter tuning for better accuracy
* Larger dataset training

---

## 🤝 Contributing

Feel free to fork and improve the project!

---

## ⭐ If you like this project, give it a star!
