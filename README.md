# CyberSentinel AI

## AI-Powered Real-Time Network Threat Detection and Monitoring Platform

**See Threats. Predict Risks. Protect Networks.**

## About the Project

CyberSentinel AI is an AI-powered cybersecurity monitoring platform designed to monitor network traffic, identify suspicious activities, detect potential security threats, and support security incident management.

The platform combines Machine Learning algorithms, rule-based detection techniques, and real-time network monitoring to provide an intelligent security analytics dashboard.

## Key Features

### 1. Overview Dashboard
- Centralized security monitoring dashboard.
- Security statistics and threat summaries.
- Threat severity visualization.
- Interactive charts and analytics.

### 2. AI Threat Detection
- Machine Learning-based network traffic classification.
- Suspicious activity identification.
- Threat risk assessment.
- Prediction confidence display.

### 3. Incident Management
- View detected security incidents.
- Track incident severity and status.
- Investigate suspicious activities.
- Manage security incidents.

### 4. Asset Management
- Centralized asset monitoring.
- Asset security status.
- Monitored asset overview.

### 5. Live Network Monitor
- Local network packet capture using Scapy and Npcap.
- TCP and UDP traffic monitoring.
- Packet and byte statistics.
- Source and destination analysis.
- Live traffic monitoring.

### 6. Hybrid Threat Detection
- Rule-based suspicious activity detection.
- Machine Learning-based traffic analysis.
- Combined threat detection approach.

## Machine Learning Algorithms

| Algorithm | Purpose |
|---|---|
| Random Forest Classifier | Network traffic classification |
| Isolation Forest | Network anomaly detection |

Note: Model performance should be evaluated using properly labelled cybersecurity benchmark datasets. Synthetic demonstration results are not evidence of real-world detection accuracy.

## System Architecture

```text
             USER
               |
               v
        React Frontend
          Dashboard
               |
               v
         FastAPI Backend
               |
        +------+------+
        |             |
        v             v
   Machine Learning  Rule-Based
      Detection      Detection
        |             |
        +------+------+
               |
               v
        Threat Analysis
               |
               v
      Incident Management
               |
               v
         SQLite Database
```

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js |
| Build Tool | Vite |
| Backend | Python |
| Backend Framework | FastAPI |
| Machine Learning | Scikit-learn |
| Algorithms | Random Forest, Isolation Forest |
| Packet Capture | Scapy, Npcap |
| Database | SQLite |
| Data Processing | Pandas, NumPy |
| API | REST API |
| Version Control | Git, GitHub |

## Project Structure

```text
CyberSentinel-AI/
|
|-- backend/
|   |-- app/
|   |-- requirements.txt
|   |-- ...
|
|-- frontend/
|   |-- src/
|   |-- package.json
|   |-- ...
|
|-- datasets/
|-- models/
|-- README.md
|-- .gitignore
```

## Installation and Setup

### Prerequisites

- Python 3.12
- Node.js and npm
- Git
- Windows 10 or Windows 11
- Npcap for Windows packet capture

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/CyberSentinel-AI.git
cd CyberSentinel-AI
```

Replace YOUR-USERNAME with your GitHub username.

### 2. Backend Setup

```powershell
cd backend
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Start the backend:

```powershell
uvicorn app.main:app --reload --port 8000
```

Backend URL:

http://127.0.0.1:8000

API Documentation:

http://127.0.0.1:8000/docs

### 3. Frontend Setup

Open a new terminal:

```powershell
cd frontend
npm install
npm run dev
```

Open the local URL displayed in your terminal, usually:

http://127.0.0.1:5173

## API Health Check

The backend provides a health-check endpoint:

```http
GET /api/health
```

Interactive API documentation is available at:

http://127.0.0.1:8000/docs

