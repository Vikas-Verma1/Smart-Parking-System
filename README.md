# 🚗 AI-Powered Smart Parking System

An intelligent, computer vision-based parking management system designed to monitor multiple parking zones using a single dashboard. Instead of relying on expensive, hardware-heavy ground sensors, this system uses existing CCTV camera feeds and AI to detect vehicle occupancy, manage billing, and send real-time security alerts.

Built for scalability, efficiency, and real-time monitoring.

## ✨ Key Features


* **🎥 Real-Time Detection:** Utilizes the lightweight YOLOv8 Nano model for fast, edge-friendly vehicle detection.

* **🏢 Multi-Floor / Zone Management:** Easily switch between different camera feeds and slot configurations (e.g., "Ground Floor", "Basement") from a single dashboard.

* **🚨 Smart Security Alerts:** Automatically sends **Telegram notifications** to security personnel if a car parks incorrectly (takes up two slots) or overstays its booked time.

* **🧾 Automated Billing:** Generates downloadable, professional PDF receipts with scannable barcodes when a parking session ends.

* **📊 Live Analytics & Export:** Features a live dashboard with Chart.js and allows exporting daily history to Excel (`.xlsx`).

* **🖌️ Custom Slot Mapping:** Administrators can dynamically draw parking slot boundaries (polygons) directly over the video feed using the web interface.


## 🛠️ Tech Stack

* **Backend:** Python 3.10+, FastAPI (for async video streaming and REST APIs), Uvicorn.

* **Computer Vision & AI:** OpenCV (`cv2`), Ultralytics (YOLOv8n), Shapely (for geometric overlap logic).

* **Frontend:** Vanilla HTML5, CSS3, JavaScript, Chart.js.

* **Database:** SQLite (for robust history logging), JSON (for saving dynamic slot coordinates).

* **Integrations:** Telegram Bot API (Alerts), ReportLab & Python-Barcode (Invoicing), Pandas & Openpyxl (Excel Export).

---

## 📁 Project Structure

```text
├── backend.py            # Main FastAPI server and AI logic
├── alerts.py             # Telegram alert handling
├── database.py           # SQLite database operations for history
├── invoice_generator.py  # PDF receipt generation logic
├── *.html                # Frontend dashboard files
├── .env.example          # Template for API keys
├── requirements.txt      # Python dependencies
└── temp_samplek.mp4      # Sample video for testing

```
## 🚀 Installation & Setup

Follow these steps to run the project on your local machine.

### 1. Clone the Repository

```bash
git clone [https://github.com/Vikas-Verma1/Smart-Parking-System.git](https://github.com/Vikas-Verma1/Smart-Parking-System.git)

cd Smart-Parking-System
```


### How to Run the Project

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

# Activate it (Windows)

```bash
- .\venv\Scripts\activate
```

# Activate it (Mac/Linux)

```bash
- source venv/bin/activate
```

### 3. Install Dependencies

```bash
- pip install -r requirements.txt
```

### 4. Environment Variables (API Keys)

```bash
- TELEGRAM_BOT_TOKEN="your_bot_token_from_botfather"
- TELEGRAM_CHAT_ID="your_target_chat_id"
```

### 🏃‍♂️ How to Run

```bash
- python backend.py
```

### 🔑 Default Credentials

- Role: Owner
```bash
- Username: admin

- Password: admin123
```


### 🖥️ Usage Guide

- Log in as the Owner.

- pload a Video (you can use the included temp_samplek.mp4 for testing).

- Draw Slots: Click 4 points on the video feed to draw a polygon representing a parking spot.

- Tip: Right-click inside a drawn slot to mark it as "Reserved" (Turns Blue).

- Start Dashboard: Click "Start Dashboard" to begin the AI detection and see real-time analytics!