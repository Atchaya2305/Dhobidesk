# DhobiDesk 🧺
> **IoT-Enabled Smart Laundry Machine Monitoring & Dynamic Booking System**

DhobiDesk is a full-stack, edge-to-cloud smart laundry management platform designed for student hostels and multi-user residential campuses. It combines non-invasive edge sensor modeling (**ESP32 Super Mini + MPU6050 + SCT-013**), statistical self-calibration and rule-based state classification, **EMQX Cloud Serverless** MQTT messaging, real-time **Cloud Firestore** synchronization, and a pictorial **Warm Cream & Champagne Gold** web application for live machine visibility, Warden-verified student onboarding, power-cut fault recovery, and dynamic queue scheduling.

---

## 🏛 System Architecture

The following diagram illustrates the end-to-end data flow and system components:

```mermaid
flowchart TD
    subgraph Edge["Edge Layer (Hardware Target & Python Simulation)"]
        Hardware["ESP32 Super Mini MCU\nMPU6050 (I2C Vibration) + SCT-013 (AC Current Clamp)"]
        Classifier["Self-Calibration & Rule-Based Classifier\n(Rolling Variance + Debounce Filter)"]
        Simulator["Multi-Machine Simulator CLI\n(simulator_cli.py)"]
        Persistence["Power Loss State Snapshot\n(last_known_state.json)"]

        Hardware --> Classifier
        Simulator --> Classifier
        Simulator <--> Persistence
    end

    subgraph Broker["Cloud Telemetry Layer"]
        EMQX["EMQX Cloud Serverless MQTT Broker\n(TLS/SSL Port 8883 / QoS 1)"]
    end

    subgraph Backend["Server-Authoritative Backend"]
        Bridge["Node.js Express Bridge (:3001)\n(firebase-admin)"]
        Watchdog["Stale-Data Watchdog (90s) &\nGrace Reminder Engine"]
        BookingEngine["Atomic Booking & Admin Engine\n(Quota: 2/day, FIFO Queue, Power-Cut Shift)"]

        Bridge --> Watchdog
        Bridge --> BookingEngine
    end

    subgraph Firebase["Cloud Database & Messaging"]
        Firestore["Cloud Firestore\n(Machines, Bookings, Users)"]
        FCM["Firebase Cloud Messaging (FCM)\n(Web Push Notifications)"]
    end

    subgraph Frontend["Client Layer (Web Application)"]
        Webapp["React + Vite Single Page App (:5173)\n(Login-First Portal, Student & Warden Views, Pictorial Fleet)"]
        ServiceWorker["Firebase Messaging Service Worker\n(firebase-messaging-sw.js)"]

        Webapp <--> ServiceWorker
    end

    Simulator -- "dhobidesk/machines/+/state" --> EMQX
    Hardware -. "dhobidesk/machines/+/state (Upcoming)" .-> EMQX
    EMQX --> Bridge
    BookingEngine <--> Firestore
    Watchdog --> FCM
    BookingEngine --> FCM
    Webapp -- "REST API (Bearer Token)" --> Bridge
    Webapp <--> Firestore
    FCM --> ServiceWorker
```

---

## 🔧 Hardware Stack (Edge Node Architecture)

DhobiDesk is engineered as a **non-invasive retrofit** that clips externally onto any existing hostel washing machine (Front-Load, Top-Load, or Twin-Tub) without splicing internal machine wiring or voiding manufacturer warranties:

| Component | Model | Role in System |
| :--- | :--- | :--- |
| **Microcontroller** | **ESP32 Super Mini** | Ultra-compact Wi-Fi + TLS microcontroller running edge classification, debounce filtering, and MQTT publishing |
| **Vibration Sensor** | **MPU6050** (6-Axis IMU via I2C) | Measures 3-axis drum acceleration and computes rolling variance to distinguish `idle`, `washing`, and `spinning` phases |
| **Current Sensor** | **SCT-013** (Non-Invasive AC Current Clamp) | Clamps around a single live power conductor to cross-verify motor current draw and eliminate vibration cross-talk from adjacent machines |

> **Current Project Status:** The edge signal generation, self-calibration, rule-based classifier, power-loss recovery simulation, EMQX Cloud MQTT pipeline, Node.js Express bridge, and React web platform are **implemented and tested**. Physical ESP32 Super Mini firmware bring-up in `/firmware` is the next hardware integration milestone.

---

## 🚀 Key Features

