# CAT OperatorIQ
## AI-Powered In-Cab HMI for Heavy Equipment Operations

[![Project](https://img.shields.io/badge/Project-Hackathon%20MVP-orange)]()
[![Frontend](https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-61DAFB)]()
[![Backend](https://img.shields.io/badge/Backend-FastAPI-009688)]()
[![Database](https://img.shields.io/badge/Database-PostgreSQL-4169E1)]()
[![ML](https://img.shields.io/badge/ML-Scikit--learn-F7931E)]()

**CAT OperatorIQ** is a heavy-equipment operator assistance platform that brings machine telemetry, task execution, fuel efficiency, safety monitoring, and AI-powered operational insights into one unified experience.

The project is evolving from a conventional web dashboard into an **in-cab Human-Machine Interface (HMI)** for equipment such as excavators, wheel loaders, dozers, and articulated haulers.

> **Project status:** The five-domain HMI is the target architecture for the frontend implementation phase. The existing application includes dashboard functionality, backend APIs, data models, analytics services, and assistant capabilities. Planned or integration-dependent features should not be considered production-certified functionality.

---

## Table of Contents

- [Overview](#overview)
- [Five HMI Domains](#five-hmi-domains)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Machine Learning and Intelligence](#machine-learning-and-intelligence)
- [AI Assistant](#ai-assistant)
- [Getting Started](#getting-started)
- [Known Limitations](#known-limitations-and-implementation-risks)
- [Roadmap](#roadmap)
- [Screenshots](#hmi-screenshots)

---

## Overview

Heavy-equipment operators need to monitor machine condition, understand work orders, respond to nearby hazards, and make operational decisions while staying focused on the job site.

CAT OperatorIQ brings these signals together through five connected views that share the same operational context.

### Project Goals

- Consolidate operator, machine, task, and safety information.
- Estimate task duration and identify schedule variance.
- Detect unusual machine telemetry and fuel-consumption patterns.
- Assess operational safety risk using available indicators.
- Provide an AI assistant grounded in operational context.
- Improve the existing dashboard for touch-based, in-cab use.

---

## Five HMI Domains

The target HMI is organized into five primary domains. Each is a specialized view of the same operational state.

| Domain | Purpose | Key information |
|---|---|---|
| **DRIVE** | Primary operating view | Machine status, speed, RPM, fuel, active task, progress, warnings |
| **WORK** | Job execution | Task queue, task details, target quantity, progress, ETA and schedule variance |
| **MACHINE** | Equipment health | Engine load, RPM, hydraulic pressure, coolant temperature, fuel use, telemetry trends |
| **SAFETY** | Hazard monitoring | Proximity radar, nearby obstacles, risk status, alerts, safety event history |
| **ASSIST** | Operator support | AI assistant, operational insights, training, shift debrief |

A persistent assistant and alert dock is planned to make selected support actions available across domains.

**Safety note:** Risk scores and radar displays are decision-support features. They are not certified collision-avoidance systems, machine interlocks, or replacements for site safety procedures.

---

## System Architecture

The architecture separates the operator-facing HMI from shared frontend state, backend services, data storage, and analytics.

```mermaid
flowchart TB
    subgraph UI["In-Cab HMI — React + TypeScript"]
        SHELL["InCabShell"]
        DRIVE["DRIVE"]
        WORK["WORK"]
        MACHINE["MACHINE"]
        SAFETY["SAFETY"]
        ASSIST["ASSIST"]
        SHELL --> DRIVE
        SHELL --> WORK
        SHELL --> MACHINE
        SHELL --> SAFETY
        SHELL --> ASSIST
    end

    subgraph STATE["Shared Frontend Operational Context"]
        STORE["Unified OperatorIQ Store"]
        POLLER["Telemetry & Intelligence Poller"]
        STORE <--> POLLER
    end

    subgraph BACKEND["Backend — FastAPI"]
        API["REST API Routes"]
        INTEL["Operational Intelligence Services"]
        CHAT["AI Assistant Service"]
    end

    DB[("PostgreSQL")]
    ML["ML & Rule-Based Analytics"]
    LLM["Groq-Compatible Chat Completion API"]

    DRIVE <--> STORE
    WORK <--> STORE
    MACHINE <--> STORE
    SAFETY <--> STORE
    ASSIST <--> STORE
    POLLER --> API
    API <--> DB
    API --> INTEL
    INTEL --> ML
    CHAT --> INTEL
    CHAT --> LLM
    ASSIST <--> CHAT
```

### Main Data Flow

1. Operational records are stored in PostgreSQL and may be loaded from development CSV datasets.
2. The frontend requests operator, machine, task, telemetry, and alert data from FastAPI.
3. Intelligence services calculate available predictions and analytical outputs.
4. The frontend updates shared operational context so each HMI domain can display relevant information.
5. The assistant uses available operational context to respond to operator questions.

### Backend API Highlights

The application architecture describes endpoints in these areas:

| Area | Example endpoints | Purpose |
|---|---|---|
| Dashboard and operators | `/api/dashboard/summary`, `/api/operators`, `/api/operator/{id}/dashboard` | Operator and dashboard data |
| Machines and tasks | `/api/machines`, `/api/tasks`, `/api/daily-tasks` | Machine and task records |
| Telemetry and safety | `/api/telemetry/{id}`, `/api/fuel/{id}`, `/api/safety/events`, `/api/alerts` | Equipment and safety data |
| Training | `/api/training/modules`, `/api/training/progress/{id}` | Training information |
| Intelligence | `/api/intelligence/task-eta`, `/api/intelligence/fuel/{id}`, `/api/intelligence/safety/{id}` | Predictive and analytical outputs |
| Assistant | `/api/assistant/chat` | Context-aware chat |
| Health | `/health` | Backend health check |

Confirm actual router prefixes and paths in the backend before relying on these URLs.

---

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React, TypeScript, React Router |
| Build tooling | Vite |
| Styling | Tailwind CSS |
| Charts | Recharts |
| Icons | Lucide |
| Backend | Python, FastAPI |
| ORM and database access | SQLAlchemy |
| Database | PostgreSQL |
| Data preparation | Python, Pandas |
| Machine learning | Scikit-learn |
| Assistant integration | Groq-compatible chat completion API |
| Voice interface | Browser Web Speech APIs |

Exact dependency versions should be taken from the committed frontend and backend dependency files.

---

## Machine Learning and Intelligence

CAT OperatorIQ combines predictive modelling and rule-based analytics to derive operational signals from available records.

| Capability | Approach | HMI use |
|---|---|---|
| Task ETA prediction | `RandomForestRegressor` (50 trees) | Predicted duration and schedule variance in WORK/DRIVE |
| Machine anomaly detection | `IsolationForest` (contamination 0.05) with rule-signature logic | Unusual telemetry indicators in MACHINE |
| Fuel analysis | Historical median baseline comparison | Fuel deviation and possible idle-waste insights |
| Behavioral safety risk | Weighted rule engine | Risk category, contributing factors, and recommendations in SAFETY |

### Key Outputs

- **Task ETA:** Estimated duration, predicted duration, delay minutes, and status.
- **Machine anomalies:** Unusual combinations of RPM, engine load, speed, and fuel rate.
- **Fuel analysis:** Comparison of observed consumption against a historical baseline.
- **Safety risk:** A weighted score based on available indicators such as proximity, seatbelt status, hard braking, and acceleration.

An anomaly score is not automatically a probability of machine failure. Safety scores are decision-support signals, not certified safety determinations.

---

## AI Assistant

The assistant is designed to answer operator questions using current operational context.

### Intended Flow

1. The operator submits a text prompt or uses supported browser speech input.
2. The frontend sends the prompt and operator identifier to `/api/assistant/chat`.
3. The backend retrieves available operator intelligence and builds a context-aware prompt.
4. The configured chat completion service generates a response.
5. The response is returned to the frontend.

### Supported Use Cases

- Explain task delays and ETA variance.
- Summarize machine and fuel anomalies.
- Explain safety-risk factors.
- Surface operational insights.
- Support training and shift-review questions.

Voice interaction depends on browser support and microphone permissions. Text input should remain available as a fallback. Contextual quick actions across the five domains are part of the target interaction design and require implementation and testing.

---

## Repository Structure

The following is a logical overview; exact filenames may vary in the repository.

```text
CAT_OperatorIQ/
├── src/
│   ├── api/
│   ├── components/
│   └── pages/
├── backend/
│   └── app/
│       ├── routes/
│       ├── models/
│       ├── services/
│       └── db/
├── data/
├── package.json
└── README.md
```

---

## Getting Started

### Prerequisites

- Node.js and npm
- Python 3.11 or a compatible project-supported version
- PostgreSQL
- A configured language-model API key if using the assistant

### 1. Clone the repository

```bash
git clone https://github.com/FarhanaazRS/CAT_OperatorIQ.git
cd CAT_OperatorIQ
```

### 2. Install frontend dependencies

```bash
npm install
npm run dev
```

Use the scripts defined in `package.json` if they differ from the standard Vite commands.

### 3. Set up the backend environment

```bash
python -m venv .venv
```

Activate the environment:

**Windows PowerShell**
```powershell
.\.venv\Scripts\Activate.ps1
```

**macOS/Linux**
```bash
source .venv/bin/activate
```

Install dependencies using the requirements file committed by the project. For example:

```bash
pip install -r backend/requirements.txt
```

Adjust the path if the dependency file is located elsewhere.

### 4. Configure environment variables

Create the backend environment file and use the variable names expected by the backend settings module.

```env
DATABASE_URL=postgresql+psycopg://USERNAME:PASSWORD@localhost:5432/operatoriq
GROQ_API_KEY=your_api_key_here
```

Do not commit real passwords or API keys. Keep `.env` files out of version control.

### 5. Initialize the database and start the backend

Use the database initialization and CSV seeding scripts provided in the repository. Check their filenames and expected working directory before running them.

Start FastAPI using the actual import path in the backend. A common command is:

```bash
uvicorn app.main:app --reload
```

Run it from the directory where the `app` package is importable.

> **Warning:** The development table-creation script described in the project code calls `drop_all()` before `create_all()`. This deletes existing tables and data. Do not run it against a database containing data you need to preserve.

### 6. Verify the application

- Open the frontend URL printed by the development server.
- Check the backend `/health` endpoint.
- Verify the PostgreSQL connection.
- Confirm that operator, machine, and task data load.
- Test intelligence endpoints before testing the assistant.

---

## Data and Implementation Notes

The described data model covers sites, operators, machines, tasks, telemetry, fuel usage, safety events, incidents, operator behavior, training, alerts, and environmental records.

Seeded CSV records should be treated as development/demo data unless the project documents a validated real-world source. Do not describe synthetic or demonstration records as live Caterpillar fleet telemetry.

## Known Limitations and Implementation Risks

| Area | Limitation / follow-up |
|---|---|
| Assistant configuration | Verify the provider's supported model identifier and endpoint if chat requests fail. |
| Telemetry rendering | Use bounded data buffers and controlled update rates to reduce rendering overhead. |
| Browser speech | Recognition depends on browser support and microphone permissions; retain text input. |
| In-cab usability | The existing dashboard needs validation for glanceability, touch targets, and display readability. |
| Incident reporting | The described incident form uses local React state; persistent backend submission is still needed. |
| Training enrollment | Backend-backed enrollment and progress persistence are still needed. |
| Data freshness | Show timestamps and stale-data states so old telemetry is not presented as live. |
| Production safety | Complete hazard analysis, verification, human-factors evaluation, and applicable certification before real-world deployment. |

A feature shown in the target architecture or UI design is not necessarily fully implemented. Planned components and interactions still require development, integration, testing, and validation.

---

## Roadmap

- [x] Define the five-domain HMI concept.
- [x] Map existing routes and components to the five domains.
- [x] Map backend endpoints and intelligence services to HMI domains.
- [ ] Implement the in-cab shell, status bar, and primary navigation.
- [ ] Build DRIVE, WORK, MACHINE, SAFETY, and ASSIST views.
- [ ] Implement shared operational context and data freshness handling.
- [ ] Connect contextual quick actions and robust voice/text assistant behavior.
- [ ] Add automated tests and validate API error/empty-data scenarios.
- [ ] Test performance, touch targets, readability, and operator usability.

---

## Screenshots

<table width="100%" border="1" cellpadding="8" cellspacing="0">
  <tr>
    <td width="50%" align="center">
      <h3>Drive</h3>
      <img src="drive.png" alt="Drive — Primary Operating View" width="100%" />
    </td>
    <td width="50%" align="center">
      <h3>Work</h3>
      <img src="work.png" alt="Work — Job Execution" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <h3>Machine</h3>
      <img src="machine.png" alt="Machine — Equipment Health" width="100%" />
    </td>
    <td width="50%" align="center">
      <h3>Safety</h3>
      <img src="safety.png" alt="Safety — Hazard Monitoring" width="100%" />
    </td>
  </tr>
</table>

---

## Disclaimer

CAT OperatorIQ is a software prototype and decision-support concept. It is not a certified vehicle control system, collision-avoidance system, emergency protection system, or substitute for manufacturer instructions, trained operator judgment, or site safety procedures. Real-world deployment would require extensive engineering validation, cybersecurity review, human-factors evaluation, and applicable regulatory and safety certification.
