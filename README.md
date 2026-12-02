# LifeGuard AI

**IoT + AI patient monitoring system for hospital wards.**

ESP32 sensor nodes stream patient vitals and room conditions over MQTT. A Node.js backend scores each patient's risk with a rule engine plus a Random Forest model with SHAP explanations. Nurses and doctors see live alerts on a React web dashboard and a Flutter mobile app.

> University major project, built by a team of two. It is a prototype for demonstration. It is not a medical device and is not clinically validated.

---

## What it does

- **Live vitals monitoring.** A patient-worn ESP32 sends heart rate, SpO₂ and body temperature. A room ESP32 sends room temperature, humidity and air quality (MQ135).
- **Hybrid risk scoring.** A deterministic rule engine sets the minimum risk level. An ML model can **raise** the risk level but never lower it. Each patient is classified `LOW`, `MODERATE` or `HIGH`.
- **Explainable AI.** Every AI prediction comes with SHAP feature attributions, so staff can see *why* a patient was flagged.
- **Personal baselines.** The system learns each patient's normal resting vitals (median of 15 readings) and flags deviations from *their* normal, not just population ranges.
- **Digital twin / what-if simulation.** It simulates scenarios such as *Reduced Oxygen*, *Fever-Like*, *Elevated Heart Rate*, *Combined Deterioration* and *Poor Room Environment* on a patient's current state to preview the risk before it happens.
- **Closed-loop actuation.** The backend publishes control commands back to the ESP32 over MQTT. For example, it can trigger a buzzer when heart rate stays above the patient's personalised threshold for 5 consecutive readings, or switch on a fan when the room is too hot.
- **Real-time alerts.** Socket.IO pushes new alerts, vitals and room updates to the web dashboard and mobile app instantly.
- **Ward management.** Patient records, bed assignment, maintenance and release, room status, and alert history with resolve actions.
- **Medication reminders.** Prescriptions with a scheduler that raises "medicine due" alarms on the mobile app through local notifications.

---

## Architecture

```mermaid
flowchart LR
    subgraph Hardware
        P[Patient ESP32<br/>HR · SpO₂ · Temp]
        R[Room ESP32<br/>Temp · Humidity · MQ135]
    end

    P -- lifeguard/patient/+/vitals --> B((Mosquitto<br/>MQTT broker))
    R -- lifeguard/room/+/environment --> B
    B --> N[Node.js / Express backend<br/>rule engine · baselines · digital twin<br/>alerts · beds · prescriptions]
    N -- lifeguard/demo/+/control --> B
    N <-- REST /api/ai/predict --> AI[Python FastAPI AI service<br/>Random Forest + SHAP]
    N <--> DB[(MongoDB)]
    N -- REST + Socket.IO --> W[React web dashboard]
    N -- REST + Socket.IO --> M[Flutter mobile app]
```

**Risk-scoring pipeline (per reading):**

1. The MQTT message arrives and is validated. Stale, missing or out-of-range readings are rejected.
2. The **rule engine** scores the vitals against adult resting reference ranges, plus room context and baseline deviation.
3. If the inputs are within the model's training ranges, the backend calls the **AI service**. It returns a risk class and SHAP explanations.
4. The results are merged as `final risk = max(rule risk, AI risk)`, so the AI can escalate but never hide a rule-detected risk.
5. Alerts are saved to MongoDB, pushed over Socket.IO, and actuator commands are sent back to the ESP32 if needed.

---

## Tech stack

| Layer | Technology |
|---|---|
| Hardware | 2 × ESP32 (patient node + room node), pulse-oximeter and temperature sensors, humidity sensor, MQ135 air-quality sensor, buzzer and fan actuators |
| Messaging | MQTT (Mosquitto) |
| Backend | Node.js, Express 5, Mongoose, MongoDB, Socket.IO, mqtt.js |
| AI service | Python, FastAPI, scikit-learn (RandomForestClassifier), SHAP, pandas |
| Web dashboard | React 19, Vite, Socket.IO client |
| Mobile app | Flutter (Dart), `http`, `socket_io_client`, `flutter_local_notifications` |
| Testing | Node built-in test runner (`node --test`), Flutter widget and unit tests |

---

## The AI model

