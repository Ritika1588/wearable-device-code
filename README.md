#  Dual-IMU Wearable Elbow Device

A full-stack rehabilitation platform that pairs a validated wearable IMU sensor system with a real-time 3D visualization app, turning at-home elbow physiotherapy into measurable, clinician-reviewable data.

---

## What this project is

Elbow range-of-motion (ROM) rehabilitation — after surgery, injury, or stroke — is normally assessed with a handheld goniometer during in-clinic visits. That means intermittent, examiner-dependent measurements and no visibility into how a patient is actually doing their exercises at home.

This project replaces that with a **wearable dual-IMU sensor system** that continuously measures elbow flexion-extension angle in real time, paired with a **web application** that visualizes the live sensor data as a 3D arm model, lets patients run guided sessions, and gives clinicians dashboards to track recovery over time.


## What the application does

The application is what turns the validated sensor data into something a patient and a clinician can actually use.

### Live 3D motion tracking
Raw accelerometer values (x/y/z per IMU) stream to the browser over a WebSocket. The frontend computes bicep and forearm inclination client-side using the same formulas as the embedded firmware, then drives a real-time 3D arm rig (Three.js / React Three Fiber) — so a session's motion is visible, not just a number on a chart. A Simulate mode with manual sliders lets the rig be demoed and tested without hardware connected.

### Patient app
- Registration/login with phone number + country-code selection
- Patient dashboard: range-of-motion / pain trend chart, upcoming sessions, assigned exercise plan
- Live session view with the 3D tracker

### Auth + data layer
- Full email/password auth backed by MongoDB, with bcrypt password hashing
- Express REST API (`/api/auth/register`, `/api/auth/login`) with a clean routes → controllers → models structure, ready to extend with session recording, clinician roles, and patient-clinician linking

### Planned / in progress
- Clinician portal: patient roster, ROM trend review, exercise prescription, adherence tracking
- Session recording (persisted min/max ROM per session, not just live display)
- Role-based access (doctor vs. patient accounts)
- Guided sessions with real-time target-ROM audio/visual feedback (validated in the paper, not yet built into the app)

---

## Tech stack

**Frontend**
- React + Vite
- Tailwind CSS v4
- Three.js / React Three Fiber / Drei — 3D visualization
- Recharts — data visualization
- React Router, Axios

**Backend**
- Node.js + Express (ES Modules)
- MongoDB + Mongoose
- bcryptjs, dotenv, CORS
- nodemon for development

**Embedded / hardware**
- BeagleY-AI single-board computer
- 2× LSM6DSOX IMU (I²C)
- C firmware for sensor acquisition and angle computation
- Unix domain socket → Python bridge → WebSocket, for browser delivery

---

## Project structure

```
physio-app/
├── src/                    # React frontend
│   ├── pages/               # Landing, Login, Register, Dashboard, Live Tracking
│   ├── three/                # 3D arm rig (ArmScene.jsx)
│   ├── hooks/                # useIMUSocket — live WebSocket data hook
│   ├── lib/                  # IMU angle math, axios client
│   ├── components/           # Shared UI (nav, buttons, inputs)
│   └── context/               # Auth context
├── backend/                 # Express API
│   ├── routes/                # authRoutes.js
│   ├── controllers/           # authController.js
│   ├── models/                 # User.js (Mongoose schema)
│   ├── config/                  # db.js — MongoDB connection
│   └── index.js                 # App entry point
└── firmware/                # (embedded C — see research repo)
```

---

## Running locally

**Backend**
```bash
cd backend
npm install
cp .env.example .env      # add your MongoDB URI
npm run dev
```

**Frontend**
```bash
npm install
cp .env.example .env      # set VITE_API_URL, VITE_IMU_WS_URL
npm run dev
```
