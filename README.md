# Real-Time Car Counter

A computer vision project built in Python that detects, tracks, and counts vehicles crossing a designated line in video footage. 

*Built while following Murtaza's Workshop's Object Detection 101 series, with custom environment configurations and model optimizations for CPU-only hardware.*

## Features
* **Object Detection:** Uses YOLOv8 (`ultralytics`) to identify vehicles in video frames.
* **Multi-Object Tracking:** Implements the SORT algorithm (`sort.py`) to assign persistent tracking IDs to moving cars.
* **Region Masking & Counting:** Uses a custom mask (`mask.png`) to focus on the road area and increments the counter when a vehicle's center crosses the virtual counting line, displaying the live tally on a custom graphic overlay (`graphics.png`).

## Tech Stack
* **Language:** Python 
* **Computer Vision & Detection:** OpenCV (`opencv-python`), `ultralytics` (YOLOv8), `cvzone`
* **Tracking & Math:** `filterpy`, `scikit-image`, `numpy`
