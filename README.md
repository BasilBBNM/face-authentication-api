# Face Authentication API

Identity verification API that matches a live webcam capture against the face on an ID document, with blink-based liveness detection to confirm a real person is present.

## How it works

All endpoints are under `/face-verification`.

| Step | Endpoint | What it does |
|------|----------|--------------|
| 1 | `POST /extract-id-face` | Upload an ID image. RetinaFace confirms a face exists, then a `session_id` is returned. |
| 2 | `POST /liveness-check?session_id=...` | Upload webcam frames. A dlib 68-point landmark blink detector counts blinks; one blink confirms liveness. |
| 3 | `POST /verify?session_id=...` | Upload a live capture. Rejected unless liveness is confirmed; otherwise the live face is compared to the ID face with DeepFace and the result is returned. The session is then deleted. |

Error codes: `400` liveness not confirmed or unreadable image, `404` invalid session, `422` no face detected.

## Stack

Python, FastAPI, DeepFace (RetinaFace detector), dlib, OpenCV, NumPy

## Setup

```bash
git clone https://github.com/BasilBBNM/face-authentication-api.git
cd face-authentication-api
python -m venv venv
source venv/Scripts/activate   # Windows (Git Bash); use venv/bin/activate on Linux/macOS
pip install -r requirements.txt
```

`dlib` builds from source, so you need CMake and a C++ compiler (Visual Studio Build Tools on Windows).

Download the dlib landmarks model, extract it, and place `shape_predictor_68_face_landmarks.dat` in the project root. It isn't included in the repo.
http://dlib.net/files/shape_predictor_68_face_landmarks.dat.bz2

## Run

`main.py` exposes a router. Mount it in an app:

```python
# app.py
from fastapi import FastAPI
from main import router

app = FastAPI()
app.include_router(router)
```

```bash
uvicorn app:app --reload
```

Interactive docs are at `http://127.0.0.1:8000/docs`.

## Known limitations

- Blink-based liveness can be bypassed by video replay; there is no depth or texture anti-spoofing.
- Sessions are stored in memory with no expiry, so they are lost on restart and don't work across multiple workers.
- No authentication or rate limiting; run behind HTTPS and a gateway in production.
- Uploaded images are held in memory only and never written to disk by this module.
