# AI-Based-Smart-Traffic-Monitoring-and-Management-System
Sem-5 University Project

# 🚦 AI-Based Smart Traffic Monitoring and Management System  

[![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)](https://www.python.org/)  
[![YOLOv8](https://img.shields.io/badge/YOLOv8-Object%20Detection-red?logo=opencv)](https://github.com/ultralytics/ultralytics)  
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green?logo=opencv)](https://opencv.org/)  
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)  
[![Status](https://img.shields.io/badge/Status-Active-success)]()  

> An **AI-powered real-time traffic monitoring & management system** using **YOLOv8**, **Computer Vision**, and **IoT** to dynamically optimize traffic signal timings, reduce congestion, and prioritize emergency vehicles.

---

## 📜 Table of Contents  
1. [Overview](#-overview)  
2. [Features](#-features)  
3. [Tech Stack](#-tech-stack)  
4. [System Architecture](#-system-architecture)  
5. [Setup Instructions](#-setup-instructions)  
6. [Usage](#-usage)  
7. [Future Enhancements](#-future-enhancements)  
8. [Contributors](#-contributors)  
9. [License](#-license)  

---

## 📖 Overview  
Traffic congestion is one of the biggest urban challenges. Static signal systems fail to adapt to real-time conditions, leading to longer wait times, fuel wastage, and higher pollution levels.  

Our system **detects, counts, and classifies vehicles in real-time** using **YOLOv8 object detection**, processes lane-wise density, and dynamically adjusts traffic signal timings.  
It can **detect emergency vehicles** and give them priority clearance — making intersections smarter, safer, and more efficient.

---

## ✨ Features  
✅ Real-time vehicle detection & classification using **YOLOv8**  
✅ Lane-wise congestion measurement  
✅ Dynamic green-light duration allocation  
✅ Priority clearance for emergency vehicles 🚑🚓🚒  
✅ Multi-camera support for different lanes  
✅ Low-latency inference on **Jetson Nano** or local GPU  
✅ Live monitoring dashboard (optional)  

---

## 🛠 Tech Stack  
**AI/ML:** YOLOv8, Ultralytics, PyTorch  
**Computer Vision:** OpenCV, NumPy  
**Backend:** Python, Flask / FastAPI  
**IoT Hardware:** Jetson Nano, Arduino / Raspberry Pi  
**Database:** SQLite / Firebase (optional)  
**Visualization:** Power BI / Web Dashboard  

---

## 📊 System Architecture  
```plaintext
[Camera Feeds] 
     ↓
[YOLOv8 Detection & Classification]
     ↓
[Traffic Density Analysis Algorithm]
     ↓
[Signal Timing Decision Engine]
     ↓
[IoT Signal Controller]
     ↓
[Traffic Lights]

