Drowsiness Detection System

A real-time drowsiness detection system built with Python, OpenCV, and Mediapipe. It monitors eye closure and head position to detect driver fatigue and triggers alerts to help prevent accidents.

Features

Real-time face and eye detection

Eye Aspect Ratio (EAR)–based drowsiness detection

Head pose estimation to track nodding or head drop

Sound or visual alerts when drowsiness is detected

Works with a standard webcam

Tech Stack

Python

OpenCV

Mediapipe

NumPy

Installation

Clone this repository:

git clone https://github.com/puneetsai555/drowsiness-detection-system.git
cd drowsiness-detection-system


Install dependencies:

pip install opencv-python mediapipe numpy pygame


Run the project:

python drowsiness_detection.py

Usage

Run the script with your webcam connected.

The system continuously monitors your eyes and head movement.

If drowsiness is detected, you’ll get an alert (sound or pop-up).

Future Improvements

Mobile app integration

More advanced alerts (vibration, connected devices)

Machine learning model for more accurate detection

License

This project is open-source. You can use and modify it for educational purposes.
