#  Driver Drowsiness Detection System

## Overview

The Driver Drowsiness Detection System is a real-time computer vision application that monitors a driver's eye movements using a webcam and detects signs of drowsiness. The system uses MediaPipe Face Mesh to track facial landmarks and calculates the Eye Aspect Ratio (EAR) to determine whether the driver's eyes are closed for an extended period.

When drowsiness is detected, the system triggers both visual and audio alerts to help prevent accidents caused by fatigue.

---

## Features

* Real-time webcam monitoring
* Facial landmark detection using MediaPipe Face Mesh
* Eye Aspect Ratio (EAR) calculation
* Drowsiness detection based on eye closure duration
* Audio alarm alert
* Visual warning message
* Live EAR and counter display
* Eye landmark visualization

---

## Technologies Used

* Python
* OpenCV
* MediaPipe
* SciPy
* Pygame

---

## How It Works

1. Captures live video from the webcam.
2. Detects facial landmarks using MediaPipe Face Mesh.
3. Extracts eye landmark coordinates.
4. Calculates Eye Aspect Ratio (EAR).
5. Monitors consecutive frames where EAR falls below a predefined threshold.
6. Triggers an alarm and warning message when drowsiness is detected.

---

## Project Structure

driver-drowsiness-detection/

├── app.py

├── alarm.mp3

├── requirements.txt

├── README.md

└── screenshots/

---

## Installation

Clone the repository:

git clone https://github.com/radik-ha/driver-drowsiness-detection.git

Navigate to the project directory:

cd driver-drowsiness-detection

Install dependencies:

pip install -r requirements.txt

---

## Run the Application

python app.py

Press **Q** to quit the application.

---

## Parameters

| Parameter       | Value |
| --------------- | ----- |
| EAR Threshold   | 0.20  |
| Frame Threshold | 20    |

These values can be adjusted to improve detection accuracy.

---

## Output

The application displays:

* Eye Aspect Ratio (EAR)
* Counter value
* Driver status (AWAKE / DROWSY)
* Visual alert message
* Red warning border
* Audio alarm

---

## Future Improvements

* Yawn detection
* Head pose estimation
* Mobile application support
* Cloud deployment
* Driver monitoring dashboard
* Deep learning-based fatigue analysis

---

## Applications

* Smart vehicles
* Fleet management systems
* Transportation safety
* Driver assistance systems
* Research and education

---

## Author

Rathika S

Computer Vision | Artificial Intelligence | Machine Learning
