# Endpoint Threat Detector

A Windows desktop EDR (Endpoint Detection & Response) application that monitors system activity in real time and detects Advanced Persistent Threats (APTs) using machine learning.

Built as a Final Year Project (PFE) at **USTHB — Faculté d'Informatique**, in collaboration with **Algérie Télécom**.

---

## Screenshots

![Dashboard](DashAlerte.png)
![Event Logs](Logs.png)
![Process Graph](Graphe.png)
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
- Administrator privileges (required for ETW)

---

## Authors

- [@BkNaila](https://github.com/BkNaila) — Boukazia Naila
- Meftahi Yasmine
- Radji Racha
- Rekhis Mohamed Zinedine
