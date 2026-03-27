# Real-Time-Sign-Language-Detection-

A deep learning-based system that detects and translates sign language gestures into text in real time using YOLO and TensorFlow Object Detection.

## 🚀 Overview

This project aims to bridge the communication gap between the deaf and hard-of-hearing community and non-sign language users by recognizing hand gestures and converting them into readable text.

The system leverages deep learning and computer vision techniques for accurate and real-time detection.

---

## ✨ Features

- 🔴 Real-time gesture detection using webcam  
- 📸 Image-based sign prediction  
- ⚡ High-speed inference using YOLO  
- 🎯 Accuracy up to 85–95% for static gestures  
- 🌙 Works under multiple lighting conditions  

---

## 🧠 Tech Stack

- Python  
- YOLOv5 / YOLOv7  
- TensorFlow Object Detection API  
- OpenCV  
- Flask  
- LabelImg  

---

## 📊 Dataset

- Custom dataset collected using laptop camera  
- Gestures included:
  - Hello  
  - I Love You  
  - Thanks  
  - Please  
  - Yes  
  - No  

- Images captured under:
  - Natural lighting  
  - Dim lighting  
  - Low lighting  

---

## ⚙️ How It Works

1. Data Collection  
2. Image Annotation (LabelImg)  
3. Preprocessing & Augmentation  
4. Model Training (YOLO)  
5. Real-time Detection via Webcam  
6. Output displayed as detected gesture  

---

## 📂 Project Structure
├── data/
├── yolov5/
├── signLanguage/
│ ├── pipeline/
│ ├── utils/
│ ├── exception/
├── templates/
├── app.py
├── requirements.txt
└── README.md

