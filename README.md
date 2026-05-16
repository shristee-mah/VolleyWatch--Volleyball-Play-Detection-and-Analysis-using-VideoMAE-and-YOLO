# VolleyWatch 🏐
**Volleyball Play Detection and Analysis using VideoMAE and YOLO**

**Technologies:** Python, PyTorch, YOLOv6, VideoMAE, matplotlib, Seaborn

## Project Overview

**VolleyWatch** is an interactive web application and two-stage deep learning pipeline built to automatically detect, analyze, and visualize volleyball match statistics. It takes raw match videos, generates annotated clips, extracts frame-wise statistics to CSV, and provides actionable coaching feedback coupled with graphical analysis via an AI assistant API.
[**Watch Input Video**](inputvideo1.mp4)

*(Note: The match video used in this demonstration was sourced from YouTube.)*

- **Two-Stage Detection System:** Developed a system to detect game states (play, no-play, serve) using a fine-tuned VideoMAE model and key actions (spike, block, serve, ball) using YOLO segmentation.
[**Watch Output Annotated Video**](outputannotated_video.mp4)

- **Interactive Web App:** Built an interactive web app named VolleyWatch using a JavaScript and Python backend that takes match videos, generates annotated clips, extracts frame-wise stats to CSV, and provides coaching feedback with graphical analysis via an AI assistant API.
![alt text](matchstats.png)
![alt text](<actionsgraph.png>)
