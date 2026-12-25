<div align="center">

# ✈️ CabinMind AI

### The aircraft cabin that notices how you feel — *before* you have to ask.

**Edge AI for Connected, Secure & Software-Defined Aerospace Systems**
Tata Technologies **InnoVent-27** · Track: *AI at the Edge — Aerospace* · Team **Hustle Squad**

🔴 **[Try the live app → cabinmindaiapp.vercel.app](https://cabinmindaiapp.vercel.app/#/engine)**

</div>

---

## 💡 The idea in 30 seconds

Aircraft track engines, fuel and avionics down to the last sensor. But **nobody is tracking how the people inside are doing.**

CabinMind AI turns every seat into a quiet wellbeing monitor. It senses stress, fatigue and prolonged stillness, then **calms the cabin and silently alerts the crew** — no wearables, no call button, no public announcement.

| 😰 25M+ | 🚑 1 in 15–50K | 🦵 4+ hrs | 🌀 ~30 sec |
|---|---|---|---|
| people in the US alone fear flying | passengers face an in-flight medical emergency | sitting still sharply raises DVT risk | typical warning before turbulence |

**Today the cabin reacts. CabinMind AI makes it anticipate.**

---

## 🔁 How it works — one closed loop

```
SENSE  →  ANALYZE  →  PREDICT  →  ADAPT  →  ALERT
seat       edge         Random      light +    silent crew
sensors    fusion       Forest      calming    alert with seat,
                        risk class  tone       risk, action
```

**Four capabilities**
- 🧘 **Stress-aware cabin adaptation** – light and calming tone respond to each passenger
- 🌀 **Predictive turbulence pre-calming** – calm prompts *ahead* of turbulence, not a last-second PA
- 🩺 **Silent medical escalation** – discreet crew alert with seat, risk level and suggested action
- 📋 **Post-flight wellness report** – automatic fatigue-recovery summary

---

## 🔌 The sensor rig (one seat, ~Rs 1,850)

| Sensor | What it tells us | Why it matters |
|---|---|---|
| ❤️ **MAX30102** | Heart rate | Earliest stress signal |
| 💧 **GSR module** | Skin conductance | Anxiety shows here before it shows on the face |
| 🪑 **FSR-402 pressure pad** | Seat occupancy + stillness | Skips empty seats; powers DVT "move around" prompts |
| 🏃 **MPU-6050** | Movement | Restlessness = distress, long stillness = clot risk |
| 💡 **LED + 🔔 buzzer** | Outputs | Teal → lime → amber → red light, gentle calming tone |

Brain: **ESP32** running sensor fusion and risk scoring **on the seat itself**.

---

## 🤖 The AI

- **Random Forest** (scikit-learn, 200 trees) classifies risk as `normal / watch / warning / critical`
- Inputs: heart rate, GSR, movement, cabin temperature, ambient noise
- **90.3% accuracy · 86.4% macro F1** on a held-out test set of **1,200 readings** (from 6,000 synthetic)
- Feature importance exposed, so every alert is **explainable**, not a black box
- Extra intent model powers the crew **Copilot**
- The live web app scores risk with a transparent weighted formula; the Random Forest is trained and tested in [`model-training`](./model-training)

> ⚠️ **Honest note:** these numbers are from synthetic data. Real accuracy will differ — collecting real sensor logs is our #1 Stage 3 task.

---

## 🔒 Privacy is built in, not bolted on

- Raw heart-rate / skin / motion data **never leaves the seat**
- Cloud receives only: *state, risk score, stillness, occupancy*
- AWS ingest function strips any `raw_*` field; data auto-deletes after 24 h
- Passenger companion is **opt-in** — decline and that seat stays unmonitored
- No cameras, no audio, no wearables, no identity link

---

## ✅ What is built today (Stage 2) — and what isn't

| Part | Status |
|---|---|
| Crew dashboard (36 seats in the live app, 24 in the offline demo), passenger companion, Copilot, 3D cabin twin | ✅ Working software prototype *(simulated data)* |
| Virtual ESP32 rig + 3D hardware assembly | ✅ Working simulation |
| Risk + intent ML models | ✅ Trained *(synthetic data)* |
| ESP32 firmware | 📝 Written, not yet flashed |
| AWS pipeline (IoT Core → Lambda → DynamoDB → API Gateway) | 📝 Code unit-tested, deployment next |
| Physical rig, aircraft testing, passenger studies | 🎯 Future work |

*No certification, airline partnership or passenger trial is claimed.*

---

## 📦 What's in this repository

| Folder | Contents |
|---|---|
| [`app/`](app) | React + TypeScript + Vite source of the live app |
| [`model-training/`](model-training) | Notebook, 6,000-row synthetic dataset, confusion matrix, feature importance, results report |
| [`aws-and-firmware/`](aws-and-firmware) | ESP32 firmware, AWS Lambda code + tests, architecture diagram, pitch deck |
| [`hardware-prototype/`](hardware-prototype) | 3D hardware assembly, virtual ESP32 simulator, breadboard diagram |
| [`software-simulator/`](software-simulator) | Dashboard + 3D cabin simulations |
| [`demo/`](demo) | Standalone crew app, passenger companion screen, 2 min 39 s demo video |
| [`docs/`](docs) | [Stage 1 concept](docs/Stage1.md), budget and cost, InnoVent-27 fit, societal impact |

### ▶️ How to try it
1. Easiest: open the **[live app](https://cabinmindaiapp.vercel.app/#/engine)**
2. Offline: click **Code → Download ZIP**, unzip, and open `demo/CabinMind_AI_Premium_App.html`
3. From source: `cd app && npm install && npm run dev`

---

## 🗺️ Roadmap to the physical prototype

| When | Milestone |
|---|---|
| Oct–Nov 2026 | Order parts, assemble breadboard rig, flash firmware, bench-test |
| Nov 2026 | Deploy AWS pipeline, Seat 1A live on the dashboard |
| Dec 2026 | Collect real sensor logs, retrain the model |
| Jan 2027 | Stage 3 demo: physical seat rig → cloud → crew dashboard |

---

## 🛠️ Tech stack

`ESP32` `MAX30102` `GSR` `FSR-402` `MPU-6050` · `Python` `scikit-learn` · `React` `TypeScript` `Vite` `Three.js` · `Vercel` · `AWS IoT Core` `Lambda` `DynamoDB` `API Gateway`

---

## 👩‍💻 Team Hustle Squad

| Name | Branch |
|---|---|
| **Ananya Hebbar** *(Team Lead)* | CSE |
| Nisha Manoj Gunagi | EC |
| Afra Rafeek K | EC |
| Anjali P | CSE |
| Afsheen Banu | EC |

🎓 Mangalore Institute of Technology & Engineering (MITE), Moodabidri · Batch 2027

---

<div align="center">

**CabinMind AI — because flying should care about the person in seat 14C.**

*Built for Tata Technologies InnoVent-27*

</div>