1. **Self-Calibrating Sensor Fusion & Debounce Classification (`/simulation`)**:
   - Generates synthetic 3-axis vibration (`accel_x`, `accel_y`, `accel_z`) and current profiles across `front_load`, `top_load`, and `twin_tub` washers (`waveform_generator.py`).
   - Auto-derives per-machine variance and current thresholds (`calibration.py`) and classifies `idle`, `washing`, `spinning`, and `done` states with consecutive-sample debouncing (`classifier.py`).
   - Includes a multi-machine MQTT simulator (`simulator_cli.py`) supporting fault injection (`power_cut`, `stale_data`) and power-loss state recovery (`fault_tolerance.py`).
2. **EMQX Cloud Serverless Telemetry & Node.js Bridge (`/bridge`)**:
   - Connects securely to **EMQX Cloud Serverless** over MQTT TLS (`mqtts://...:8883`) to ingest machine state updates into Cloud Firestore.
   - Replaces paid Firebase Cloud Functions with a self-hosted Node.js + Express backend (`bridge/index.js`) using `firebase-admin`.
   - Enforces a **2 bookings/day** student quota via atomic Firestore transactions, manages FIFO queues, and auto-promotes queued users when cycles finish or cancel.
   - Detects unresponsive nodes after **90 seconds** of inactivity (`offline`) and preserves/shifts active cycle timelines across power outages (`remainingMsAtPause`).
   - Exposes authenticated REST endpoints for students (`/createBooking`, `/cancelBooking`, `/markCollected`) and administrators (`/admin/overview`, `/admin/setMachineStatus`, `/admin/addMachine`, `/admin/forceCancelBooking`).
3. **Warden-Gated Access & Pictorial Luxury Web App (`/webapp`)**:
   - **Always Opens to Login Portal:** Fresh visits land directly on a split-screen authentication showcase (`AuthPage.jsx`) with hostel laundry lounge imagery and one-click Student/Warden demo access.
   - **Warden Account Verification (`ApprovalsView.jsx`):** New student registrations trigger an Admin notification and stay pending until verified and approved by the Hostel Warden.
   - **Role-Based Dashboards:**
     - **Students:** Live pictorial washer fleet (`MachineCard.jsx`), active cycle hero countdown banner, double-booking-protected slot selector (`BookingModal.jsx`), active reservations (`BookingsView.jsx`), alerts (`NotificationsView.jsx`), and personal quota/eco metrics (`ProfileView.jsx`).
     - **Warden / Admin:** Fleet telemetry console, force-cancellation of student tokens, machine state overrides (`AdminModal.jsx`), student roster approvals, and hardware fault/anomaly diagnostic tickets (`FaultsView.jsx`).
   - **Theme & Typography:** Styled in a **Warm Cream (`#FAF7F2`) & Champagne Gold (`#B88A2E`)** palette using **Outfit**, **Plus Jakarta Sans**, and **JetBrains Mono** for unambiguous readability of unit numbers and countdown timers.
4. **Web Push Notifications (FCM & Service Worker)**:
   - Sends real-time notifications for cycle completion, queue turn promotion, grace-period reminders, and power-cut pause/resume events via `/public/firebase-messaging-sw.js`.

---

## 📁 Repository Structure

```text
Dhobidesk/
├── bridge/          # Node.js Express API, EMQX MQTT listener, watchdog, booking engine & unit tests
├── data/            # Generated synthetic wash-cycle & classified CSV datasets
├── docs/            # Viva demo script (DEMO_SCRIPT.md) & technical report notes (REPORT_NOTES.md)
├── firmware/        # Reserved for ESP32 Super Mini (MPU6050 + SCT-013) C++ firmware
├── functions/       # Reference Firebase Cloud Functions implementation
├── simulation/      # Python waveform generator, calibration, classifier, fault tolerance & MQTT CLI
└── webapp/          # React 19 + Vite frontend application & luxury pictorial assets
```

---

## ⚙️ Environment Configuration

DhobiDesk utilizes environment variables across each tier. Template `.env.example` files are provided in each directory.

> **Note on MQTT Env Variable Names:** Although the broker has been migrated to **EMQX Cloud Serverless** (`*.emqxsl.com:8883`), the environment variable keys `HIVEMQ_URL`, `HIVEMQ_BROKER`, `HIVEMQ_USERNAME`, and `HIVEMQ_PASSWORD` are retained in `bridge/index.js` and `simulation/simulator_cli.py` for backward compatibility. Paste your EMQX Cloud connection details into those fields.

