# Smart Home Surveillance System with Fall Detection

A real-time home surveillance system that detects falls using pose estimation, identifies people via face recognition, sends email alerts, and records video clips — all through a web-based dashboard.

## Features

- **Real-Time Fall Detection** — Uses MediaPipe Pose Landmarker to analyze body posture and detect falls
- **Fall Confirmation** — 15-second "I'm OK" cancellation window before sending alerts
- **Email Alerts** — Sends Gmail notifications with fall snapshot images (5-min cooldown)
- **Face Recognition** — Identifies who fell using the `face_recognition` library (dlib-based)
- **Video Recording** — Automatically saves 10s before + 10s after a fall event as MP4 clips
- **Alert History** — All events logged to MongoDB with status tracking (pending/alerted/cancelled)
- **Adjustable Sensitivity** — Tune fall detection threshold and alert timer in real-time via the UI
- **IP Camera Support** — Works with local webcam or IP cameras (MJPEG streams)
- **Web Dashboard** — Single-page interface with live video feed, controls, settings, and history

## Project Structure

```
smart_home/
├── app.py                  # Flask server, API routes, detection loop
├── fall_detector.py        # MediaPipe pose estimation & fall detection
├── camera.py               # Webcam / IP camera frame capture
├── alert_system.py         # Gmail SMTP email alerts
├── database.py             # MongoDB persistence layer
├── face_recognizer.py      # Face encoding, storage & matching
├── video_recorder.py       # Ring-buffer video clip recorder
├── pose_landmarker.task    # MediaPipe pose model file
├── .env                    # Email credentials & MongoDB config
├── templates/
│   └── index.html          # Web dashboard
├── static/
│   └── css/
│       └── style.css       # Dashboard styles
├── known_faces/            # Registered face images (name.jpg)
└── recordings/             # Saved fall video clips
```

## Prerequisites

- Python 3.10+
- MongoDB running locally (or remote via `MONGO_URI`)
- dlib (required by `face_recognition`)

## Installation

1. **Clone the repository:**
   ```bash
   git clone <repo-url>
   cd smart_home
   ```

2. **Install dependencies:**
   ```bash
   pip install flask opencv-python mediapipe face_recognition pymongo python-dotenv requests numpy
   ```

3. **Download the MediaPipe pose model** (if not already present):
   ```bash
   curl -o pose_landmarker.task https://storage.googleapis.com/mediapipe-models/pose_landmarker/pose_landmarker_lite/float16/latest/pose_landmarker_lite.task
   ```

4. **Configure environment variables** — create a `.env` file:
   ```
   ALERT_EMAIL=your_gmail@gmail.com
   RECEIVER_EMAIL=recipient@example.com
   EMAIL_PASSWORD=your_gmail_app_password
   ```
   > To get a Gmail app password: Google Account → Security → 2-Step Verification → App passwords

5. **Start MongoDB:**
   ```bash
   mongod
   ```

6. **Run the application:**
   ```bash
   python3 app.py
   ```

7. **Open the dashboard:**
   ```
   http://localhost:5002
   ```

## Usage

1. Click **Start Local Camera** (or enter an IP camera URL and click **Start IP Camera**)
2. The system begins detecting poses and monitoring for falls
3. **Register faces** — Upload a photo or capture from live camera to identify people
4. **Adjust settings** — Use the sliders to tune fall sensitivity and alert timer
5. When a fall is detected:
   - A confirmation banner appears with a 15-second countdown
   - Click **"I'm OK"** to cancel the alert
   - If no response, an email alert is sent with a snapshot
   - A video clip (10s before + 10s after) is saved automatically
6. View past events in the **Alert History** table

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | Dashboard |
| `GET` | `/video_feed` | MJPEG video stream |
| `POST` | `/api/start` | Start with local webcam |
| `POST` | `/api/start/<ip_camera_url>` | Start with IP camera |
| `POST` | `/api/stop` | Stop the system |
| `GET` | `/api/status` | System status, fall state, identified person |
| `POST` | `/api/cancel_alert` | Cancel pending alert ("I'm OK") |
| `GET` | `/api/settings` | Get detection settings |
| `POST` | `/api/settings` | Update threshold and timer |
| `GET` | `/api/history` | Last 50 fall events |
| `POST` | `/api/register_face` | Register a face (name + optional image) |
| `GET` | `/recordings/<filename>` | Serve recorded video clips |

## Configuration

### Environment Variables (`.env`)

| Variable | Description | Default |
|----------|-------------|---------|
| `ALERT_EMAIL` | Gmail sender address | *(required)* |
| `RECEIVER_EMAIL` | Alert recipient address | *(required)* |
| `EMAIL_PASSWORD` | Gmail app password | *(required)* |
| `MONGO_URI` | MongoDB connection string | `mongodb://localhost:27017` |
| `MONGO_DB` | Database name | `smart_home` |

### Detection Settings (adjustable via UI)

| Setting | Default | Range | Description |
|---------|---------|-------|-------------|
| Fall Sensitivity | 0.20 | 0.05–0.50 | Body height ratio threshold (lower = more sensitive) |
| Alert Timer | 15s | 5–120s | Seconds of sustained fall before triggering alert |

## Tech Stack

- **Backend:** Flask, Python 3
- **Pose Estimation:** MediaPipe Pose Landmarker
- **Face Recognition:** face_recognition (dlib)
- **Video Processing:** OpenCV
- **Database:** MongoDB (pymongo)
- **Frontend:** HTML, CSS, JavaScript (vanilla)
- **Email:** Gmail SMTP with app passwords

## How Fall Detection Works

1. MediaPipe extracts 33 body landmarks from each video frame
2. The vertical distance between shoulders and ankles is calculated
3. If the body height ratio falls below the threshold (default 0.2), a fall is detected
4. A 5-frame rolling history smooths out false positives
5. After the configured timer expires with a sustained fall, the alert process begins
6. The user gets a 15-second confirmation window before the email is sent

## License

This project is for educational and personal use.
