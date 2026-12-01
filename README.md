# Rasid – Eye of the Desert
### AI-Powered Drone-Based Search and Rescue System

---

## Launch Instructions

### Prerequisites

- Visual Studio Code installed on your machine
- Live Server extension installed in VS Code
- Internet connection for Firebase and external services

### Step 1 – Install VS Code

Download and install VS Code from the official website:

https://code.visualstudio.com/

### Step 2 – Install the Live Server Extension

1. Open VS Code.
2. Click the Extensions icon in the sidebar or press `Ctrl + Shift + X`.
3. Search for `Live Server`.
4. Click **Install** on the extension by **Ritwick Dey**.

### Step 3 – Run the Project

1. Open the project folder in VS Code.
2. Select `File → Open Folder` and choose the Rasid project folder.
3. Open `index.html`.
4. Right-click the file and select **Open with Live Server**.

Alternatively, click the **Go Live** button in the bottom status bar.

Your browser will open automatically at:

`http://127.0.0.1:5500/index.html`

### Notes

- Saved code changes automatically reload the browser.
- Make sure port 5500 is not blocked.
- An internet connection is required for Firebase and integrated external services.

---

## Abstract

**Rasid (Eye of the Desert)** is an integrated web-based system designed to support search and rescue operations in desert areas. It combines AI-based human detection, simulated drone surveillance using recorded aerial videos with GPS data, and a web platform for managing reports, volunteers, and rescue operations.

The main goal is to support search efforts, reduce the time required to locate missing individuals, and improve coordination among rescue teams.

---

## Problem Background

Search and rescue operations in desert regions face several challenges:

- Vast geographic areas
- Harsh environmental conditions
- Limited visual landmarks
- Time-consuming manual search processes

Traditional methods rely heavily on human observation, which can increase search time, cost, and risk. Rasid provides an AI-powered approach to support these operations.

---

## Proposed Solution

Rasid provides:

- Simulated aerial surveillance using recorded drone videos
- AI-powered human detection
- GPS-based location tracking using recorded flight data
- An integrated web platform for managing reports, volunteers, operation history, and team membership

The system analyzes video frames sequentially, detects potential human presence, and associates detections with GPS coordinates from the corresponding flight data to support search operations.

---

## Key Features

- AI-based human detection
- Frame-by-frame video analysis
- GPS coordinate association with detected objects
- Web platform for report and volunteer management
- Operation history tracking
- Team membership and mission management

---

## Technologies Used

- Artificial Intelligence and Computer Vision
- Video Processing
- GPS Data and Location Tracking
- HTML5
- CSS3
- JavaScript
- Firebase
- Leaflet Maps
- External Services Integration

---

## System Workflow

1. A recorded aerial video and its associated GPS data are loaded into the system.
2. The video frames are processed sequentially to simulate drone surveillance.
3. The AI model analyzes the frames to detect potential human presence.
4. Detected locations are associated with the corresponding GPS data.
5. Detection results are presented through the web platform to support search operations.
6. Reports, volunteers, teams, and missions are managed through the platform.
7. Operation activities and updates are stored in the system history.

---

## Future Enhancements

- Integration with physical drones to support actual field surveillance.
- Implementation of live video streaming and real-time detection.
- Improving AI detection performance under different environmental conditions.
- Developing a mobile application for field teams.
- Integration with official emergency response systems.

---

## Project Contribution

Rasid demonstrates how artificial intelligence, video analysis, GPS data, and an integrated web platform can support search and rescue operations in remote desert environments. It provides a structured approach to managing reports, coordinating volunteers, and supporting search activities.

---

## Developers

- Hussah Alotaibi
- Ruba Hadlaq
- Renad Alharthe
- Ghadah Alshaibani
- Shroog Alotaibi

### Supervised by

Dr. Khulood Alyahya