### 1. Simulation (`simulation/.env`)
| Variable | Description | Example |
| :--- | :--- | :--- |
| `HIVEMQ_BROKER` | EMQX Cloud Serverless broker hostname | `your-deployment-id.ala.asia-southeast1.emqxsl.com` |
| `HIVEMQ_PORT` | TLS/SSL MQTT broker port | `8883` |
| `HIVEMQ_USERNAME` | EMQX Access Control client username | `dhobidesk` |
| `HIVEMQ_PASSWORD` | EMQX Access Control client password | `your-emqx-password` |
| `MACHINE_ID` | Default machine identifier | `machine_01` |

### 2. Bridge Backend (`bridge/.env`)
| Variable | Description | Example |
| :--- | :--- | :--- |
| `PORT` | Local Express server port | `3001` |
| `CORS_ORIGIN` | Allowed client origin | `http://localhost:5173` |
| `HIVEMQ_URL` | EMQX Cloud Serverless TLS MQTT URI | `mqtts://your-deployment-id.ala.asia-southeast1.emqxsl.com:8883` |
| `HIVEMQ_USERNAME` | EMQX Access Control client username | `dhobidesk` |
| `HIVEMQ_PASSWORD` | EMQX Access Control client password | `your-emqx-password` |
| `FIREBASE_SERVICE_ACCOUNT_PATH` | Path to service account JSON (optional) | `./serviceAccountKey.json` |
| `FIREBASE_SERVICE_ACCOUNT_KEY` | Inline service account JSON string (optional) | `{"type": "service_account", ...}` |

### 3. Web Application (`webapp/.env`)
| Variable | Description | Example |
| :--- | :--- | :--- |
| `VITE_FIREBASE_API_KEY` | Firebase Web API Key | `AIzaSy...` |
| `VITE_FIREBASE_AUTH_DOMAIN` | Firebase Auth Domain | `dhobidesk-jass-fyp.firebaseapp.com` |
| `VITE_FIREBASE_PROJECT_ID` | Firebase Project ID | `dhobidesk-jass-fyp` |
| `VITE_FIREBASE_STORAGE_BUCKET` | Firebase Storage Bucket | `dhobidesk-jass-fyp.firebasestorage.app` |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | FCM Messaging Sender ID | `1234567890` |
| `VITE_FIREBASE_APP_ID` | Firebase App ID | `1:1234567890:web:...` |
| `VITE_FIREBASE_VAPID_KEY` | Web Push Certificate (VAPID key) | `BJkX...` |
| `VITE_BRIDGE_URL` | Local Bridge API base URL | `http://localhost:3001` |

---

## 🛠 Local Setup & Quickstart Guide

### Prerequisites
- **Node.js**: v18.x or v20+ installed
- **Python**: 3.10+ installed
- **EMQX Cloud Account**: Serverless deployment running with client credentials configured under **Access Control -> Authentication**
- **Firebase Project**: Firestore database enabled with Firebase Authentication (Email/Password)

---

### Step 1: Bridge Server Setup
In a new terminal window:
```powershell
cd bridge
npm install
npm start
```
The bridge will connect to EMQX Cloud over TLS (`8883`) and listen on `http://localhost:3001`.

---

### Step 2: Web Application Setup
In a second terminal window:
```powershell
cd webapp
npm install
npm run dev
```
Open [`http://localhost:5173`](http://localhost:5173) in your browser.

---

### Step 3: Simulation & Telemetry Setup
In a third terminal window:
```powershell
cd simulation
# Create and activate virtual environment (if not already existing)
python -m venv venv
venv\Scripts\activate
pip install paho-mqtt pandas numpy pytest

# Run multi-machine simulator with 5x speedup
python simulator_cli.py -n 2 --speedup 5.0
```

---

## 🧪 Automated Testing

### 1. Python Unit Tests (Pytest)
Validates sensor rolling variance, threshold calibration, stream debounce filtering, state persistence, and watchdog heartbeat timeouts:
```powershell
simulation\venv\Scripts\pytest.exe simulation/tests -v
```

### 2. Node.js Booking Engine Tests (Node Test Runner)
Validates atomic quota enforcement, daily reset behavior, FIFO queue position assignment, cancellation re-numbering, turn promotion, and dynamic timing formulas:
```powershell
cd bridge
npm test
```

---

## 📖 Further Documentation

- **[docs/DEMO_SCRIPT.md](docs/DEMO_SCRIPT.md)**: Comprehensive, step-by-step viva presentation script with live fault injection walkthroughs.
- **[docs/REPORT_NOTES.md](docs/REPORT_NOTES.md)**: Academic dissertation notes covering problem formulation, sensor modeling, mathematical timing recovery proofs, and security architecture.
