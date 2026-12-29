# 🚦 Traffix AI

**Traffix AI** is a smart traffic light system that watches road camera videos, counts vehicles using AI, and decides when to turn traffic lights green or red to reduce traffic jams.

🌐 **Live Demo:** https://traffix-ai-production.up.railway.app

---

## ✨ What It Does
- **Watches 4 road directions** (North, South, East, West) at the same time.
- **Counts vehicles in real time** using YOLOv11 object detection.
- **Smart traffic lights** powered by a trained AI model (PPO reinforcement learning).
- **Live Map** showing traffic signals using free OpenStreetMap tiles.
- **Metrics Dashboard** showing vehicle count, queue length, wait time, and throughput.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    V["4 Traffic Videos\n(North, South, East, West)"] --> O["OpenCV\nFrame Reader"]
    O --> Y["YOLOv11\nVehicle Detection"]
    Y --> M["Traffic Metrics\n(Count, Queue, Density, Speed)"]
    M --> P["PPO AI Controller\n(Smart Signal Switching)"]
    P --> F["Flask Server\n(app.py)"]
    Y --> F
    F --> W["Web Dashboard\n(Live Video, Map & Charts)"]
```

---

## ⚙️ How It Works (Simple Steps)
1. **Input:** Plays 4 traffic camera videos (`videos/`).
2. **Detection:** YOLOv11 finds and counts cars, bikes, buses, and trucks.
3. **Decision:** The AI controller checks which lane has more traffic and switches the signal.
4. **Display:** Flask sends the live video feeds and stats to the web dashboard.

---

## 🛠️ Tech Used
- **Python & Flask** (web server)
- **YOLOv11 (Ultralytics)** (vehicle detection)
- **Stable-Baselines3 (PPO)** (AI traffic light controller)
- **OpenCV** (video processing)
- **OpenStreetMap + Leaflet** (interactive map)
- **Docker** (for easy cloud deployment)

---

## 🚀 How to Run on Your Computer

```bash
# 1. Clone this repository
git clone https://github.com/integralsss74/Traffix-AI.git
cd Traffix-AI

# 2. Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate   # On Windows
# source venv/bin/activate  # On Mac/Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the app
python app.py
```

Then open **http://127.0.0.1:5000** in your browser.

---

## 📁 Project Structure
- `app.py` — Main Flask server, YOLO detection, and AI signal controller
- `videos/` — Sample traffic videos for North, South, East, and West
- `templates/` — HTML page for the web dashboard
- `static/` — CSS styles and JavaScript (map, charts, camera viewer)
- `yolo11n.pt` — YOLOv11 vehicle detection model
- `ppo_traffic_final.zip` — Trained AI traffic light model
- `Dockerfile` — Setup file for deploying on Railway / cloud hosts
