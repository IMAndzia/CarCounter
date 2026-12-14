# Real-Time Car Counter & Vehicle Tracking Pipeline

A computer vision pipeline that detects, tracks, and counts passing vehicles across a predefined boundary line in traffic footage using **YOLOv8**, **SORT (Simple Online and Realtime Tracking)**, and **OpenCV**.

## Features
- **Real-Time Vehicle Detection:** Uses Ultralytics `YOLOv8n` (optimized for CPU inference) to detect cars, trucks, buses, and motorbikes (`conf > 0.3`).
- **Region of Interest (ROI) Masking:** Applies a binary mask (`mask.png`) to focus inference strictly on active traffic lanes and reduce false positives.
- **Persistent Multi-Object Tracking:** Assigns unique tracking IDs to each vehicle across frames via the **SORT** algorithm (Kalman filters + Hungarian algorithm) so vehicles are never double-counted.
- **Boundary Line Counter:** Logs and increments the live vehicle count (`graphics.png` overlay) as each tracked center point crosses the virtual trigger line (`limits = [400, 297, 673, 297]`).
- **Deterministic Path Resolution & Clean Lifecycle:** Uses `pathlib.Path` anchored to `__file__` so assets resolve regardless of the terminal's current working directory, paired with frame validation and clean `q`-key exit handling.

## Tech Stack
- **Language:** Python 3.14
- **Object Detection:** Ultralytics YOLOv8 (`yolov8n.pt`)
- **Tracking:** SORT (`filterpy`, `scikit-image`, `lap` / `scipy`)
- **Computer Vision & UI:** OpenCV (`opencv-python`), `cvzone`, `numpy`
