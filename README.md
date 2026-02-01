# 🚦 Traffic Monitoring System

A **Django-based Intelligent Traffic Monitoring System** that uses **YOLOv8** for vehicle detection and traffic analysis.  
The system processes images or video frames to detect vehicles and can be extended for traffic density estimation, vehicle counting, and smart traffic signal logic.

---

## 📌 Features

- 🚗 Vehicle detection using **YOLOv8**
- 🧠 Intelligent traffic analysis pipeline
- 🖼️ Frame extraction and processing
- 🌐 Web interface powered by **Django**
- 💾 SQLite database for local development
- 🔌 Modular and extensible code structure

---

## 🛠️ Tech Stack

- **Backend:** Python, Django  
- **Computer Vision:** YOLOv8 (Ultralytics), OpenCV  
- **ML Framework:** PyTorch  
- **Database:** SQLite  
- **Frontend:** Django Templates (can be extended)

---

## 📁 Project Structure

```
Traffic_Monitoring/
│
├── intelligent_traffic_monitoring/ # Main Django project
├── traffic_app/ # Core application logic
│ ├── processing/ # YOLO & frame processing
│ │ ├── extract_frames.py
│ │ └── yolo_detect.py
│ ├── views.py
│ └── urls.py
│
├── media/ # Uploaded media files
├── docs/ # Documentation
├── scripts/ # Utility scripts
│
├── yolov8n.pt # YOLOv8 model
├── db.sqlite3 # SQLite database
├── manage.py # Django entry point
├── requirements.txt # Python dependencies
└── README.md
```
---

## ⚙️ Setup Instructions (Local)

### 1️⃣ Clone the Repository
```
git clone <your-repo-url>
cd Traffic_Monitoring
```
### 2️⃣ Create and Activate Virtual Environment

Windows (PowerShell):
```
python -m venv venv
.\venv\Scripts\Activate
```
### 3️⃣ Install Dependencies
```
pip install -r requirements.txt
```
If YOLO dependencies fail:
```
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cpu
pip install ultralytics
```
### 4️⃣ Run Database Migrations
```
python manage.py migrate
```
### 5️⃣ Start the Development Server
```
python manage.py runserver
```
Open in browser:
```
http://127.0.0.1:8000/
```
---

## 🧪 How It Works

- User uploads an image or video
- Frames are extracted and sampled
- YOLOv8 detects vehicles in each frame
- Results are processed and returned via Django views
- Output can be visualized or stored for analysis

---

## 🚀 Future Enhancements

- 📊 Vehicle count per lane
- ⏱️ Traffic density analysis
- 🚦 Smart signal timing logic
- 📹 Live webcam/video stream support
- 📈 Dashboard with charts and analytics
- 🌍 Deployment to cloud (Render / AWS / Railway)
