# CueCare — Real-Time Non-Verbal Pain & Discomfort Monitor.

**CueCare** is a 100% software-only bedside monitoring and caregiver decision-support system built for **non-verbal patients** (post-stroke, advanced dementia, and ICU care). Using only a standard camera and microphone, CueCare continuously evaluates discomfort on the clinical **PAINAD (0–10)** scale and delivers real-time, explainable alerts to caregivers.

---

## Key Features

- **Software-Only Multimodal Edge Perception:** Captures facial expressions (MediaPipe `FaceLandmarker` WASM blendshapes), negative vocalizations (Web Audio RMS & burst detection), and head/body restlessness directly in the browser—zero wearables or extra hardware required.
- **10-Second Personal Baseline Calibration:** Samples each patient's resting facial expression and room audio floor so scoring adapts to post-stroke facial asymmetry and ambient ICU noise.
- **Landmarks-Only Privacy Mode:** One-click toggle blurs the video feed and transmits only the facial landmark mesh to the nurse station—no raw continuous video is recorded or stored to disk.
- **Anti-Alarm-Fatigue Filtering:** Suppresses isolated mild blips and triggers alerts only on sustained discomfort (`>= 4` across consecutive windows) or sharp spikes (`>= 7` / `+3` jump), paired with a zero-credit `calm_idle_gate` for resting frames.
- **Closed-Loop Consolability Tracking:** Caregivers can log **Mark Reassured (+1)** or **Unconsolable (+2)** directly from the dashboard, dynamically updating the live PAINAD score and Shift Log.
- **Explainable Directives & Voice Alerts:** Translates raw telemetry into plain-English bedside actions and spoken alerts so nurses can respond hands-free.

---

## Tech Stack

- **Frontend & Edge Perception:** HTML5, Tailwind CSS, Vanilla JavaScript, MediaPipe `FaceLandmarker` (WebAssembly), Web Audio API, WebRTC (`getUserMedia`)
- **Backend:** Python, FastAPI, Uvicorn
- **AI, ML & Voice:**
  - **Adaption (`qwen3.8-27b` + custom AutoScientist PAINAD dataset/LoRA):** Real-time structured PAINAD scoring (`0–10`)
  - **Google Gemini (`gemini-3.5-flash-lite`):** Plain-English caregiver directives & clinical shift handoff summaries (with deterministic clinical fallback)
  - **ElevenLabs (`eleven_flash_v2_5`) + Web Speech API fallback:** Spoken caregiver voice alerts
- **Split-Device Networking:** Cloudflare Quick Tunnels (`cloudflared`) for HTTPS camera/mic streaming from a bedside phone to the caregiver dashboard

---

## Project Structure

```text
├── backend/
│   ├── main.py                     # FastAPI server, consolability loop, anti-alarm-fatigue filter
│   ├── services/
│   │   ├── adaption_scorer.py      # calm_idle_gate + Adaption API / heuristic scoring
│   │   ├── gemini_summary.py       # Caregiver directives & shift handoff summaries
│   │   └── elevenlabs_alert.py     # Spoken alert synthesis
│   ├── .env.example
│   └── requirements.txt
├── frontend/
│   ├── index.html                  # Caregiver Dashboard (PAINAD gauge, timeline, Shift Log)
│   ├── patient.html                # Bedside Camera Node (Baseline Calibration & Privacy Mode)
│   ├── privacy.html                # Edge Processing & Privacy Architecture
│   ├── terms.html                  # Clinical Decision Support Disclaimer
│   └── js/
│       ├── config.js
│       ├── monitor.js
│       └── patient-node.js
└── ml-adaption/
    ├── 01_invent_dataset.py        # Synthetic PAINAD dataset generation
    ├── 02_train_autoscientist.py   # AutoScientist model training
    ├── 03_download_model.py        # Checkpoint retrieval
    └── feature_extractor.py        # Python MediaPipe + audio reference extractor
```

---

## Local Setup & Running

### 1. Configure Environment Variables

Copy `backend/.env.example` to `backend/.env` and add your keys:

```env
GEMINI_API_KEY=your_gemini_api_key
ELEVENLABS_API_KEY=your_elevenlabs_api_key
ADAPTION_API_KEY=your_adaption_api_key
ADAPTION_MODEL_ID=qwen3.8-27b
```

### 2. Start the Backend (Terminal 1)

```zsh
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m uvicorn main:app --reload --port 8000
```

### 3. Start the Frontend (Terminal 2)

```zsh
python3 -m http.server 5500
```

Open the Caregiver Dashboard on port `5500` at `/frontend/` and the Bedside Camera Node at `/frontend/patient.html`.

### 4. Split-Device Mode (Phone Camera → Laptop Dashboard)

Expose both local ports over HTTPS with `cloudflared`:

```zsh
cloudflared tunnel --url localhost:8000
cloudflared tunnel --url localhost:5500
```

Open `<frontend-tunnel-url>/frontend/patient.html?api=<backend-tunnel-url>` on your bedside phone.

---

---

## PAINAD Verification & QA Test Cases

| Test ID | Feature / Scenario | Input Stimulus | Expected PAINAD Score | Expected System & Dashboard Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **TC-01** | **10s Baseline Calibration** | Relaxed face & quiet room during initial 10s sampling | `0 / 10` (`CALM`) | Captures resting facial & ambient RMS floor; prevents false positives from post-stroke asymmetry |
| **TC-02** | **Mild Isolated Blip** | Brief brow furrow (`< 1` window) | `1–3 / 10` (`MILD`) | Amber gauge segments update; anti-alarm-fatigue filter suppresses spoken alert |
| **TC-03** | **Sustained Discomfort** | Brow furrow + grimace + 2 vocal moan bursts across consecutive windows | `4–6 / 10` (`MODERATE`) | Terracotta alert state triggers, Shift Log records event, and spoken caregiver alert plays |
| **TC-04** | **Severe Spike & Consolability** | Marked grimace + restlessness + clicking **Unconsolable +2** | `7–10 / 10` (`SEVERE`) | Oxblood crimson border, high-priority caregiver directive, and immediate alert escalation |
| **TC-05** | **Privacy Mode Toggle** | Enable **Landmarks-Only Privacy Mode** on `patient.html` | Tracks active score | Raw camera feed blurs while facial landmark mesh continues streaming telemetry |
| **TC-06** | **Caregiver Acknowledgment** | Click **Acknowledge** or **Mark Reassured +1** | Score adjusts / alert clears | Active voice playback stops immediately and Shift Log updates caregiver status |

---

## End-to-End Telemetry Verification Checklist

1. **Same-Origin Serving:** Open both `/frontend/patient.html` and `/frontend/` on the same origin (`http://127.0.0.1:5500`) so live video previews and 5-second PAINAD windows sync instantaneously via `BroadcastChannel` alongside FastAPI `/api/pain-event` persistence.
2. **Browser Audio & Camera Unlock:** Grant both Camera and Microphone permissions on `patient.html` and interact with the page once so `AudioContext` initializes for vocal burst RMS sampling.
3. **Fallback Resilience:** Confirm scoring, timeline updates, and browser Web Speech alerts continue functioning cleanly even when optional external API keys in `backend/.env` are omitted.

## Clinical Disclaimer

CueCare is an assistive clinical decision-support prototype implementing the PAINAD behavioral framework. It is not a standalone regulated medical device; automated indicators should always be corroborated with direct bedside clinical assessment.
