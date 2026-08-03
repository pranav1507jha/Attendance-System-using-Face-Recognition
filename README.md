<div align="center">

# 🤖 FaceLogAI

### AI-Powered Face Recognition Attendance System

*Real-time attendance tracking powered by Java, Spring Boot, and OpenCV (JavaCV).*

<img src="https://img.shields.io/badge/Build-Success-brightgreen" />
<img src="https://img.shields.io/badge/SpringBoot-3.x-blue" />
<img src="https://img.shields.io/badge/OpenCV-JavaCV-orange" />

</div>

---

## 🧠 Overview

**FaceLogAI** is an intelligent attendance system that replaces manual sign-ins with real-time face detection and recognition. Built on **Java**, **Spring Boot**, and **OpenCV (via JavaCV)**, it allows users to capture training images, build recognition models, and mark attendance — either through a live webcam feed or a simple image upload — all exposed through clean RESTful APIs.

---

## 🚀 Tech Stack

| Technology | Purpose |
|---|---|
| **Java 8+** | Core programming language |
| **Spring Boot** | Backend RESTful API framework |
| **OpenCV (JavaCV)** | Face detection and recognition engine |
| **MySQL** | Attendance and user data storage |
| **Maven** | Build and dependency management |
| **STS / IntelliJ** | Recommended development IDE |

---

## ✨ Features

- 🎥 **Real-time face recognition** via webcam
- 📸 **Attendance marking** from uploaded images
- 🧠 **Model training** using HaarCascade and LBPH algorithms
- ⚠️ **Duplicate prevention** — one attendance entry per user, per day
- 📤 **Image management** — upload and manage user/menu images
- 📂 **Data cleanup** — clear training images for specific users on demand
- 🔒 **Modular, clean architecture** built for extensibility

---

## ⚙️ API Reference

| Endpoint | Method | Description |
|---|---|---|
| `/api/face/capture/{userId}/{numImages}` | `GET` | Capture training images for a user |
| `/api/face/train` | `GET` | Train the face recognition model |
| `/api/face/mark-attendance` | `GET` | Mark attendance via live webcam |
| `/api/face/mark-attendance-from-image` | `POST` | Mark attendance from an uploaded image |
| `/api/face/clear-images/{userId}` | `GET` | Clear training images for a user |
| `/api/face/upload-menu-image/{userId}` | `POST` | Upload a menu image for a user |
| `/api/face/menu-images/{userId}/view/{imageName}` | `GET` | View a user's uploaded menu image |

---

## 📦 Setup Instructions

### 1. Clone the Repository
```bash
git clone https://github.com/scanurag/FaceLogAI.git
cd FaceLogAI
```

### 2. Configure the Database
Set up a MySQL database and update your connection details in `application.properties`.

### 3. Build and Run
```bash
mvn clean install
mvn spring-boot:run
```

The API will be available at `http://localhost:8080` (or your configured port).

---

## 🤝 Contributing

⭐ **Star this repo** if you find it useful!

Contributions are welcome — feel free to submit pull requests, report issues, or suggest new features. 🚀

</div>