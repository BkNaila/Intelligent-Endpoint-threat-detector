# Endpoint Threat Detector

A Windows desktop EDR (Endpoint Detection & Response) application that monitors system activity in real time and detects Advanced Persistent Threats (APTs) using machine learning.

Built as a Final Year Project (PFE) at **USTHB — Computer science Faculty**, in collaboration with **Algérie Télécom**.

---

## Screenshots

### Dashboard
Real-time security score, active alerts, monitored processes, network connections, and top suspicious processes ranked by threat score.
![Dashboard](DashAlerte.png)

### Event Logs
Live stream of all system events (process, file, registry, network), filterable by category.
![Event Logs](Logs.png)

### Process Graph
Visual graph of inter-process relationships in real time — up to 50 nodes and 80 edges, with save/load support.
![Process Graph](Graphe.png)

### AI Assistant
Proactive chatbot that reacts to each alert automatically, provides context, answers predefined questions, and offers MITRE ATT&CK references and remediation recommendations.
![AI Assistant](ChatBot.png)

---

## Features

- **Real-Time Monitoring** — tracks process, file, registry, and network activity via ETW (Event Tracing for Windows)
- **Rule Engine** — JSON-configurable detection rules evaluated against live events
- **Correlation Engine** — graph-based behavioral analysis with MITRE ATT&CK pattern matching
- **ML Detection** — XGBoost model (ONNX) trained on ~617K events, 99.97% accuracy, ~8.85ms inference
- **Fusion Engine** — combines rule, pattern, and ML scores into a single weighted alert
- **Response Engine** — automated actions: process termination, network blocking, file quarantine
- **WPF Dashboard** — alerts, events, process graph view, and an AI-powered security assistant

---

## Tech Stack

| | |
|---|---|
| Backend | C++ 17, ETW |
| ML Inference | ONNX Runtime 1.23.2 |
| Frontend | C# .NET, WPF (MVVM) |
| IPC | Windows Named Pipes |
| OS | Windows 10/11 x64 |

---

## Project Structure
Src/

├── Backend_CPP/        # C++ backend (ETW, engines, ONNX inference)

├── MySecurityAssistant_Global/

│   └── MyEDR/

│       ├── MyEDR.Core/           # Shared models

│       ├── MyEDR.Infrastructure/ # IPC client

│       └── MyEDR.WPF/            # Desktop UI

└── Shared/             # Common event structures

Tools/

└── convert_onnx.py     # XGBoost → ONNX export script

---

## Requirements

- Windows 10/11 (x64)
---

## Authors

- [@BkNaila](https://github.com/BkNaila) — Boukazia Naila
- Meftahi Yasmine
- Radji Racha
- Rekhis Mohamed Zinedine