| | |
|---|---|
| Model | `RandomForestClassifier` (300 trees, class-balanced) |
| Explainability | SHAP `TreeExplainer` |
| Training data | [MIMIC-IV-ED Demo v2.2](https://physionet.org/content/mimic-iv-ed-demo/2.2/): real, de-identified vital signs (100 patients) from PhysioNet |
| Features | heart rate, SpO₂, body temp, room temp, humidity, air quality, plus deviation from personal baseline for HR, SpO₂ and temp |
| Split | Grouped **by patient** to avoid data leakage between train and test |
| Accuracy | 94.6% on the held-out test set |

The training script downloads the dataset, verifies its SHA-256 hash, converts units, cleans the data, trains the model and saves the model plus its metadata, so the whole pipeline is reproducible.

**Honest limitations.** These are documented in [`backend/MODEL_CARD.md`](backend/MODEL_CARD.md):
- The labels come from published clinical reference ranges (AHA, FDA, MedlinePlus, EPA), not from observed patient outcomes.
- The public dataset has no room-sensor data, so the environmental features are simulated during training.
- Recall on the `HIGH` class is low (0.30). This is the main reason the **rule engine stays authoritative** and the model is only allowed to escalate risk.
- Next steps for real validation (VitalDB external test set, outcome-labelled data) are planned in [`backend/DATASET_REQUIREMENTS.md`](backend/DATASET_REQUIREMENTS.md).

---

## Project structure

```
Lifeguard_ai/
├── backend/            # Main backend (Node.js) + AI service (Python)
│   ├── server.js       # Express + Socket.IO entry point
│   ├── routes/         # patients, rooms, vitals, alerts, beds, prescriptions
│   ├── services/       # MQTT, risk engine, baselines, digital twin, AI client, scheduler
│   ├── models/         # Mongoose schemas + trained model (.joblib)
│   ├── ai_service.py   # FastAPI prediction + SHAP explanation service
│   ├── train_model.py  # Reproducible model training pipeline
│   └── MODEL_CARD.md
├── lifeguard_web/      # React + Vite dashboard
│   └── stitch/         # UI design mockups (HTML + screenshots)
├── lifeguard_ai/       # Flutter mobile app (nurse / doctor)
└── server/             # Earlier version of the backend (kept for reference)
```

---

## UI designs

| Dashboard | Patients | Alerts |
|---|---|---|
| ![Dashboard](lifeguard_web/stitch/screenshots/dashboard.png) | ![Patients](lifeguard_web/stitch/screenshots/patients.png) | ![Alerts](lifeguard_web/stitch/screenshots/alerts.png) |

---

## Running it locally

**Prerequisites:** Node.js 18+, Python 3.10+, MongoDB, Mosquitto MQTT broker, Flutter SDK (for the mobile app).

### 1. Environment

Create `backend/.env`:

```env
MONGODB_URI=mongodb://localhost:27017/lifeguard
MQTT_BROKER_URL=mqtt://localhost:1883
AI_SERVICE_URL=http://localhost:8000
PORT=5000
```

### 2. AI service (Python)

```bash
cd backend
python -m venv venv
venv\Scripts\activate          # macOS/Linux: source venv/bin/activate
pip install fastapi uvicorn pandas numpy scikit-learn joblib shap
python ai_service.py            # http://localhost:8000
```

To retrain the model: `python train_model.py`

### 3. Backend (Node.js)

```bash
cd backend
npm install
node server.js                  # http://localhost:5000
```

### 4. Web dashboard

```bash
cd lifeguard_web
npm install
npm run dev                     # http://localhost:5173
```

### 5. Mobile app

```bash
cd lifeguard_ai
flutter pub get
flutter run
```

### 6. Hardware

Power on the patient and room ESP32 nodes on the same network as the MQTT broker. Without hardware, you can use the demo scripts in `backend/demo/` to simulate readings.

### Tests

```bash
cd backend && node --test services/*.test.js digitalTwin.test.js   # after npm install
cd lifeguard_ai && flutter test
```

---

## API overview

| Endpoint | Purpose |
|---|---|
| `GET/POST /api/patients` | List or create patients |
| `POST /api/patients/:id/baseline` | Record a personal baseline |
| `GET /api/patients/:id/digital-twin` | Digital-twin summary and trends |
| `POST /api/patients/:id/what-if` | Run a deterioration scenario simulation |
| `POST /api/vitals/:patientId` · `GET /api/vitals/:patientId/history` | Ingest vitals and get their history |
| `GET /api/rooms` · `POST /api/rooms/:id/control` | Room status and actuator control |
| `GET /api/alerts` · `PATCH /api/alerts/:id/resolve` | Active alerts and resolving them |
| `GET/POST /api/beds` · `PATCH /api/beds/:id/assign` | Bed management |
| `POST /api/prescriptions` | Prescriptions and medication reminders |
| `POST /api/ai/predict` *(AI service)* | Risk class and SHAP explanation |

---

## Team

- **Dhrupad**
- **Arun V**

---

## Disclaimer

LifeGuard AI is an academic prototype. Its risk levels are screening indicators for demonstration only. It is not a diagnosis and must not be used for real clinical decisions.
