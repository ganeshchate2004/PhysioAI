# PhysioAI - AI Exercise Practice

PhysioAI is a real-time AI-powered physiotherapy exercise assistant that compares your body pose against reference yoga/exercise poses using your webcam. It provides live accuracy feedback and voice guidance to help you perform exercises correctly.

## Features

- Real-time pose detection using MediaPipe
- Live webcam feed with skeleton overlay and joint angle display
- Side-by-side comparison of reference pose and your practice
- Accuracy percentage and per-joint error feedback
- Voice feedback when you hold the correct pose
- Voice command support to switch between exercises
- Fullscreen practice mode
- 8 built-in exercise poses (Plank, Side Plank, Warrior II, Triangle, Forearm Stand, Camel, Forward Lunge Stretch, and more)

## Tech Stack

- **Frontend:** HTML, CSS, JavaScript, MediaPipe Pose (browser)
- **Backend:** Python, Flask, OpenCV, MediaPipe PoseLandmarker, NumPy

## Project Structure

```
PhysioAI/
├── backend/
│   ├── app.py                      # Flask API server
│   ├── pose_landmarker_lite.task   # MediaPipe pose model
│   └── requirements.txt           # Python dependencies
├── froentend/
│   ├── index.html                  # Main application page
│   └── images/                     # Reference pose images
└── README.md
```

## Prerequisites

- Python 3.10 or higher
- A webcam
- A modern web browser (Chrome recommended)

## Installation & Setup

### 1. Clone the repository

```bash
git clone <repository-url>
cd PhysioAI
```

### 2. Download the MediaPipe Pose Model

Download the pose landmarker model and place it in the `backend/` folder:

```bash
cd backend
curl -L -o pose_landmarker_lite.task "https://storage.googleapis.com/mediapipe-models/pose_landmarker/pose_landmarker_lite/float16/latest/pose_landmarker_lite.task"
```

### 3. Install Python Dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the Backend Server

```bash
python app.py
```

The Flask API will start at `http://127.0.0.1:5000`.

### 5. Open the Frontend

Open `froentend/index.html` in your browser. You can either:

- Open the file directly in Chrome
- Use VS Code Live Server extension
- Or serve it with Python:

```bash
cd froentend
python -m http.server 8080
```

Then open `http://localhost:8080` in your browser.

## How to Use

1. Open the app in your browser and allow camera access.
2. Select an exercise pose from the gallery.
3. The reference pose appears on the left, your live webcam feed on the right.
4. Match the reference pose — the app shows your accuracy percentage in real-time.
5. Joint-level feedback (Left Arm, Right Arm, Left Leg, Right Leg) shows how many degrees off you are.
6. Hold the correct pose (75%+ accuracy) for 3 seconds to hear voice confirmation.
7. Use the dropdown or voice commands to switch exercises.
8. Click "Back to Home" to return to the exercise gallery.

## API Endpoint

### `POST /check_live_pose`

Compares a reference pose image with a live camera frame.

**Request:** `multipart/form-data`
- `reference` — reference pose image file
- `frame` — webcam frame image file

**Response:**
```json
{
  "accuracy": 85,
  "status": "Correct Pose",
  "feedback": [
    { "joint": "left_arm", "difference": 18 }
  ]
}
```

## Troubleshooting

- **Server Error:** Make sure the backend is running at `http://127.0.0.1:5000` and the `pose_landmarker_lite.task` model file exists in the `backend/` folder.
- **Pose not detected:** Ensure your full body is visible in the webcam frame and there is adequate lighting.
- **Camera not working:** Allow camera permissions in your browser when prompted.
