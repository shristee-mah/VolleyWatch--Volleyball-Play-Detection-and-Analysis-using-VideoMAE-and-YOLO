# VolleyWatch 🏐
**Volleyball Play Detection and Analysis using VideoMAE and YOLO**

**Technologies:** Python, PyTorch, Y

## Project Overview

**VolleyWatch** is an interactive web application and two-stage deep learning pipeline built to automatically detect, analyze, and visualize volleyball match statistics. It takes raw match videos, generates annotated clips, extracts frame-wise statistics to CSV, and provides actionable coaching feedback coupled with graphical analysis via an AI assistant API.
<video controls src="inputvideo1.mp4" title="Input Video"></video>

*(Note: The match video used in this demonstration was sourced from YouTube.)*

- **Two-Stage Detection System:** Developed a system to detect game states (play, no-play, serve) using a fine-tuned VideoMAE model and key actions (spike, block, serve, ball) using YOLO segmentation.
<video controls src="outputannotated_video.mp4" title="Output Annotated Video"></video>

- **Interactive Web App:** Built an interactive web app named VolleyWatch using a JavaScript and Python backend that takes match videos, generates annotated clips, extracts frame-wise stats to CSV, and provides coaching feedback with graphical analysis via an AI assistant API.
![alt text](matchstats.png)
![alt text](<actionsgraph.png>)
