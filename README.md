# BirdThreat AI: Predictive Crop Protection Platform

| | |
|---|---|
| **Project Name** | BirdThreat AI: Predictive Crop Protection Platform |
| **Hackathon** | EDII TN Hackathon (Web Hackathon 4.0) |
| **Organizer** | EDII TN (Govt. of Tamil Nadu) |
| **Hackathon URL** | [Event Page](https://editn.in/Web-Hackathon-Registration-4.0) |
| **Team Name** | Vahini |
| **Team Lead** | Divyanshu Patel |

## 🤖 About The Idea
**BirdThreat AI** is a predictive crop protection platform designed to limit crop yield losses caused by birds in rainfed farms. It uses Edge AI to detect threats instantly and forecast attacks, providing actionable schedules for deterrence without the need for nets or manual labor.

### 🚩 The Problem
- **Yield Loss**: Birds destroy 15-30% of sunflower/maize/jowar yields, costing farmers ₹10,000/acre annually.
- **Current Solutions**: Manual scouting is expensive, and nets are labor-intensive. 
- **Need**: A software solution for detection, forecasting, and deterrence that works offline.

### 💡 The Solution
1.  **Input**: Farmers upload crop field photos/videos via a Flutter/Streamlit app.
2.  **Detection**: **YOLOv8** detects birds/flocks in real-time with 95% accuracy.
3.  **Forecasting**: **LSTM model** predicts infestation risk over 7 days using IMD weather APIs + historical data.
4.  **Action**: Generates optimal deterrence alerts (sound timings/locations).

## 🚀 Key Innovations
-   **Edge AI**: Runs fully on-device via **TensorFlow Lite** (no internet needed).
-   **Generative AI**: Simulates "bird-free" yield scenarios for planning.
-   **Federated Learning**: Improves models anonymously from farmer uploads.
-   **AR Overlays**: Integrates Augmented Reality for precise field alerts.

## 🛠️ Technology Stack
-   **Frontend**: Flutter / Streamlit
-   **AI/ML**: YOLOv8, LSTM, TensorFlow Lite
-   **Data**: IMD Weather APIs
-   **Deployment**: Edge-Native (Android)

---
> *Protecting Tamil Nadu's rainfed farms with offline, predictive AI.*
