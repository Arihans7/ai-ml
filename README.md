AI Face Recognition and Object Detection System
📌 Project Overview

This repository contains two Computer Vision–based AI projects implemented using Python:

AI Face Recognition System – Detects and recognizes a known person from live webcam input.

AI Object Detection System – Detects and classifies multiple real-world objects in real time using a deep learning model.

Both projects demonstrate practical applications of Artificial Intelligence and Computer Vision using industry-standard libraries.

🧠 Technologies Used

Python 3.x

OpenCV

face_recognition (dlib-based)

YOLOv8 (Ultralytics)

NumPy

📂 Project Structure
AI_tasks/
│
├── Face_Recognition/
│   ├── face_recognition.py
│   ├── known_person.jpg
│   ├── requirements.txt
│   └── README.md
│
├── Object_Detection/
│   ├── object_detection.py
│   ├── requirements.txt
│   └── README.md
│
└── Main_README.md

👤 AI Face Recognition System
Description

The Face Recognition system identifies a known person by comparing live webcam facial features with a stored reference image. It uses facial encodings to match faces accurately.

Features

Real-time face detection using webcam

Face recognition using 128-D facial encodings

Displays name on detected face

Works in real time

How It Works

Loads a reference face image

Extracts facial features (encoding)

Captures live video

Compares detected face with stored encoding

Displays recognition result

How to Run
pip install -r requirements.txt
python face_recognition.py

📦 AI Object Detection System
Description

The Object Detection system uses the YOLOv8 deep learning model to detect and classify multiple objects in real time from webcam input.

Features

Real-time object detection

Supports multiple object classes

High speed and accuracy

Uses pre-trained YOLOv8 model

How It Works

Loads YOLOv8 pre-trained model

Captures live video

Detects objects in each frame

Draws bounding boxes and labels

How to Run
pip install -r requirements.txt
python object_detection.py

🎯 Applications

Security and surveillance systems

Smart attendance systems

AI-based monitoring systems

Autonomous systems and robotics

📌 Learning Outcomes

Understanding of Computer Vision fundamentals

Practical use of face recognition techniques

Hands-on experience with deep learning–based object detection

Working with real-time video processing

🚀 Future Enhancements

Multi-face recognition support

Database-based identity storage

Face recognition accuracy optimization

Web application deployment (Flask / Streamlit)
