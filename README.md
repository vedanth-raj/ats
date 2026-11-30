# Face Recognition Attendance System

A web-based attendance system that identifies employees from a live camera image and records check-in and check-out automatically. A **Node.js/Express** web server is integrated with a **Python face-recognition engine** (dlib / `face_recognition`).

## How it works

```
Browser (camera, WebRTC)
        │  photo
        ▼
Node.js / Express API ──spawn──► Python engine (face_recognition + dlib)
        │                              │ 1. detect the face (exactly one face per photo)
        │                              │ 2. compute a 128-number face encoding
        │                              │ 3. compare with registered encodings (Euclidean distance)
        │ ◄────── JSON result ─────────┘ 4. match if distance ≤ 0.4, otherwise "unknown"
        ▼
Attendance service → check-in / check-out record → Admin dashboard
```

- **Registration:** each employee is enrolled with one or more photos. Each photo becomes a face encoding, stored locally.
- **Verification:** a new photo is encoded and compared with every registered encoding. Confidence = `1 − distance`.
- **Threshold:** the match tolerance was tightened from **0.6 to 0.4** to stop false matches. Faces that don't match come back as **"Unknown person"** instead of the closest employee.
- **Fallback:** attendance can also be marked manually by employee ID.

## Features

- Employee registration with camera capture or photo upload
- Face-recognition check-in and check-out, plus a manual ID fallback
- Admin dashboard: statistics, logs, configuration, health status
- REST API (see below)
- Security basics: Helmet security headers, API rate limiting, input validation, central error handling

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Node.js, Express, Multer (uploads), Helmet, express-rate-limit, Morgan |
| Face engine | Python, `face_recognition` (dlib ResNet face encodings), OpenCV, NumPy |
| Frontend | HTML, CSS, JavaScript, WebRTC camera API, Canvas |
| Storage | JSON files (employees, attendance) and a local encodings file |

## API

| Method | Endpoint | Purpose |
|---|---|---|
| GET / POST | `/api/employees` | List or create employees |
| POST | `/api/face/register` | Add a face photo for an employee |
| POST | `/api/face/verify` | Identify the person in a photo |
| GET | `/api/face/status` | Check whether the face engine is available |
| POST | `/api/attendance/checkin` · `/checkout` | Record attendance |
| GET | `/api/attendance` · `/api/attendance/report` | Records and report |
| GET | `/api/system/health` | Health check |
| GET/PUT/DELETE | `/api/admin/*` | Admin stats, logs, configuration |

## Run it locally

```bash
git clone https://github.com/vedanth-raj/ats.git
cd ats
npm install
pip install -r python/requirements.txt   # needs CMake and a C++ build tool for dlib
npm start                                # http://localhost:3000
```

Browsers allow the camera only on `localhost` or HTTPS. For other devices on your network, see [docs/HTTPS_SETUP_INSTRUCTIONS.md](docs/HTTPS_SETUP_INSTRUCTIONS.md) (`npm run start:https`).

More guides are in [`docs/`](docs/): setup, face-recognition setup, network access and camera troubleshooting.

## Privacy

No real face photos or face data are stored in this repository. `uploads/` and the encoding files are git-ignored, and the data files start empty.

## Known limitations and next steps

- Admin routes use a fixed demo token. Next step: JWT login with hashed passwords (bcrypt is already a dependency).
- Data lives in JSON files. Next step: a database such as DynamoDB or MySQL, with photos in S3.
- Add liveness detection so a printed photo can't be used to check in.
