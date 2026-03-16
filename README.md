# AI-Based Online Exam Proctoring System

## Overview

The AI-Based Online Exam Proctoring System is a computer vision–based application designed to monitor candidates during online examinations. The system uses a webcam and machine learning techniques to detect suspicious behaviour and maintain exam integrity.

The application performs real-time monitoring by analysing facial movements, eye gaze direction, head pose, and the presence of multiple people in the camera frame.

---

## Features

* Real-time face detection
* Eye gaze tracking
* Head movement monitoring
* Distance estimation from the camera
* Multiple face detection
* Spoof face detection
* Suspicious activity alerts

---

## Technologies Used

* Python
* OpenCV
* Dlib
* YOLO Object Detection
* NumPy
* Computer Vision Techniques

---

## Project Structure

```
Proctoriong-App
│
├ Code
│   ├ main.py
│   ├ models
│   │   ├ yolov3.cfg
│   │   ├ classes.TXT
│   │   └ download_models.txt
│   ├ student_db
│   └ utilities
│
├ Documentation
│   ├ face_detection.png
│   ├ eye_tracking.png
│   ├ head_movement.png
│   ├ multiple_faces.png
│   ├ alert.png
│   └ proctoring_app_installation_guide.pdf
│
├ README.md
├ requirements.txt
└ .gitignore
```

---

## Download Required Model Files

Some required model files exceed GitHub's file size limits and are hosted externally.

Download them from Google Drive:

https://drive.google.com/drive/folders/1K804V3JGZ5MlM2O7XF-jkjPfpbZANOEf?usp=sharing

After downloading, place them inside:

```
Code/models
```

Required files:

```
yolov3.weights
shape_predictor_68_face_landmarks.dat
```

---

## Installation

Clone the repository:

```
git clone https://github.com/SriramKrishnamurthi12/Proctoriong-App.git
```

Navigate into the project folder:

```
cd Proctoriong-App
```

Create a Python environment using Anaconda:

```
conda create -n proctoring_env python=3.7
```

Activate the environment:

```
conda activate proctoring_env
```

Install dependencies:

```
conda install -c conda-forge dlib
pip install -r requirements.txt
```

---

## Running the Application

1. Download the required model files and place them in `Code/models`.
2. Add a candidate face image to:

```
Code/student_db
```

3. Rename the image using the candidate’s name.

Example:

```
Sriram.jpg
```

4. Run the application:

```
python main.py
```

Ensure that your webcam is connected before running the system.


---

## Installation Guide

A detailed installation guide is available in the repository:

```
Documentation/proctoring_app_installation_guide.pdf
```

---

## Future Improvements

* Improved gaze tracking accuracy
* Mobile phone detection during exams
* Voice detection for cheating prevention
* Integration with online exam platforms

---

## Author

Sriram Krishnamurthi

---

## License

This project is developed for academic and educational purposes.
