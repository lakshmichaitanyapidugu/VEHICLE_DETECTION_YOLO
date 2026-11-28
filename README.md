# 🚦 SMART TRAFFIC AI
### AI-Powered Vehicle Detection, Tracking, Counting & Traffic Analytics


  **An Intelligent Traffic Video Analysis Platform Using YOLO and ByteTrack**

## 📌 Project Overview

SMART TRAFFIC AI is an AI-powered web-based traffic analytics platform developed to automate vehicle detection, tracking, counting, and traffic density analysis from uploaded road traffic videos.

Traditional traffic monitoring often requires manual observation and vehicle counting, which can be time-consuming and inefficient. This project explores how Artificial Intelligence and Computer Vision can simplify traffic analysis and provide meaningful insights into vehicle movement.

The platform uses **YOLO (You Only Look Once)** for vehicle detection and **ByteTrack** for multi-object tracking. Users can upload traffic videos, configure a virtual counting line at their preferred road position, and analyze vehicle movements through an interactive dashboard.

The system identifies vehicles, maintains their tracking IDs, counts vehicles crossing the configured line, and presents traffic statistics for analysis.

## 🎯 Problem Statement

Manual traffic monitoring makes it difficult to continuously observe vehicle movement, calculate traffic density, and maintain accurate vehicle counts.

There is a need for an automated solution that can:
- Detect vehicles from traffic footage.
- Track individual vehicles across video frames.
- Count vehicles crossing a specific road position.
- Analyze traffic movement and density.
- Present traffic information in an understandable format.

## 💡 Proposed Solution

SMART TRAFFIC AI provides a video-based traffic analysis solution using AI and computer vision.

The user uploads a traffic video, configures a virtual counting line, and starts the analysis. YOLO detects vehicles, ByteTrack tracks them across frames, and the system analyzes vehicle crossings to generate traffic statistics.

The results are presented through a centralized dashboard for easier monitoring and interpretation.

## ✨ Key Features

### 1. Traffic Video Upload
- Upload traffic videos through the web application.
- Analyze different road traffic scenarios.
- Use sample traffic videos for testing.

### 2. YOLO-Based Vehicle Detection
- Detect vehicles appearing in video frames.
- Identify vehicle categories supported by the detection model.
- Display detection results visually.

### 3. ByteTrack-Based Vehicle Tracking
- Track multiple vehicles across consecutive frames.
- Assign unique tracking IDs.
- Maintain vehicle identities during movement.

### 4. Configurable Virtual Counting Line
- Configure a virtual line at the required road position.
- Customize the counting position according to the traffic video.
- Detect vehicles crossing the configured line.

### 5. Automated Vehicle Counting
- Count vehicles crossing the virtual line.
- Use vehicle tracking to help prevent duplicate counting.
- Generate vehicle count statistics.

### 6. Traffic Density Analysis
- Analyze vehicle movement and traffic conditions.
- Present traffic density insights based on the implemented analysis.

### 7. Interactive Dashboard
- Display vehicle statistics.
- Visualize traffic analysis results.
- Provide a centralized traffic monitoring interface.

### 8. Video Records
- Maintain uploaded video records.
- Keep analysis-related information for future reference.

## ⚙️ How the System Works

```text
       USER
         |
         v
  Upload Traffic Video
         |
         v
    Video Processing
         |
         v
    YOLO Detection
         |
         v
   ByteTrack Tracking
         |
         v
 Virtual Line Configuration
         |
         v
    Vehicle Counting
         |
         v
 Traffic Density Analysis
         |
         v
 Interactive Dashboard
         |
         v
   Analysis Results
```

## 🛠️ Technology Stack

| Technology | Application |
|---|---|
| Python | AI and video processing |
| YOLO | Vehicle detection |
| ByteTrack | Multi-object tracking |
| OpenCV | Video frame processing |
| HTML | Web application structure |
| CSS | User interface styling |
| JavaScript | Frontend functionality |

## 🎬 Sample Input Video

A sample traffic video is provided to demonstrate the type of footage that can be uploaded and analyzed using the platform.

**Software Project – Sample Traffic Video**

[⬇️ Download Sample Traffic Video](sample-videos/traffic-sample.mp4)

### Testing Steps
1. Open the SMART TRAFFIC AI application.
2. Upload the sample traffic video.
3. Configure the virtual counting line.
4. Start the analysis.
5. Observe vehicle detection, tracking, counting, and traffic analytics.

## 📊 Expected Project Output

The platform is designed to provide:
- Detected vehicles with visual annotations.
- Unique vehicle tracking IDs.
- Vehicle crossing counts.
- Traffic density insights.
- Dashboard-based traffic statistics.

## 🌍 Real-World Applications

- Smart city traffic monitoring.
- Road traffic analysis.
- Vehicle flow measurement.
- Traffic density assessment.
- Transportation research.
- Intelligent transportation systems.

## 🔮 Future Enhancements

- Live CCTV camera integration.
- Real-time traffic monitoring.
- Multi-lane vehicle analysis.
- Traffic flow prediction using machine learning.
- Historical traffic analytics.
- Downloadable analysis reports.
- Integration with adaptive traffic signal systems.

---

## 🔌 Additional Project Experience – Previously Developed Hardware Prototype

Apart from the current software project, I have previously developed a separate **Intelligent Adaptive Traffic Signal Management Hardware Prototype**.

This project focuses on monitoring vehicle density and dynamically adjusting traffic signal duration according to traffic conditions.

It also includes red-light violation detection and captures and stores violation evidence separately.

### Hardware Project Highlights
- Vehicle density monitoring.
- Adaptive traffic signal timing.
- Dynamic traffic light control.
- Red-light violation detection.
- Violation evidence capture and storage.

### Hardware Components
- ESP32 / ESP32-CAM.
- Traffic signal LEDs.
- Camera-based vehicle monitoring.
- Associated processing and control components.

**Previous Hardware Project Demonstration:**

[⬇️ Download Hardware Project Demo](hardware-demos/hardware-project-demo.mp4)

*Note: This is a previously developed, independent hardware implementation. It is separate from the current software-based traffic analytics platform.*

---

## 👩‍💻 Project Details

| Field | Details |
|---|---|
| Project Name | SMART TRAFFIC AI |
| Repository | VEHICLE_DETECTION_YOLO |
| Domain | Artificial Intelligence & Computer Vision |
| Application | Traffic Video Analytics |
| Detection Model | YOLO |
| Tracking Algorithm | ByteTrack |
| Primary Objective | Automated Vehicle Detection and Traffic Analysis |

## 🚀 Project Vision

The vision of SMART TRAFFIC AI is to explore how Artificial Intelligence and Computer Vision can improve traditional traffic monitoring through automated vehicle detection, tracking, counting, and data-driven traffic analysis.

This project demonstrates the practical application of AI technologies in solving real-world transportation challenges.






## 🎬 Project Video Demonstrations

### 1. Software Module – Sample Traffic Video

Download the sample traffic video to test vehicle detection, tracking, counting, and traffic density analysis.

[⬇️ Download Sample Traffic Video](sample-videos/traffic-sample.mp4)

### 2. Previously Developed Hardware Project

A demonstration of my previously developed Intelligent Adaptive Traffic Signal Management hardware prototype.

[⬇️ Download Hardware Project Demo](hardware-demos/hardware-project-demo.mp4)
