⚽ Football Player Detection Using YOLO (Object Detection)

This project detects football players in images and videos using a YOLO (You Only Look Once) deep learning model.
The model can detect players in real-time using OpenCV and YOLOv8.

🚀 Project Overview

The goal of this project is to perform real-time football player detection using YOLOv8.
This can be used for:

Player tracking

Match analysis

Sports analytics

Broadcast enhancements

🧠 Features

✔ Detect players in images
✔ Detect players in video
✔ Real-time object detection
✔ Uses YOLOv8 pretrained/custom model
✔ Easy-to-run Python script

🛠️ Technologies Used

YOLOv8 (Ultralytics)

Python

OpenCV

PyTorch

Numpy


▶️ Run Detection
Detect players in a video
python detect.py


OR if using weights:

python detect.py --weights yolov8n.pt

📊 Model Training

Training was done on YOLO using:

yolo train model=yolov8n.pt data=data.yaml epochs=50 imgsz=640

📦 Output Examples

Bounding boxes on players

Real-time detection window

FPS-based video inference

<img width="872" height="483" alt="image" src="https://github.com/user-attachments/assets/9dc8e356-c00b-4561-beb9-0a9ec0a63f2a" />

👤 Author

Shubham Raut
Machine Learning & Data Science Enthusiast
