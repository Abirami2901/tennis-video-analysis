# 🎾 Vision-Based Tennis Analytics  
### Tracking Ball, Players, and Court in Real-World Coordinates

This project focuses on building a **vision-based tennis analytics system** using
computer vision and deep learning techniques to analyze tennis match videos.
The system detects key entities such as the **tennis ball, players, net, and court**
and visualizes ball trajectories to support performance analysis.

The work was carried out as part of a real-world sports analytics initiative
integrated with the **Champinu** tennis analysis platform.

---

## 📌 Project Overview
The goal of this project is to enable **real-time video analysis of tennis matches**
to extract actionable insights for players and coaches.

Key objectives:
- Detect and track tennis ball, players, and court elements
- Visualize ball trajectories across frames
- Support performance and strategy analysis
- Enable near real-time processing for match insights

---

## 🧠 Key Focus Areas
- High detection accuracy for fast-moving objects (especially the ball)
- Real-time or near real-time processing speed
- Cost-effective and scalable analytics pipeline
- Practical deployment constraints (GPU, inference speed)

---

## 🛠 Tools & Technologies

### Languages & Frameworks
- **Python**
- **PyTorch**
- **Ultralytics YOLO**
- **OpenCV**
- **FFmpeg**

### Platforms & Utilities
- **Google Colab (T4 GPU)** – model training and experimentation
- **Google Drive** – dataset storage and management
- **CVAT Online** – frame-wise annotation
- **Roboflow** – initial dataset sourcing

---

## 📂 Data Gathering & Annotation

### Data Collection
- Started with publicly available datasets
- Later incorporated **custom tennis match videos** provided for realistic training
- Idle/non-rally segments were trimmed using FFmpeg to reduce noise and computation

### Annotation Details
- Annotation tool: CVAT Online
- Objects annotated:
  - Tennis ball
  - Players
  - Net
- Annotation type:
  - Bounding boxes
  - Frame-wise labeling
- Final dataset:
  - ~800 high-quality annotated frames

---

## 🤖 Models Explored

Several models were evaluated to balance accuracy and real-time performance:

- **YOLOv8n**  
  Lightweight and fast; used for initial ball, player, and net detection

- **YOLOv11s**  
  Improved accuracy; used for enhanced detection in complex scenes

- **YOLOv11x**  
  High-capacity model; explored for challenging scenarios

- **YOLOv8-Pose**  
  Used for player keypoint detection and court line estimation

- **LETR**  
  Considered for court line detection but dropped due to GPU limitations

---

## 🎯 Detection & Ball Trajectory Pipeline

The detection and tracking pipeline includes:
- Loading a custom-trained YOLO model
- Processing video frame-by-frame using OpenCV
- Drawing bounding boxes with labels and confidence scores
- Tracking the **ball’s center point across frames**
- Visualizing the ball’s trajectory
- Saving the annotated output as a new video for analysis

This enables clear visualization of ball movement patterns during rallies.

---

## 📽 Project Demo
The project produces:
- Annotated match videos
- Bounding boxes for detected objects
- Trajectory overlays for the tennis ball

These outputs support post-match analysis and performance review.

---

## ✅ Outcomes & Learnings
- Successfully detected fast-moving tennis balls in real match footage
- Built a complete end-to-end computer vision pipeline
- Balanced model accuracy with inference speed
- Gained hands-on experience with real-world data constraints
- Strengthened understanding of sports analytics using deep learning

---

## 🔮 Future Improvements
- Improved court line detection and homography mapping
- Real-world coordinate conversion for precise landing prediction
- Enhanced tracking stability during occlusions
- Integration with additional analytics features in the Champinu app

---

## 👩‍💻 Author
**Abirami V**  
MCA Graduate | Data Analytics | Machine Learning | Computer Vision  

🔗 GitHub: https://github.com/Abirami2901  
🔗 LinkedIn: http://www.linkedin.com/in/abirami-v-3513b0290  

---

⭐ If you find this project interesting, feel free to star the repository.
