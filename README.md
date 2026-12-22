
# 🛡️ NetGuard IDS

### Intelligent Network Intrusion Detection System

NetGuard IDS is a full-stack network security monitoring application designed to analyze network packets, identify suspicious traffic patterns, and visualize potential security threats using rule-based detection and machine learning.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white)
![scikit-learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)

## 📌 Project Overview

NetGuard IDS aims to improve network visibility by combining traditional intrusion detection techniques with machine learning-based anomaly detection.

The system analyzes network traffic metadata, identifies potentially suspicious behaviour, generates security alerts, and provides an interactive dashboard for network analysis.

## 🚀 Planned Features

- Real-time network packet monitoring
- Offline PCAP and PCAPNG analysis
- Rule-based intrusion detection
- Machine learning anomaly detection
- Hybrid threat classification
- Interactive security dashboard
- Protocol and network traffic analysis
- Real-time security alerts
- Historical alert management
- Downloadable PDF and CSV reports
- Offline demonstration mode

## 🧠 Detection Techniques

| Technique | Purpose |
|---|---|
| Rule-Based Detection | Identify known suspicious traffic patterns |
| Isolation Forest | Detect anomalous network flows |
| Sliding Window Analysis | Analyze traffic frequency |
| Hybrid Detection | Combine rule-based and ML results |

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React, TypeScript, Tailwind CSS |
| Backend | Python, FastAPI |
| Database | SQLite, SQLAlchemy |
| Packet Analysis | Scapy |
| Machine Learning | Scikit-learn, Pandas, NumPy |
| Visualization | Recharts |
| Real-Time Communication | WebSockets |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Network Traffic / PCAP File] --> B[Packet Capture]
    B --> C[Feature Extraction]
    C --> D[Rule-Based Detection]
    C --> E[ML Anomaly Detection]
    D --> F[Hybrid Classification]
    E --> F
    F --> G[SQLite Database]
    G --> H[FastAPI Backend]
    H --> I[React Dashboard]
    I --> J[Alerts and Reports]
```

## 📂 Project Structure

```text
netguard-ids/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── detection/
│   │   ├── ml/
│   │   ├── models/
│   │   └── main.py
│   ├── tests/
│   └── requirements.txt
├── frontend/
│   └── src/
├── datasets/
├── docs/
├── scripts/
├── .gitignore
└── README.md
```

## 💻 Installation

### Prerequisites

- Python 3.11 or later
- Node.js
- npm
- Git

### Backend

```bash
cd backend
python -m venv venv
```

Activate the virtual environment:

Windows:

```bash
venv\Scripts\activate
```

macOS/Linux:

```bash
source venv/bin/activate
```

Install dependencies and start the server:

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Local URLs

- Frontend: http://localhost:5173
- Backend: http://localhost:8000
- API Documentation: http://localhost:8000/docs

## 👥 Development Team

**Group 10 — Computer Networks AAT**

| Name | USN |
|---|---|
| Preetham P R | 1MJ24CD031 |
| Suraj | 1MJ24CD048 |
| Sathwik | 1MJ24CD043 |
| Basavaraj | 1MJ25CD400 |

**Institution:** MVJ College of Engineering, Bengaluru

## 🔮 Future Scope

- Advanced threat classification
- Deep learning-based intrusion detection
- Multi-device network monitoring
- Threat intelligence integration
- Improved explainable AI

## ⚠️ Ethical Usage

This project is developed for educational and defensive cybersecurity purposes. Network monitoring must only be performed on networks for which the user has authorization.

Detected anomalies represent potential security threats and may include false positives.

## 📊 Project Status

🚧 Under Development

---

<p align="center">
Built with Python, Networking and Machine Learning.
</p>
