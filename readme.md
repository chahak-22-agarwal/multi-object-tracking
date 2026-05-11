# Multi-Object Detection and Persistent ID Tracking in Sports Footage

## Project Overview
This project implements a Computer Vision pipeline for detecting and tracking multiple moving players in sports footage using YOLOv8 and ByteTrack. The system assigns persistent IDs to players across video frames and visualizes player movement trajectories.

The project was developed as part of an AI / Computer Vision assignment focused on real-world multi-object tracking challenges such as:
- Occlusion
- Motion blur
- Camera movement
- Similar-looking subjects
- Persistent identity tracking

---

# Features

✅ Multi-object player detection  
✅ Persistent ID tracking using ByteTrack  
✅ Bounding box visualization  
✅ Trajectory / movement line visualization  
✅ Real-time player count display  
✅ Annotated output video generation  

---

# Technologies Used

- Python
- YOLOv8 (Ultralytics)
- ByteTrack
- OpenCV
- Google Colab

---

# Model and Tracker

## Detection Model
YOLOv8n

## Tracking Algorithm
ByteTrack

---

# Project Pipeline

Input Video  
↓  
YOLOv8 Detection  
↓  
ByteTrack Tracking  
↓  
Persistent ID Assignment  
↓  
Trajectory Visualization  
↓  
Player Count Analytics  
↓  
Annotated Output Video  

---

# Installation

Install required libraries:

```bash
pip install ultralytics opencv-python supervision
```

---

# How to Run

1. Upload the sports video.
2. Run the tracking pipeline.
3. The system generates:
   - Bounding boxes
   - Persistent IDs
   - Trajectory lines
   - Player count overlay
4. Output video is saved automatically.

---

# Input Video

Public sports footage used from Pexels:

---

# Output Features

The generated output video contains:
- Player detection boxes
- Persistent tracking IDs
- Movement trajectory lines
- Real-time player count

---

# Challenges Faced

## ID Switching
During player overlap or collisions, IDs occasionally changed due to:
- Similar player appearance
- Fast movement
- Occlusion

## Camera Motion
Broadcast camera movement sometimes reduced tracking consistency.

## Small/Distant Objects
Far-away players occasionally produced weak detections.

---

# Improvements Attempted

- Confidence threshold tuning
- Persistent tracking configuration
- Trajectory history optimization

---

# Future Improvements

Possible future enhancements:
- DeepSORT integration
- Team classification
- Heatmap visualization
- Speed estimation
- Web dashboard deployment
- Real-time streaming support


#output video link :
https://drive.google.com/file/d/1m3acrX44ZKb2HYZ1dicjwvEMRrSGMv3k/view?usp=sharing


# Conclusion

This project successfully demonstrates a practical multi-object detection and tracking pipeline for sports analytics using YOLOv8 and ByteTrack. The system was capable of detecting players, maintaining persistent IDs, visualizing movement trajectories, and generating analytics overlays in real-world sports footage.
